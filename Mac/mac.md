## Mac

<https://github.com/gobijan/shoe> terminal

### Memory /CPU /Network  monitor
<https://github.com/Ahmadjondev/MacMonitor>

## Disk Space Cleaner for Mac and Windows

<https://mangodisk.app/>

### Voice assistant
<https://opensuperwhisper.com/>

<https://betterwispr.com/>

<https://wisprflow.ai/>

<https://habr.com/ru/companies/gigapisar/articles/1088630/>


### Configure a shortcut to pronounce selected text.
```
1. Open System Settings → Accessibility → Read & Speak (called Spoken Content on some macOS versions).
2. Enable Speak selection.
3. Set a keyboard shortcut. The usual default is Option + Esc.
4. select a word, and press the shortcut.
```
## _

<https://habr.com/ru/companies/ringo_mdm/articles/1064572/> Mac console commands not available on Linux


<https://github.com/open-saas-directory/awesome-native-macosx-apps>

<https://nextpad.org/> NextPad++

### caffeinate - prevents your MacBook from sleeping even with the lid closed

В macOS для предотвращения перехода дисплея в режим сна используется команда:
caffeinate -d

Экран не будет засыпать, пока команда работает. Чтобы остановить - Ctrl+C.  
Если нужно ещё и не давать самому Mac засыпать:  
caffeinate -di


<https://news.ycombinator.com/item?id=48701512>

<https://scottwillsey.com/building-and-shipping-mac-and-ios-apps-without-ever-opening-xcode/>  
<https://news.ycombinator.com/item?id=48896665>


https://pastfly.github.io/Selective-Remote/

### Rex terminal
https://habr.com/ru/articles/1116140/

## Jupyter
```
  ~ % python3 -m venv ~/jupyter-env
  ~ % source ~/jupyter-env/bin/activate
  ~ % pip install notebook
  ~ % jupyter notebook
```
http://localhost:8888/

### JupyterLab
```
  python3 -m venv ~/jupyterlab-env
  source ~/jupyterlab-env/bin/activate
  pip install jupyterlab
  jupyter lab
```
<img width="698" height="311" alt="image" src="https://github.com/user-attachments/assets/483da7fb-9ddb-40c5-b1e8-9ef8c98b885e" />

## Gemini Notebook
<https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/>
<https://news.ycombinator.com/item?id=48936451>
https://notebooker.ai/
<https://www.open-notebook.ai/>
<https://github.com/eryabyshev/open-notebook-app>

## brew
```
==> New Formulae
ansible@13: Automate deployment, configuration, and upgrading
asccli: App Store Connect CLI to manage apps, versions, and screenshots
aube: Fast Node.js package manager
avisynthplus: Improved version of the AviSynth frameserver
baguette: Headless iOS Simulator manager and host-side input injection for iOS 26
btdu: Sampling disk usage profiler for btrfs
bttf: CLI tool for datetime arithmetic, parsing, formatting and more
bumblebee: Read-only developer endpoint scanner for supply-chain exposure
bun: Incredibly fast JavaScript runtime, bundler, test runner, and package manager
cargo-show-asm: Show assembly, LLVM-IR, MIR, and WASM generated for Rust code
cc-switch-cli: All-in-one assistant tool for Claude Code, Codex, Gemini, OpenCode and OpenClaw
cloudmonkey: Apache CloudStack CloudMonkey CLI
concord: Terminal user interface client for Discord
container-use: Dev envs for coding agents. Run multiple agents safely with your stack
cozypkg: CLI for managing Cozystack packages
dz6: Fast Vim-inspired TUI hex editor
eas-cli: Command-line tool for working with Expo Application Services
ec: TUI 3-way git mergetool
elio: Batteries-included terminal file manager with rich previews
ghcid: Very low feature GHCi based IDE
ghcitty: Fast, friendly GHCi
gixy: NGINX configuration static analyzer focused on security
goenv@2: Go version management
herdr: Agent multiplexer that lives in your terminal
hookdeck: Forward webhook events from Hookdeck to a local server
k0sctl: Bootstrapping and management tool for k0s clusters
kdash: Simple and fast dashboard for Kubernetes
keyd: Key remapping daemon for Linux
kimi-code: AI coding agent for your terminal
kubectl-explore: Better kubectl explain with the fuzzy finder
ladder: Selfhosted alternative to 12ft.io and 1ft.io HTTP web proxies
libbcg729: Encoder and decoder of the ITU G.729 Annex A/B speech codec
libcext: C utility library for Common Pipeline Library (CPL)
libredwg: DWG utilities
m4ri: Library for fast arithmetic with dense matrices over GF(2)
m4rie: Library for fast arithmetic with dense matrices over GF(2^e), 2<=e<=16
md-tui: Markdown renderer in the terminal written in rust
mercury-cli: CLI interface for Mercury banking
merman-cli: Mermaid.js, but headless, in Rust
miniz: Lossless, high-performance data compression library (zlib/Deflate)
mips-linux-gnu-binutils: GNU Binutils for mips-linux-gnu cross development
officecli: Read, edit, and automate Office documents (.docx, .xlsx, .pptx)
panache: Language server, formatter, and linter for Markdown, Quarto, and R Markdown
pitchfork: CLI for managing daemons with a focus on developer experience
pup: CLI companion with 200+ commands across 33+ Datadog products
quien: Better WHOIS and domain intelligence toolkit
ratty: GPU-rendered terminal emulator with inline 3D graphics
rmux: Terminal multiplexer with a tmux-style CLI and daemon runtime
rura: Interactive TUI scratchpad for building shell pipelines
safestringlib: Safe string operations and memory routines
sanity: Command-line interface for Sanity
satellite-tracker: Terminal-based real-time satellite tracking and orbit prediction application
sdl2-compat: SDL2 compatibility layer that uses SDL3 behind the scenes
sdl3_net: Simple cross-platform wrapper over TCP/IP sockets
speech: On-device speech toolkit for Apple Silicon: ASR, TTS, VAD, diarization
syswatch: Cross-platform system diagnostics TUI
tdf: TUI-based PDF viewer
telegram-send: Command-line tool to send Telegram messages
threatdeck: TUI threat intelligence monitoring and alerting platform
vim-classic: Vim 8 long term support version with no LLM-generated code
vs-preview: Previewer for VapourSynth scripts
vulcain: Fast and idiomatic client-driven REST APIs
wl-clipboard: Command-line copy/paste utilities for Wayland
wtype: Xdotool type for wayland
wx-cli: WeChat 4.x local data CLI with daemon architecture
zot: Lightweight coding agent harness written in Go
==> New Casks
activitywatch@beta: Time tracker
agentsmesh: AI agent workforce platform
airi: AI companion and VTuber application
atomcode: Open-source terminal AI coding agent
auto-subs: Subtitle generator for audio and video files
buzz: Transcribe and translate audio
cc-pocket: Remote client for Codex and Claude coding agents
choragus: Sonos controller
chronoid: Automatic time tracker and productivity insights app
clickshare: Client for wireless screen sharing with Barco conferencing systems
dbx: Database management tool
devin-cli: Coding agent with Devin Cloud integration
dfu-blaster-pro: Utility to put Apple silicon Macs into DFU mode for restore
dotnet-reactor: .NET code protection and obfuscation tool
dusklight: Reverse-engineered reimplementation of Twilight Princess
dwellclick: Assistive app for clicking without physically pressing a mouse button
eurkey-next: Keyboard layout for Europeans, coders, and translators
exo: Run AI models locally across multiple devices
facescreen: Camera and text overlay for presentations and screen sharing
font-geist-pixel
font-montenegrin-gothic-one
font-pliant
font-xiaolai
font-xiaolai-mono
ghostvm: Native macOS Virtual Machines for Apple Silicon
grok-build: Extensible coding agent for the terminal
groove-omnidialer: Outbound sales dialer for making and managing calls
harvest: Time tracking application
ibm-notifier: Agent that displays custom notifications and alerts to end users
keyscreen: Show key presses on screen
macmd-viewer: Markdown viewer with QuickLook and Mermaid support
macparakeet: Local speech-to-text, transcription, and meeting recording
mactools: Menu bar toolbox
maestri: Canvas for agent orchestration
meetily: Meeting transcription and analysis application
microsoft-365-copilot: AI-first productivity assistant for Microsoft 365
microsoft-remote-help: Screen sharing and assistance tool for enterprise IT support
mindmanager: Mind mapping and visual work-management tool
mirai: Inference engine for AI models
mister-plimsoll: Storage volume usage monitoring and fullness notifications
open-island: Native companion app for AI coding agents
openlogi: Local-first alternative to Logitech Options+ for HID++ devices
openpencil: Open-source design editor compatible with Figma
ping-island: Menu bar status for coding agent sessions
power-monitor: Reports power adapter and battery status
rcmd: App switcher driven by the Right Command key
shade: AI-powered media storage and asset management platform
shichizip-zs: 7-Zip derivative GUI based on mcmilk/7-Zip-zstd
smoothcapture: Screen recorder and video editor
tangleguard-cli: Codebase Architecture Context via the CLI for LLMs and Humans
terax: Terminal-first AI-native developer workspace
tldraw: Editor for .tldr files
trickster: Quickly access recently changed or modified files with a keyboard shortcut
tuna: Application launcher
vmlx: Run local AI models on Apple Silicon
whatcable: Menu bar app for USB-C cable diagnostics
yojam: Open links in selected browser, profiles, or apps
```
