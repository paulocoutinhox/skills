# The person's own machines

Read this when a batch uses the person's daily machine, a spare machine or a laptop reached over SSH. Own machines cost nothing per hour, so they come first. They are also the machines the person needs for daily work, so they must never freeze, fill up or show surprise windows.

## The daily machine must never freeze

Parallel builds that each take every core, such as five builds at about 14 jobs each, push a laptop's load average past 100 and freeze it. Rules for the daily machine:

- Run one build at a time behind a lock, at the lowest priority, with a small fixed number of compile jobs that the person chooses. One person chose 4 jobs on a 15-core daily machine.
  - On macOS: `/usr/bin/lockf -k <lock file> nice -n 19 ninja -C <build folder> -j 4`.
  - Linux: `flock <lock file> nice -n 19 ninja -C <build folder> -j 4`.
- Reserve the lock for work that only this machine can do, such as Apple builds, simulators and a local emulator. Send everything else to the batch line or to a [shared development machine](development-machine.md), because a lock queue full of Linux work starves the Apple work.
- **The lock is usually the bottleneck.** Measure its queue before planning the day: count the processes that wait on it, such as `pgrep -f 'lockf -k <lock file>' | wc -l` on macOS or `pgrep -f 'flock <lock file>' | wc -l` on Linux, where one of them holds the lock. When work waits, move every check that does not need this machine, such as Linux Docker runs and load tests, to the cloud Linux machine of the next batch, so the lock serves only platform-only work.
- A line of work that needs fast test iterations can get a targeted incremental build of only its test targets under the lock, when the lock is free and no Apple work is waiting.

Quick checks need no lock. Check one file at a time with `nice -n 19 clang -fsyntax-only <file>`, using that file's flags from `compile_commands.json` plus the warnings that the CI compilers add, such as `-Wmissing-field-initializers`, `-Wmissing-designated-field-initializers` and `-Wshadow`. A syntax check finds many compile errors in seconds without a build.

## Disk

Build folders of finished work fill a local disk until builds fail for lack of space. Rules:

- Delete the build folders of finished work as soon as its results are recorded.
- Check that at least 30 GB is free before a big build (`df -h <folder>`), and stop with a sentence if it is not.
- For day-to-day builds, keep no second build tree of the same code, and reuse one build folder per configuration. A gate still builds each commit in a fresh tree and build folder (see [batches](batches.md#fresh-trees-or-the-gate-is-a-lie)), and deletes it after.
- Report the free space after cleanup.

## Durable folders for agents

The operating system cleans its temporary folders by itself. macOS removes files under `/tmp` and the per-user temporary folder (`$TMPDIR`) that nobody touched for about three days, from a daily job that `dirhelper` runs. Linux empties `/tmp` at boot on Ubuntu, and `systemd-tmpfiles` removes old files on the schedule that `tmpfiles.d` sets. A worktree kept there loses its `.git` file and the uncommitted work in it, a batch tool loses its scripts, and a session's notes vanish. So:

- Keep worktrees, bundles, batch tools, state files and the handoff file in durable folders, such as a work folder under the home folder, never under the system temporary folder or an agent client's scratch folder inside it.
- Keep in a scratch folder only what can vanish without loss, such as the output of one command.
- Commit work in progress before any pause, such as the end of a session or a switch of account, and push it when the branch is shared, so nothing exists only in a working tree.

## Docker for Linux reproduction

Docker on the local machine reproduces most Linux CI failures cheaply, without a cloud run, as long as the build lock has room. When the lock has a queue, the same container runs on the cloud Linux machine instead. Use the CI's own image or a matching distribution. Docker on an Apple silicon Mac runs arm64 Linux by default, so an x86-64-only failure still needs an x86-64 machine. Software rasterizers, such as Mesa lavapipe and llvmpipe, run in any container (see [Linux GPU and browsers](linux-gpu-and-browsers.md)).

## Devices and simulators on the daily machine

- Always name the device: `--device <id>`, `adb -s <serial>`, `ANDROID_SERIAL=<serial>`.
- Never touch a physical device that belongs to the person's daily use.
- Use only simulators and emulators that already exist, and shut down the ones the run booted.
- Check that another project on the same machine is not using the simulator.
- Uninstall what the tests installed.
- Never open app windows on the person's screen. Use headless runs, simulators without a window, the emulator with `-no-window`, headless browsers or the cloud.

[Device testing](device-testing.md) has the full rules.

## A person's own Windows laptop

A Windows laptop is great for MSVC builds and tests at no cost. Set it up once:

1. Ask the person to install the OpenSSH Server and add the controller's public key. For an account in the Administrators group, Windows reads `C:\ProgramData\ssh\administrators_authorized_keys`, whose permissions must allow only Administrators and SYSTEM. Then use `ssh -o BatchMode=yes <user>@<host>`.
2. If the person gave a password in the chat, never write it anywhere. Ask them to install the key instead.
3. Check the free disk and clean it before the first run, since a laptop in daily use often has only a few GB free.
4. Keep a clean clone in a fixed folder, detached at main.

Each run checks out the bundle, builds, tests and then deletes the build folder, the bundle, the logs and the test leftovers in `%TEMP%`. Report the free disk space at the end.

Do no work twice on a slow machine. Build each commit of a line on its own, so every commit is proven to compile, and run the tests only at the head. Test runs at the earlier commits add little, since the head is what lands and CI tests it too. On a Windows laptop this cuts a line of several commits by about a third or more, such as from nine to eleven hours down to about six. The first fresh tree pays the cache misses of a prebuilt dependency package once, so expect it to be the slowest, and later trees read that package from the cache.

An SSH session on Windows has no desktop. Swapchain, OpenGL window and UI tests skip there. Tell the person which tests that leaves for a desktop VM or for a scheduled task in a signed-in session (see [Windows desktop tests](windows-desktop.md)). A full cold test build of a large C++ project on such a laptop takes about an hour, a first estimate to replace with your own measurement.

Send code to Windows as git bundles. A tar made on macOS carries files that break a Windows build (see [Windows desktop tests](windows-desktop.md#files-from-macos)).

## A person's own Linux or Mac machine over SSH

Install the controller's public key once, then use `ssh -o BatchMode=yes <user>@<host>`. The option `BatchMode=yes` makes SSH fail at once instead of asking for a password. Keep a clean clone in a fixed folder, run the bundle in a fresh worktree, and clean up after it as above.

A Mac that someone is using is not a place for Mac UI tests, which move the pointer and type into the front app. Use it for builds, simulator tests and command-line tests only (see [Apple platforms](apple-platforms.md)).

## Sources

Checked on 2026-11-26: [flock](https://man7.org/linux/man-pages/man1/flock.1.html), [Clang command line](https://clang.llvm.org/docs/ClangCommandLineReference.html), [OpenSSH key management on Windows](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement) and [git worktree](https://git-scm.com/docs/git-worktree). The `lockf` tool of macOS is described in `man lockf`. Checked on 2026-12-14: the macOS cleaning of temporary folders in `/System/Library/LaunchDaemons/com.apple.bsd.dirhelper.plist`, whose `CLEAN_FILES_OLDER_THAN_DAYS` is 3, and [tmpfiles.d](https://www.freedesktop.org/software/systemd/man/latest/tmpfiles.d.html). See [sources](sources.md) for the full record.
