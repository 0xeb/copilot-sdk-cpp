# copilot-sdk-cpp

C++ SDK for the GitHub Copilot CLI agent runtime: create sessions, stream responses,
expose your own tools, and control permissions from C++. A C++ port of the official
[github/copilot-sdk](https://github.com/github/copilot-sdk).

[![CI](https://github.com/0xeb/copilot-sdk-cpp/actions/workflows/ci.yml/badge.svg)](https://github.com/0xeb/copilot-sdk-cpp/actions/workflows/ci.yml)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-blue)]()
[![C++20](https://img.shields.io/badge/C%2B%2B-20-blue)]()
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**Current release: 0.4.10.** Targets Copilot CLI 1.0.117-2 (SDK protocol 4). See
[CHANGELOG.md](CHANGELOG.md) for release notes and the full compatibility table.

## Requirements

- CMake 3.20+ and a C++20 compiler (MSVC, GCC, or Clang).
- A Copilot CLI that speaks protocol 4 (1.0.113 or later). `Client::start()` throws
  `ProtocolVersionMismatch` for any other runtime. A runtime the SDK spawns is started
  with `--no-auto-update`, so it stays on the version you installed.
- [nlohmann/json](https://github.com/nlohmann/json): found with `find_package`, or
  fetched automatically.

## Build and install

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
cmake --install build --config Release --prefix ./install
```

Use it from CMake:

```cmake
find_package(copilot_sdk_cpp CONFIG REQUIRED)
target_link_libraries(my_app PRIVATE copilot::copilot_sdk_cpp)
```

or without installing:

```cmake
include(FetchContent)
FetchContent_Declare(copilot_sdk_cpp
    GIT_REPOSITORY https://github.com/0xeb/copilot-sdk-cpp.git
    GIT_TAG v0.4.10)
set(COPILOT_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(copilot_sdk_cpp)
target_link_libraries(my_app PRIVATE copilot::copilot_sdk_cpp)
```

| CMake option | Default | Effect |
|--------------|---------|--------|
| `COPILOT_BUILD_EXAMPLES` | `ON` | Build `examples/` |
| `COPILOT_STRICT_WARNINGS` | `OFF` | Build the library with MSVC `/permissive- /W4 /WX` |
| `COPILOT_WITH_FASTMCPP` | `OFF` | Build the in-process MCP server example |

## Quick start

```cpp
#include <copilot/copilot.hpp>
#include <iostream>

int main()
{
    copilot::Client client(copilot::ClientOptions{});    // in-process runtime by default

    copilot::CreateSessionOptions options;
    options.events.streaming = true;
    options.permissions.on_request = [](const copilot::PermissionRequest&) {
        return copilot::PermissionRequestResult{.kind = "approve-once"};
    };
    auto session = client.create_session(std::move(options)).get();   // connects on demand

    auto subscription = session->on([](const copilot::SessionEvent& event) {
        if (auto* delta = event.try_as<copilot::AssistantMessageDeltaData>())
            std::cout << delta->delta_content << std::flush;
    });

    copilot::MessageOptions message;
    message.prompt = "Explain RAII in two sentences.";
    session->send_and_wait(message).get();

    client.stop().get();
}
```

All strings the SDK takes and returns are UTF-8. On MSVC, convert paths with
`path.u8string()`, not `path.string()`.

## Runtime connections

`ClientOptions::runtime` selects where the runtime runs. Unset, it is in-process
(`COPILOT_SDK_DEFAULT_CONNECTION=stdio` switches the default to a spawned CLI).

| Factory | Runtime |
|---------|---------|
| `RuntimeConnection::for_in_process(...)` | Loaded into this process |
| `RuntimeConnection::for_spawned_stdio(path, args, environment, working_directory, ...)` | Child process over stdio |
| `RuntimeConnection::for_spawned_tcp(port, connection_token, path, args, ...)` | Child process as a loopback TCP server |
| `RuntimeConnection::for_tcp(host, port, connection_token)` | Attach to a running server |
| `RuntimeConnection::for_parent_process()` | Attach to the parent's stdio (extensions) |

A spawned CLI named without a directory (default `copilot`) is found on `PATH` in the
shell's order; set `COPILOT_CLI_PATH` to skip the lookup. Other client settings are
grouped under `observability`, `github`, `models`, `plugins`, `extensions`,
`installations`, `network`, and `entra`.

## Client lifetime and cancellation

```cpp
std::stop_source cancel;
auto starting = client.start(cancel.get_token());   // request_stop() cancels the start

auto errors = client.stop().get();                  // graceful; detaches share one 10 s deadline
client.stop(std::chrono::steady_clock::now() + 1s); // bounded
client.force_stop();                                // kill the runtime now
client.abort();                                     // fail pending requests, do not wait
```

- One start runs at a time. Calls that need a connection (`ping()`,
  `create_session()`, ...) join the start in progress.
- Most client and session calls take an optional `std::stop_token`. A stop request
  fails only that call, at once, with `RequestCancelledError`, and asks the runtime to
  cancel it.
- A create/resume cancelled after the runtime made the session reports its id in
  `RequestCancelledError::session_id()`; the SDK removes the session in the background.
- `stop()`, `force_stop()` and `abort()` end any start in progress with `StartCancelled`;
  the client can be started again.

## Sessions

`CreateSessionOptions` / `ResumeSessionOptions` keep `model`, `client_name`,
`system_message`, and `working_directory` at the root; everything else is grouped:

| Group | Common fields |
|-------|---------------|
| `tools` | `definitions`, `available_tools`, `excluded_tools`, `search` |
| `permissions` | `on_request`, `on_request_with_context`, `sandbox`, `mode` |
| `events` | `streaming`, `on_event` |
| `inference` | `reasoning_effort`, `providers`, `models`, `default_provider` |
| `interaction` | `on_user_input_request`, `on_elicitation_request`, `commands` |
| `agents` | `definitions`, `default_agent`, `selected` |
| `mcp` | `servers`, `on_auth_request` |
| `hooks` | `handlers`, `directories` |
| `execution` | `limits`, `max_tool_turns`, `autopilot` |
| `state`, `instructions`, `skills`, `github`, `filesystem`, `git`, `policy`, ... | see `include/copilot/types.hpp` |

## Custom tools

```cpp
#include <copilot/tool_builder.hpp>

auto search = copilot::ToolBuilder("search", "Search the docs")
    .param<std::string>("query", "Search query")
    .param<int>("limit", "Max results").default_value(10)
    .handler([](std::string query, int limit) { return "Results for: " + query; });

copilot::CreateSessionOptions options;
options.tools.definitions = {search};
```

`copilot::make_tool(name, description, fn, {param names})` builds a tool from a plain
function. A running handler can call `invocation.report_progress("...")`, and
`Tool::exposure = ToolExposure::Explicit` offers a tool only to custom agents that list
it. See `examples/tools.cpp` and `examples/fluent_tools.cpp`.

## Bring your own key (BYOK)

```cpp
copilot::NamedProviderConfig provider;
provider.name = "openai";
provider.type = "openai";
provider.base_url = "https://api.openai.com/v1";
provider.api_key = "sk-...";

copilot::CreateSessionOptions options;
options.inference.providers = std::vector<copilot::NamedProviderConfig>{provider};
options.inference.default_provider = "openai";
```

`copilot::ProviderConfig::from_env()` builds the same from `COPILOT_SDK_BYOK_API_KEY`,
`COPILOT_SDK_BYOK_BASE_URL`, `COPILOT_SDK_BYOK_PROVIDER_TYPE` and
`COPILOT_SDK_BYOK_MODEL`. Set `github.capi = CapiSessionOptions{.enabled = false}` for a
BYOK-only model list. See `examples/byok.cpp`.

## More features

- **Cloud sessions**: `CreateSessionOptions::cloud` runs a session on GitHub-hosted
  compute (`examples/remote_session.cpp`).
- **Peer sessions** (experimental): `Session::management()` lets sessions in separate
  processes find each other by name and exchange messages.
- **MCP servers**: local and remote server configs with OAuth handling
  (`examples/mcp_servers.cpp`).
- **Hooks, permissions, user input**: `examples/hooks.cpp`,
  `examples/permission_callback.cpp`, `examples/user_input.cpp`.
- **Advanced**: in-process runtime over the official native ABI, AHP hosting
  (`Client::start_ahp_host`), canvases and workflows, `Client::decisions()`,
  model-layer request handlers, and `Session::invoke` for any RPC in the generated
  catalog.

## Examples

| Example | Shows |
|---------|-------|
| `basic_chat` | Interactive chat loop |
| `streaming` | Streaming deltas |
| `tools`, `fluent_tools`, `resume_with_tools` | Custom tools |
| `tool_progress` | Tool execution events |
| `permission_callback` | Approving or denying tool calls |
| `user_input` | Answering the agent's questions |
| `hooks` | Tool lifecycle hooks |
| `custom_agents`, `system_prompt`, `reasoning_effort` | Session configuration |
| `mcp_servers`, `mcp/inprocess` | MCP servers (in-process needs `COPILOT_WITH_FASTMCPP`) |
| `attachments` | File and directory attachments |
| `byok` | Your own model provider |
| `list_models` | Model discovery |
| `compaction_events` | Context compaction and usage |
| `remote_session` | Cloud sessions |
| `instruction_directories` | Per-session instruction directories |

## Protocol types

`include/copilot/generated/` holds wire types generated from the official CLI schemas;
`schemas/official-baseline.json` pins the schema version and hashes, and
`include/copilot/generated/schema_coverage.hpp` records what is covered. The hand-written
API in `include/copilot/` is the layer most code should use.

```sh
cmake --build build --target copilot_codegen        # regenerate from the baseline
cmake --build build --target copilot_codegen_check  # fail if generated headers are stale
```

## Related projects

| Project | Description |
|---------|-------------|
| [claude-agent-sdk-cpp](https://github.com/0xeb/claude-agent-sdk-cpp) | C++ port of the Claude Agent SDK |
| [claude-agent-sdk-dotnet](https://github.com/0xeb/claude-agent-sdk-dotnet) | .NET port of the Claude Agent SDK |
| [fastmcpp](https://github.com/0xeb/fastmcpp) | C++ port of FastMCP |
| [libagents](https://github.com/0xeb/libagents) | One C++ API over several agent providers |

Used by [windbg_copilot](https://github.com/0xeb/windbg_copilot) and
[lldb_copilot](https://github.com/0xeb/lldb_copilot).

## License

MIT. Copyright 2025 Elias Bachaalany ([@0xeb](https://github.com/0xeb)). See
[LICENSE](LICENSE).
