# Seac

> An experiment from 2019–2020: a program that **is streamed instead of installed**.
> The client downloads from the server only the piece of code that is running right now, and unloads it once execution leaves that piece.

The project is frozen (last commit in June 2020). This document describes the idea, how it was implemented, and what I think about it today.

---

## The idea

Normally an application lives entirely on the user's machine: it gets downloaded, installed and updated. I wanted to try a different model:

- **code is stored on the server**, and the client only has a small, universal runtime;
- the program is split into **regions**, and the runtime fetches them over the network when execution reaches them;
- once execution leaves a region, the runtime **unloads** its code from memory;
- the author can update any region on the server, and the next run immediately picks up the new version.

What this gives in theory:

- instant first launch with no installation;
- a small memory footprint on the client, which matters for weak devices;
- control over the code: parts of the program never sit on the user's disk as a whole;
- updates without redistribution.

To test the idea from scratch, I had to write the whole stack: a language, a compiler, a bytecode format, a virtual machine, a code server, and a "store" client.

## Architecture

```
 source (.gcew)
       │
       ▼
┌──────────────┐   --type single | remote | library
│ GCEWCompiler │──────────────────────────────────────┐
│    (C++)     │                                      │
└──────────────┘                                      ▼
                                   .seac bytecode (+ regions <guid>.seac)
                                                      │
                                                      ▼
┌───────────────┐   HTTP   ┌───────────┐   ┌──────────────────────────┐
│ SeacRuntime   │◄────────►│  Ocelot   │◄─►│ SeacServer   (code)      │
│ (C++ VM)      │          │  gateway  │   │ AuthAPI      (JWT)       │
└───────▲───────┘          └───────────┘   │ ApplicationAPI (catalog) │
        │ launch                           └──────────┬───────────────┘
┌───────┴───────┐                                     │
│ SeacClient    │  store / library                MSSQL, Consul,
│ (WPF)         │  auth, shortcuts                Prometheus, Grafana
└───────────────┘
```

| Directory | Contents |
|---|---|
| `GCEWCompiler/GCEWCompiler` | Compiler: preprocessor, parsing, tree building, bytecode generation |
| `GCEWCompiler/SeacRuntime` | Virtual machine and the three code-loading modes |
| `GCEWCompiler/UnitTests` | Compiler and static runtime tests (gtest) |
| `RuntimeEnviroment/SeacServer` | ASP.NET Core API that serves bytecode and regions |
| `RuntimeEnviroment/AuthAPI`, `ApplicationAPI`, `OcelotAPI` | Authentication, application catalog, API gateway |
| `RuntimeEnviroment/SeacClient` | WPF client: store, library, launching, developer page |
| `RuntimeEnviroment/SeacLibrary` | Standard library (`io`) compiled to `.seac` |
| `RuntimeEnviroment/SeacRepoData` | `helloworld` and `calculator` samples built in every mode |
| `ReleaseRuntime` | docker-compose for deployment |

## The GCEW language

A simple C-like language: `int`, functions and procedures, `if/else`, `for`, `while`, `break/continue`, libraries via `using`, native calls via `module:function(...)`.

```c
using io;

void main()
{
    system:printf("Enter a and b numbers\n");
    int a = readInt();
    int b = readInt();

    #regionstart
    int sum = 0;
    for (int i = a; i < b; i = i + 1)
    {
        sum = sum + i;
    }
    system:printf("Result %i\n", sum);
    #regionend
}
```

`#regionstart` / `#regionend` is the key feature of the language. The compiler moves the code between them into a separate `<guid>.seac` file and replaces it with `startrg <guid>` / `endrg <guid>` instructions. Regions can be nested.

Native calls (`system:printf`, `system:scanf`) go through the runtime's adapter layer (`External.cpp`) or through plug-in libraries listed in `appsettings.json`.

## Compiler

```
gcew --os windows --type <single|remote|library> path/to/program.gcew
```

Pipeline (`main.cpp`):

1. **Normalization:** strip comments, fix up braces, recursively process `using`.
2. **Preprocessor:** inline libraries and produce `*_gen.gcew`.
3. **Tree building:** each line is classified by a set of regular expressions (`TreeRegularBuilder`), and lines are assembled into a tree of `FunctionTree` / `IfTree` / `ForTree` / ….
4. **Tree post-processing and optimization.**
5. **Bytecode generation** into `*_build.seac` with a header (OS and build type):
   - `single`: one file;
   - `remote`: a main file plus a separate file per region;
   - `library`: an export table (`libinfo`) plus the function code.

## Runtime: three modes

```
SeacRuntime -n <app> -m <0|1|2> -p <platform>
```

| Mode | How it gets the code | What it tests |
|---|---|---|
| **Single** (`0`) | The client downloads the whole program once and caches it locally | The base VM and the usual "download and run" model |
| **Remote** (`1`) | The runtime downloads the whole program from the server on every launch (`GET /api/runtime/{name}/{platform}/{mode}`) | No local copy, always the latest version |
| **FullRemote** (`2`) | The runtime downloads only the root. On `startrg` it requests the region (`GET …/{mode}/{guid}`), on `endrg` it unloads it | The main idea: execution with on-demand code loading |

In FullRemote mode the code is organized into "layers" (`RemotePartialContainer`): the runtime looks up an instruction by line number across the loaded layers, so jumping into a region that hasn't been loaded is impossible by construction.

In debug builds the runtime prints a metrics table at exit (`DebugMetrics`), including how long each piece took to load. I used it to compare the modes.

## Server side

- **SeacServer:** serves bytecode and regions by name, platform and mode.
- **AuthAPI:** registration and JWT.
- **ApplicationAPI:** the application catalog.
- **OcelotAPI:** a single entry point.
- **Consul** for service discovery, **Prometheus** and **Grafana** for metrics, **MSSQL** for storage.

The WPF client shows the store and the library, color-codes each application's mode, launches the runtime with the right arguments, and can create a desktop shortcut.

## Status

Working:
- compiling and running `helloworld` and `calculator` in all three modes (prebuilt binaries are in `RuntimeEnviroment/SeacRepoData`);
- loading and unloading regions in FullRemote mode;
- the server side in docker-compose and the WPF client.

Missing or simplified:
- parsing is line-by-line and regex-based rather than a real lexer and parser, so the syntax is fragile;
- types are effectively just integers and strings;
- regions are marked by hand, and region requests are synchronous: the program stalls while one is in flight;
- there is no region cache, so re-entering a region downloads it again;
- Windows only (MSVC, cpprestsdk, WPF), and config paths are absolute.

## Building

You need Visual Studio 2019 (C++17, .NET Core 3.x), cpprestsdk via vcpkg, and Docker.

1. Open `GCEWCompiler/GCEWCompiler.sln` and `SeacCLR.sln`, and build the compiler and the runtime. The standard library path is set in `GCEWCompiler/GCEWCompiler/configuration.xml`.
2. Start the server: `cd RuntimeEnviroment && docker-compose up`.
3. Set the server URL in `SeacRuntime/appsettings.json` (`remote.url`).
4. Run `SeacClient.sln`, or call the runtime directly:
   `SeacRuntime -n helloworld -m 2 -p windows`.

## Thoughts in hindsight

**What held up.** The "runtime + code on demand" model works, and it can be made transparent to the program: a region is just a boundary in the code, and the compiler and the VM do the rest.

**What I would do differently:**

- **Not write my own language and bytecode.** Today it makes sense to build the same thing on top of WebAssembly: existing compilers (C, Rust, Go), runtimes (Wasmtime, WAMR) and tooling. The value of the project is the loading mechanism, not the language.
- **Split code automatically**, by function or module, the way bundlers do code splitting. Hand-written `#regionstart` markers don't scale.
- **Address code by content hash** instead of random GUIDs, as Unison and Nix do. Caching, deduplication and versioning then come almost for free.
- **Load regions asynchronously and ahead of time.** Predict the next region from the call graph and keep an LRU cache instead of unloading immediately.
- **Not build the "store" before the core.** The microservices, auth and client took a lot of effort, while a static file server would have been enough to test the idea.

**Related work worth knowing:** Java Web Start and applets, ClickOnce, Android Instant Apps and Dynamic Feature Modules, lazy-loaded assemblies in Blazor, `import()` in JavaScript, WebAssembly streaming compilation, Unison.

**Where the idea may still be useful:** embedded and IoT devices with hard memory limits, where a WebAssembly runtime fetches modules from a server as execution proceeds.
