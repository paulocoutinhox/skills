# XPLPC sources

Checked on 2026-11-05 through upstream main, and checked again on 2026-11-18 against upstream main
commit `377405b256a1cde4c94cdcbc34500d30dd0effb1`. Read the current README and features when you use
the skill for real work.

- [README](https://github.com/xplpc/xplpc/blob/main/README.md): Purpose, transport, supported hosts,
  typed requests, callback and waiting forms, and which language guide to read.
- [General](https://github.com/xplpc/xplpc/blob/main/docs/general.md): Environment and native tooling.
- [C++](https://github.com/xplpc/xplpc/blob/main/docs/cxx.md): C++20, initialization, custom-data build,
  response thread, callSync, DataView, and sanitizer commands.
- [Swift](https://github.com/xplpc/xplpc/blob/main/docs/swift.md): Framework lifecycle, actor and
  callback delivery, target slices, SPM archive/checksum, generated sample, and buffer borrow scope.
- [Kotlin](https://github.com/xplpc/xplpc/blob/main/docs/kotlin.md): Android initialization, JNI/AAR,
  coroutine versus callback thread, shared tests, and R8 serialization rules.
- [C++ custom data](https://github.com/xplpc/xplpc/blob/main/docs/cxx.md#how-to-build-the-library-for-c):
  checked 2026-11-18. It covers `XPLPC_CUSTOM_DATA_PATH`, `XPLPC_CUSTOM_DATA_INCLUDE_PATH`, `XPLPC_SRC_FILES`,
  sample content in the prebuilt AAR/XCFramework, calls refused before `XPLPC::initialize`, and
  sanitizer tasks.
- [Swift packaging](https://github.com/xplpc/xplpc/blob/main/docs/swift.md): Checked 2026-11-18.
  It covers `apple` platform slices, the Catalyst `vtool -show-build` check, and SPM archive/checksum
  regeneration.
- [Formatting](https://github.com/xplpc/xplpc/blob/main/.clang-format): Checked 2026-11-18. The upstream
  C++ style sets `ColumnLimit: 0`. The general guide lists each language's format task.
- [Swift requirements](https://github.com/xplpc/xplpc/blob/main/docs/swift.md#requirements): Checked
  2026-11-18. Framework minimum of iOS 12, tvOS 12, watchOS 5, Mac Catalyst 13.1, macOS 10.15, and the
  higher iOS 13, tvOS 13, watchOS 6 minimum for Swift `callAsync`.
- [CLI reference for uv](https://docs.astral.sh/uv/reference/cli/): Checked 2026-11-18. The command `uv run --no-project`
  skips project discovery but still runs in an active virtual environment, or one found in the current
  or a parent directory. So it uses the checkout's `.venv` created by `uv venv`.
- [Dependency managers](https://github.com/xplpc/xplpc/blob/main/docs/dependency-manager.md): CPM/Conan.
- [Task dispatcher](https://github.com/xplpc/xplpc/blob/main/xplpc.py): Real options and explicit task
  registration. There is no automatic commands-folder extension.

Owner conventions add separate class, enum and view files, explicit classes and namespaces, readable
blocks, and Python/uv for glue code requested separately. These do not change the real upstream ABI
or entrypoints.
