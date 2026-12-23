# Linux GPU machines, software rendering and browsers

Read this for GPU tests on Linux cloud machines, windowed runs without a monitor, software rasterizers and browser runs. Driver details cover AWS and Azure. Commands were checked on **2026-11-26** where public docs exist, and [the sources](sources.md) say which.

## NVIDIA on EC2 (such as g4dn)

- Install the GRID driver from Amazon's buckets, `ec2-linux-nvidia-drivers` (and `ec2-windows-nvidia-drivers` for Windows), as the EC2 NVIDIA driver guide describes. Download it from a presigned URL with a short expiry made on the controller (`aws s3 presign s3://ec2-linux-nvidia-drivers/<key> --expires-in 600`), so no AWS key reaches the machine.
- The driver has headless display heads. An X server device section with `Option "ConnectedMonitor" "DFP-0, DFP-1"`, `NoEdidModes` mode validation and two `MetaModes` gives two displays for windowed and multi-display runs.
- Close windows through the window manager with `wmctrl -c <title>`, not `xdotool windowclose`, which destroys the window under the app.

## Wayland

Run Weston as an X client: `weston --backend=x11 --idle-time=0`. Weston's default idle time is 300 seconds. Without `--idle-time=0`, its outputs turn off after 5 idle minutes, and a Vulkan swapchain waits forever for a frame.

## Japanese input on Linux

IBus with Mozc starts in direct input mode. After `ibus engine mozc-jp`, press `Hiragana` before typing.

## Software rasterizers

- Mesa lavapipe for Vulkan and llvmpipe for OpenGL, under `xvfb-run --auto-servernum`, are cheap and run in any container. Use them for correctness, never for performance numbers.
- On an arm64 Docker host, the Mesa packages also bring hardware Vulkan drivers whose loader prints errors. Point the Vulkan loader at lavapipe alone with `VK_DRIVER_FILES=<path>`. The file is named after the CPU, such as `lvp_icd.x86_64.json` or `lvp_icd.aarch64.json`, in the distribution's ICD folder, often `/usr/share/vulkan/icd.d/`. List that folder to get the exact path.

## AMD on Azure (NG V620, Linux)

- The GPU is a virtual function that loads its firmware through the host.
- Azure's Ubuntu image blacklists `amdgpu`, and a kernel newer than the driver supports fails with `PSP firmware loading failed`. Pin the `6.8.*-azure` kernel that Microsoft supports for this size (see [Azure](azure.md#linux-on-the-amd-v620)), and check the exact version on the day.
- The `amdgpu-dkms` package can fail to compile for that kernel. Then load the kernel's own `amdgpu` module.
- The AMD OpenGL driver takes over EGL, so Mesa radeonsi cannot run beside it.
- Check the driver version that Azure supports for the size before renting (see [Azure](azure.md)).

## Ubuntu machines and sanitizers

The Ubuntu notes (`/tmp` emptied at boot, the timer from a systemd unit, unattended upgrades) and the GCC ThreadSanitizer setting `vm.mmap_rnd_bits=28` are in [AWS](aws.md#the-self-destruct-timer-on-ubuntu).

## Tests with time bounds under load

Tests with wall-clock bounds that draw through a software rasterizer, such as headless browsers, Mesa lavapipe and llvmpipe, SwiftShader and emulators without a GPU, take their speed from the CPU. When parallel compiles saturate the machine, they pass their bounds and fail although the code is right. So:

- Run those steps one at a time under a lock of their own, such as `flock ~/locks/rasterizer.lock <command>` on Linux, on the batch machine and on a [shared development machine](development-machine.md) alike. Builds take no part in that lock.
- Keep the machine's compile jobs within its vCPUs while such a step runs, as [several bundles on one machine](batches.md#memory-decides-the-parallelism-not-the-cores) describes.
- Treat a timeout under load as a failure to investigate at its root: compare the step's time on an idle machine with its time under load, and find what makes it slow. Never retry it until it passes, never raise its bound, and never count it as passed (see [flaky tests](batches.md#flaky-tests-prove-the-cause-never-hide-it)).

## Driver shader caches

Drivers cache compiled shaders on disk, so a shader compile bug shows only with an empty cache. Clear the cache before such a batch, such as `~/.cache/AMD` on Linux and `%LOCALAPPDATA%\AMD` on Windows, and the matching NVIDIA and Mesa cache folders.

## Browsers

- Headless Chrome forces software rendering, so its GPU times measure the CPU.
- Without a GPU, Chrome does not fall back to SwiftShader for WebGL by itself, and WebGL context creation fails. For software WebGL, opt in with `--enable-unsafe-swiftshader`.
- For a real GPU, start Chrome with `--enable-gpu`. On Linux that needs an X display (`DISPLAY`). On a Mac, `--use-angle=metal` selects ANGLE's Metal backend.
- WebGPU in headless Chrome on Linux depends on the GPU and driver and is not reliable: a WebGPU canvas can fail to present. Use WebGL2 there, or a machine with a supported GPU.
- Safari and Firefox can open the same served page for a look. Automated cross-browser runs can go to AWS Device Farm's desktop browsers through Selenium (see [Device Farm](device-farm.md)).
- Stop web servers and headless browsers as soon as a run ends.
- A virtual Mac's paravirtual GPU, such as that of a NoMac session or a simulator, gives no browser-graphics evidence either. A WebGL2 uniform-block crash seen on a virtual Mac did not happen on a bare-metal Mac (see [NoMac](nomac.md#what-a-session-is)).

## End a headless browser without a hang

A tool that drove headless Chrome stopped it by sending SIGTERM to the browser's whole process group. Chrome's crash handler then attached to the browser with `ptrace`, and now and then the browser stayed in state `T` (stopped) for good. The tool waited for it without a bound, so the CI job ran until its 6-hour limit. So:

1. **Ask only the browser to end.** Close it through its automation protocol, or send SIGTERM to the browser process alone. The browser ends its own helper processes.
2. **Bound every wait,** the end of the browser included, such as 30 seconds.
3. **When a bound runs out, kill the group and fail.** Send SIGKILL to the browser's process group, then fail the step with the page's log and the browser's output, so the hang is a visible failure with its evidence, never a pass.
4. **Give the CI step a `timeout-minutes`,** so a hang that the tool misses still frees the runner (see [CI and caches](ci-and-cache.md#free-ci-as-the-main-gate)).

**Prove a hang fix by counts.** A hang that comes now and then needs repeated runs on both sides: the old code hung once in 9 runs, and the fixed code passed 40 runs of 40. Report both counts, as for any flaky test (see [flaky tests](batches.md#flaky-tests-prove-the-cause-never-hide-it)).

## Sources

The process states and `ptrace` behavior come from the Linux [proc(5)](https://man7.org/linux/man-pages/man5/proc_pid_stat.5.html) and [ptrace(2)](https://man7.org/linux/man-pages/man2/ptrace.2.html) pages, checked on 2026-12-15. Checked on 2026-11-26: [NVIDIA GRID drivers on EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/nvidia-GRID-driver.html), [Linux AMD driver on Azure](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/azure-n-series-amd-gpu-driver-linux-installation-guide), [running Weston](https://wayland.pages.freedesktop.org/weston/toc/running-weston.html), [Weston man page](https://manpages.debian.org/unstable/weston/weston.1.en.html), [Vulkan loader architecture](https://github.com/KhronosGroup/Vulkan-Loader/blob/main/docs/LoaderInterfaceArchitecture.md), [SwiftShader in Chrome](https://chromium.googlesource.com/chromium/src/+/main/docs/gpu/swiftshader.md), [GPU in headless Chrome](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/docs/gpu/using-gpu-hardware-in-headless-chrome.md) and the [sanitizer workaround issue](https://github.com/actions/runner-images/issues/9491). See [sources](sources.md) for the full record.
