# Releases

# OxCapsule v0.5.314 - release December 10 2026
This release makes reconnecting and AMD machines more dependable.

You may update your OxCapsule clients with the command `capsule update`.

## 🔌 Connections
- When your connection to a machine drops, connecting again now always opens a fresh connection instead of trying to reuse the broken one
## 🎮 AMD Machines
- Machines with AMD graphics cards keep reporting their GPU usage, memory, power and temperature even when the card can't give every reading

# OxCapsule v0.5.300 - release December 3 2026
This release adds `capsule transaction` and adds consistency to RedHat streaming.

You may update your OxCapsule clients with the command `capsule update`.

## 🧾 Transactions
- New `capsule transaction launch` runs a set of scripts in order as a background job. If one fails, the rest are skipped. The cleanup script is always run at the end regardless of exit status
- Pick capsule machine to run on with `--machine-name` if card not needed
- Scripts that check the board can be retried automatically
- New `capsule schedule` states `timedout` and `cleanupfailed` to follow transaction progress
## 🖥️ Linux Streaming
- Streaming from RHEL machines now brings its own video libraries

# OxCapsule v0.5.294 - release November 30 2026
This release adds features to `capsule docaudit`, fixes `capsule benchmark` on Windows, improves Linux streaming, and reports GPU power and temperature from nodes.

You may update your OxCapsule clients with the command `capsule update`.

## 📈 Benchmark
- Fixed bug where `capsule benchmark` failed on Windows with a bash syntax error
## 🔑 Access
- The CLI prints clearer messages when access is denied to a specific capsule configuration.
## 🖥️ Linux Streaming
- Streaming into a Linux machine with an AMD GPU uses the GPU's hardware video encoder
- Streaming recovers faster after lost packets
## 📊 Telemetry
- Nodes with an NVIDIA or AMD GPU now report GPU power draw and temperature

# OxCapsule v0.5.279 - release November 18 2026
This release adds QOL updates to Linux streaming and sshrtc connection.

You may update your OxCapsule clients with the command `capsule update`.

## 🔌 Connectivity
- Connection no longer displays as reachable in `capsule session list` after a connection drop
## 🖥️ Linux Streaming
- Video no longer drifts out of time when frames arrive late
- Fewer packet-loss notifications
## 🗃️ UserStorage
- UserStorage mounts correctly on machines whose home folder is a symlink

# OxCapsule v0.5.275 - release November 12 2026
This release patches several bugs and adds whitelisting support.

You may update your OxCapsule clients with the command `capsule update`.

## 📰 Whitelists
- Enabled whitelisting for private environments
- Customer groups can now be locked to specific users
## 📈 `capsule benchmark`
- Fixed bug where benchmarking results do not send to the dashboard
- Improved scoring metrics on the quality of the model's answers
- Better parsing of `capsule benchmark` arguments
- Fixed issue where double quotes in scripts were swallowed on Linux and Mac machines
- Improved handling on longer sessions and slower connections
## 🐛 Bug Fixes
- Various security patches

# OxCapsule v0.5.267 - release October 29 2026
This release adds updates to docaudit, schedule and serve, as well as QOL to authentication.

You may update your OxCapsule clients with the command `capsule update`.

## 🐕‍🦺 Serve
- New `capsule serve model` flags `--gateway-timeout`, `--gateway-stream-timeout` and `--gateway-max-parallel-requests` set the gateway entry's limits when it is created
- `capsule serve model rm -m <machine>` now exits with an error when there is no teardown to run for that deployment type
## 🔑 Authentication
- Fixed bug where an HTTP error is shown if a valid token for a different Capsule environment is provided.
## 🗓️ Scheduler
- `--env KEY=VALUE` values now reach the job on every machine, not only on machines using the job runner
- Keys that aren't valid variable names are dropped with a warning

# OxCapsule v0.5.252 - release October 21 2026
This release adds fixes to schedule and docaudit, as well as improvements to authentication and UserStorage.

## 🔑 Authentication
- On Linux, all login methods, with tokens, keyrings, and token caches are compatible with each other. Only one method of logging in needs to work for you to stay logged in.
- `capsule auth login` is now saved even when CAPSULE_AUTH_TOKEN env var is set
## 🗓️ Scheduler
- `capsule schedule start --script` with a file path that doesn't exist now fails with `Script file not found` instead of uploading the path as the script
## 🔎 Docaudit
- Cancelling an audit stops its container on the machine
- `capsule docaudit run` without `--machine-name` or `--config-tag` shows a usage error instead of a stack trace
## 🗃️ UserStorage
- Reconnecting to a machine keeps a working UserStorage mount instead of remounting it, so jobs using it keep running
- Fixed bug where UserStorage fails when CAPSULE_AUTH_TOKEN is set and there's a saved login through `capsule auth login`
### Misc
- `capsule update` works for other customers set in config
- Commands no longer print a raw network stack trace when your machine is offline

# OxCapsule v0.5.240 - release October 15 2026
This release adds a new capsule command - ``capsule docaudit`` - as well as tweaks to user storage and scheduler.

### 🗓️ Scheduler
- Scheduled jobs can declare output directories to be archived and uploaded when the job ends, and choose whether the working directory is deleted afterwards
- `capsule schedule start` doesn't print the values of environment variables that would contain tokens, secrets, etc.
- `--repo` on `capsule code` or `capsule term` accepts GitHub SSH URLs
### 🗃️ UserStorage
- Improved clarity and brevity to UserStorage logging
- The mounting process exits quickly on failed mounts.
### Misc
- `sshrtc_server` writes a crash log (sshrtc_client_crash.log) when it crashes

# OxCapsule v0.5.236 - release October 8 2026
Adds QOL updates to user storage and streaming.

You may update your OxCapsule clients with the command `capsule update`.

## 🗃️ UserStorage
- Fixed issue where UserStorage mounts would be unable to add/remove their quota
- Fixed UserStorage error that would cancel the machine launch flow. 
## 🔌 Server Backend
- All OxCapsule servers come supplied with OxCapsule CLI
- Fixed issue where a docker's custom daemon.json entries were not getting preserved on certain machines
## 📺  Streaming
- Fixed syncing between the modifier keys (Ctrl, Shift, etc.)  between your local machine and the streaming machine.
- Linux: Mouse cursor no longer disappears intermittently when typing

# OxCapsule v0.5.225 - release October 1 2026
This release fixes agent chat responsiveness, adds warm-cache modelling to OxSol, and repairs user whitelisting.

You may update your OxCapsule clients with the command `capsule update`.

## 🤖 Agent
- Chat prompts no longer freeze messages in the chat. Fixed in OxTutor, OxSol and Capsule Helper.
- The first Ctrl+C of a session cancels the running turn and keeps you in the chat rather than ending the entire session. A Ctrl+C without a running session will still exit the flow.
- OxTutor's tool-approval prompt no longer blocks the loop. Ctrl+C now cancels the prompt but still remains in the session.
- OxSol's run tools accept `prior_kv_context_length`, so an agentic workload can be modeled with a warm KV cache instead of by inflating context length.
- OxSol result cards now show the prior KV context, and comparing two differing run flags for the same model no longer look identical.
## 🗃️ User Storage
- Improved consistency with UserStorage's mounting
## 🔑 Authentication
- Whitelisted users and auto-create domains now work for B2C sign-ins. The email address was read from a claim B2C does not send, so the whitelist was never consulted and user records were saved without an email address.

# OxCapsule v0.5.186 - release September 24 2026
This release adds updates to user storage, capsule serve, and capsule completion.

You may update your OxCapsule clients with the command `capsule update`.

## 🐕‍🦺 Serve
- Ray dashboard isn't published on every deployment
- serve model rm tears down the way of the deployment
- Bad deployment names are rejected on submit
- kimi-k3 recipe deploys real model
## 🗃️ User Storage
- UserStorage now stays alive and supports longer session lengths.
- UserStorage update time now instant instead of taking 10 minutes.
- Cleaner flow for switching UserStorage's mount path.
- Failing mounts are more quickly detected and cleaned up.
- Fixed bug where storage mounts could be nested on top of each other.
 ## 🔑 Authentication
- Clearer warnings for storing auth tokens in Linux keyrings
- SSH key store is closed on session teardown

# OxCapsule v0.5.170 - release September 16 2026
This release adds QOL updates to capsule streaming, agent and model serving.

You may update your OxCapsule clients with the command `capsule update`.

## 🐕‍🦺 Serve
 - `capsule serve model remove` reports reason for failure
 - Default model renamed from glm-5.2 to GLM-Large
## 🤖 Agent
 - Chat pane knows which spec you're editing and forks catalog specs into drafts
 - modify_spec refuses catalog names, points to create_spec(template_from=...)
 - New specs-listing route for the dashboard's saved-draft picker
 - Nested spec edits no longer drop sibling keys
## 📺  Streaming
- Right and middle click buttons have proper functionality
- Fixed issue where mouse cursor would teleport when showing or hiding
- Reduced resolution shimmering

# OxCapsule v0.5.163 - release September 10 2026
This release adds elevates the experience of the serve command and fixes some bugs with announcements.

You may update your OxCapsule clients with the command `capsule update`.

## 🐕‍🦺 Serve
 - IMPORTANT: **capsule serve model key** provides a simple, convenient way to access your API Key and Endpoint for OxCapsule's self-hosted models.
 - Gateway API keys are now reused per user and expire, rather than a new key being minted for each deployment.
 - The new **capsule serve model key** shows your key and refreshes it if the gateway no longer accepts it.
 - A model deployment's connection details logs no longer include the apiKey in the logs. They now carry only endpoint and model. apiKey visibility has been replaced with the new **capsule serve model key** command.
## 🤖 Agent
 - capsule agent oxsol --serve runs the HTTP/SSE channel for the OxSol dashboard, instead of chat or one-shot mode
 - OxSol catalog spec names are now matched with exact case, so specs that previously failed to resolve now load
## 🔔 Announcements
- Fixed bug where capsule would make a network call to check for new announcements on every command.

# OxCapsule v0.5.108 - release September 3 2026
This release adds QOL changes to the serve and benchmark commands. The ability to connect to Windows machines through `capsule term` has also been provided. 

You may update your OxCapsule clients with the command `capsule update`.

## 📺 Term
 - You may now access Windows machines using `capsule term`
## 📊 Benchmark
 - Adaptive formatting for results
 - Agentic phase inherent to every LLM
 - --modality passthrough for VLM
## 🐕‍🦺 Serve
- `capsule serve model list` displays available models 
- Able to remove models with 'serve model remove'
- --name flag added to `capsule serve model`, which allows the deployment of a duplicate copy of a model
- --force flag added to `capsule serve model`, which triggers a rebuild of an existing model

# OxCapsule v0.5.86 - release August 26 2026
Our newest release adds QOL improvements to streaming, announcements, and serve.

## 📢 Announcements
 - Fixed bug where OxCapsule's animated banner would overwrite and cover up announcements
## 🐕‍🦺 Serve
 - llama.cpp SYCL recipe for Intel Arc GPUs
 - Render KubeRay manifests from a caller-supplied spec
## 📺 Streaming
 - Increased Linux streaming reliability

# OxCapsule v0.5.77 - release August 20 2026
Our newest release adds a new announcements feature, and QOL improvements to streaming, authentication, and OxCapsule installation.

## 🐛 Bug Fixes
 - Simpler, single command installations for OxCapsule
 - OxCapsule handles expired CAPSULE_AUTH_TOKEN env var gracefully
## 📢 Announcements
 - New announcement feature that will display periodic announcements
## 📆 Schedule
 - Node-side job runner, opt-in per job
## 📺 Streaming
 - Fixed issue regarding blurry sessions when streaming from a Mac.

# OxCapsule v0.5.53 - release August 13 2026
This release focuses on error and bug messages for commands like `term`, `session`, `stream`, and `schedule`.

## 🐛 Tweaks and Bug Fixes
 - Capsule tracks unified NVIDIA GPU memory
 - Caught several unhandled exceptions
 - Fixed issues with storage improperly mounting/unmounting

## 📊 Langfuse Tracing
 - Added OTEL Langfuse tracing across OxCapsule agents with a proxy URL

## 📊 OxCapsule Benchmark
 - Fixed `--accel` to reject invalid values
 - Removed cmmd from default image quality set

## 💻 Streaming
- More responsive UI for window resizing
- Fixed bugs relating to the sizing and responsiveness of the overlay panel
- Mac streaming preserves source aspect ratio
- Better logging for streams

# OxCapsule v0.5.39 - release July 30 2026
This release focuses on error and bug messages for commands like `term`, `session`, `stream`, and `schedule`.

## 🐛 Tweaks and Bug Fixes
 - `capsule auth token` and `capsule status` read from environment variable CAPSULE_AUTH_TOKEN
 - `capsule session end -u` no longer case-sensitive
 - `--host-port` and `--repo` can be used together
 - `capsule stream --app` works without specifying a machine
 - `capsule schedule clear-history` clears schedule history
 - `capsule completion --help` now provides guiding instructions for how to use

## 📊 Capsule Benchmark
 - Added `--accel` for specifying computer accelerator path (e.g. Vulkan)
 - Added `capsule benchmark image` with accompanying `-r` argument

# OxCapsule v0.5.0 - release July 13 2026

Our latest OxCapsule version introduces the new `capsule agent`, `capsule orbit`, and `capsule completion` commands, as well as a variety of QOL improvements for consistency while using capsule. Also, `capsule cleanup` has been removed in favor of `capsule session`. To emulate the same behavior as `capsule cleanup`, run `capsule session endall`. 

To download the latest version, please try running "capsule update" to get the newest capsule version.

## What's New:

## 🕴️ Capsule Agent
- New `capsule agent` command to chat with or run one-shot prompts with Capsule agents
- Includes three agents: Capsule helper, OxSol AI-systems-design, and OxTutor learning agents
- Base URL compatible with OpenAI

## 🌐 Capsule Orbit
- New `capsule orbit` command (alias `capsule summary`) to show orbit overview of Capsule fleet
- Use --once flag to only show orbit screenshot, --filter flag to show specific types of machines, and --json to dump snapshot
- Refreshes every 5 minutes, manually refresh orbit view with 'R' key

## 💯 Capsule Completion
- New `capsule completion` command to generate script for autocompleting capsule commands
- Compatible with bash, fish, pwsh, zsh

## 💡 Capsule CLI Improvements
- More stable connections to capsule machines
- Headless Linux users do not need to use keyring script anymore
- `ssh`: Local port to bind connection to is now a flag at --host-port (this also works for other commands like `capsule code`) 
- `cleanup`: Command removed in favor of `capsule session`
- `session`: Much better control over ending sessions on all OS
- `benchmark`: Cleaner error handling and formatting
- `mcp`: More consistency in MCP usage

# OxCapsule v0.3.156 - release May 28 2026

Our latest OxCapsule version introduces the new `capsule claude` and `capsule comfy` commands, as well as a variety of QOL improvements for consistency while using capsule. To download the latest version, please try running "capsule update" to get the newest capsule version.

***Warning***: For headless Linux users, authentication will require an unlocked keyring service to be available on your machine. If you do not have a working keyring, use the script "[capsule-keyring-setup.sh](./capsule-keyring-setup.sh)" to setup your user.

What's New:

## 🦀 Capsule Claude
- New `capsule claude` command to connect remote machines to local Claude Code Desktop
- Specify machine name to start a terminal session with that machine in the app

## 🛏️ Capsule Comfy 
- New `capsule comfy` command for port-forwarding ComfyUI via docker container to local machine using remote machines' GPU
- Download gated models by providing HuggingFace token with --hf-token flag
- Choose not default port with --port and docker image with --image
- Has sample video and Kimodo workflows to run

## 📅 Capsule Session
- New `capsule session command` for dealing with all current capsule sessions
- `capsule session list` to list all current connections
- `capsule end` and `endall` to kill specific or all connections

## 💡 Capsule CLI Improvements
- Linux authentication lasts much longer
- Packages for Arm64 Linux client support
- Added VRAM retrieval for Apple Silicon machines
- `config`: Standardized options
- `schedule`: Added --atributes flag for resource-aware dispatch
- `benchmark`: Allow multi-segment model identifiers
- Added modelhosting configurations

# OxCapsule v0.3.127 - release April 29 2026

Our latest OxCapsule version introduces app streaming, the new `capsule schedule` and `capsule chat` commands, and a variety of quality of life improvements across the CLI and streamer. The `capsule launch` command has been deprecated in favor of `capsule terminal`. Make sure to run `capsule update` to get the newest version.

What's New:

## 🎮 App Streaming
- Stream specific applications instead of full desktops with `capsule stream --app <app-id>`
- Configuration file support for advanced streaming setups
- Only available for streaming from and to Windows machines
- Available apps are `davinci_resolve` and `blender`

## 📅 Capsule Schedule Command
- New `capsule schedule` command for running tasks on remote machines using scripts
- Can run multiple tasks concurrently
- Use `capsule schedule status` and `capsule schedule logs [task-id]` to view statuses of running tasks
- E.g. `capsule schedule start --machine-name Machine --script hello_world.sh --name "Hello World"`

## 🗨️ Capsule Chat Command
- New `capsule chat` command for conversing with models using remote machines' GPUs
- E.g. `capsule chat -u Machine Qwen/Qwen2-0.5B-Instruct`
- Use `.exit` to leave the chat

## 🤖 Capsule MCP Command
- New `capsule mcp` command for adding an mcp plugin to your agents and AI tools
- Allows agents to list machines, launch benchmarks, and run commands

## 🖥️ Capsule Status Command
- New `capsule status` command for viewing current session and connection info

## 📊 Benchmark Improvements
- Added `--idle-timeout` and `--max-session-length` arguments to `capsule benchmark`
- Disk space pre-flight check before benchmark runs

## 🖼️ `capsule stream` Improvements
- Fixed issues with `capsule stream` failing to startup and displaying black screens
- Improved `capsule stream` performance
- Improved mouse tracking in resized windows

## 💡 Capsule CLI Improvements
- `capsule launch` deprecated, and now an alias of `capsule ssh`
- Expired tokens now explicitly rejected during `auth login`
- Private capsule machines now show in `capsule list`
- Hide updater logs on macOS
- Added appropriate fallbacks for launching with `--repo`
- Added `user-storage-mount-dir` config option
- Fixes to prevent hanging sessions and reconnect attempts

## 🐚 Session Setup
- Welcome message displayed on session connect

# OxCapsule v0.3.13 - release Mar 18 2026

Our latest OxCapsule version is focused on quality of life improvements for connectivity and preventing connection dropouts. In addition, Ubuntu 22.04 compatibility was reintroduced for Linux clients. Make sure download this latest client to leverage the variety of connection fixes made by the OxCapsule team.

To download the latest version, please try running "`capsule update`" to get the newest capsule version. 
What's New:

## 🤖 Capsule Benchmark
- Website for viewing benchmark results: https://oxcapsulebenchmark.z22.web.core.windows.net/
- GPU support: RTX 5090, RTX A6000, AMD TinyBox
- Run benchmarks using either --backend vllm or --backend llamacpp
- Run capsule benchmark --help to see all available parameters

##  🔌 Connection Fixes
- Fixed issue where all connections would drop after any individual connection drops
- Fixed various bugs involving connection state tracking
- Fixed issue on Windows where connections wouldn't close ports

## 🖥️ Linux Ubuntu 22.04
- Reintroduced support for Linux Ubuntu 22.04 as a separate package

## 💡Capsule CLI Improvements
- `capsule list --filter` can filter by OS
- Log messages made more unified across commands
- Better handling of `capsule update` timeout 
- `capsule update` on Linux will download apt dependencies
- Better UI for `capsule update`

## 📦 Storage Changes
- Flexible storage quota design to control available storage

# OxCapsule v0.2.83 - release Feb 18 2026

Our latest OxCapsule version adds several new functionalities focusing on enhancing storage solutions and data transfer.

To download the latest version, please try running "`capsule update`" to get the newest capsule version. 
What's New:

## 🤖 Capsule Benchmark

- New `capsule benchmark` command: `capsule benchmark -u <machine-name> <model-name>`
- One-command LLM inference benchmarking on remote GPU machines
- Automatic GPU detection, backend selection, and optimization
- Comprehensive metrics: throughput (requests/sec, tokens/sec), TTFT, TPOT, ITL
- Supported NVIDIA GPUs: **RTX 5090, RTX A6000**
- Supported AMD/Intel GPUs: **AMD Radeon RX 7900 XTX, Intel Arc A770/B60**

## 📩 Scp Command
- New `capsule scp` command to allow copying of files between your local machine and other capsule machines.
- `capsule scp upload` to send files/folders to the remote machine
- `capsule scp download` to retrieve files/folders from a remote machine

## 💡Capsule CLI Improvements

- Docker access returned to the public environment
- Capsule tests show up on the tests Dashboard
- Fixed issue with`capsule list` for MacOS where terminals showed blackspace errors.
- Fixed warnings and crashes with `capsule stream` on MacOS
- Increased idle-timeout to 90 minutes.
- Fixed bug where machines fail to come back after a system reboot.
- Additional client logging for connections
- Significantly reduced server log spam
- Various improvements to automation and packaging
- Fixed issue where OneDrive mount would expire and fail to remount
- Package-dependent default environment
- VRAM Capacity displays for Windows machines

## 📦 Local Persistent Storage
- UserStorage directory available for use as persistent storage across machines.
- Take your data across multiple machines where it's stored between sessions

## ✅ Bashrc Override
- OxCapsule automatically preserves any edits you make to your .bashrc file
- `capsule config bashrc_override enable/disable` commands
- Enable bashrc override to override your .bashrc file on launch

## 🚀 New Launch Options
- `--options` is available when using the `ssh`, `term`, or `scp` commands, allows the passing in of ssh options.

# OxCapsule v0.2.48 - release Jan 14 2026

### What's New:

#### 🌐 Improved Connection Handling
* More stable connections, with smarter reconnect and timeout logic.
* Reduces frequency and severity of hanging sessions
* Client and server-side OxCapsule processes auto clean themselves.
* Significantly reduces situations requiring `capsule cleanup`
#### 🔍 Exec Command
* Use this command to run a command on an OxCapsule machine.
#### 🚀 Capsule CLI Improvements
* Various security improvements to the infrastructure of OxCapsule
* Clearer instructions on how to find logs
* `cap` fully available as a shortcut for `capsule`
* Improvements to GPU info provided by `capsule list`
* `capsule auth login` command times out when provided no input.
#### 🖥️ User Telemetry - Metrics on active users and sessions
* OxCapsule now track active users, sessions, and machines
* Allows for more powerful session management

#### 🚨 Known Limitations and Issues
* Docker is disabled for this update
* Windows updates can fail to remove all files and get stuck in a bad state
* `capsule list` shows blackspace for colored text on macOS

# OxCapsule v0.2.29 - release Dec 4 2025

### What's New:

#### 🔄 capsule update
* `capsule update` command added, to install any future updates to OxCapsule
* Run `capsule update --check-only` to determine whether there is a new update available

#### 🖥️ Linux login support – For systems without a browser
* You can now run OxCapsule on Linux devices. Launching is limited to the `term` and `ssh` commands.
* Login now supports fallback logic on all versions
* Download the package here: __OxCapsule_Client__

#### ⏱️ Configurable idle timeout
* Terminal-based launch commands (e.g. term, code, launch) support an idle-timeout flag for the amount of time before disconnecting from your machine.
* Set using `--idle-timeout <timeout-limit>` with a time limit (e.g. 30s, 5m, 2h, 1d)

#### 🔍 capsule list enhancements
* Displays count per machine type
* Better grouping for various GPUs 

#### 🚀 OxCapsule Fixes
* Fixed issue where small terminal width causes the banner and `capsule list` output to fail
* Fixed issue where commands would execute even if the `—help` flag was included
* `capsule ssh` made again to serve as an alias for `capsule term`
* Reconnection logic to machines made more consistent
* Added logging for various scenarios

#### 🚨 Known Issues
* OxCapsule connections will currently fail if your network uses a CGNAT, or a symmetric NAT. If you experience issues connecting to machines, please check with your internet service provider whether your network uses CGNAT.
