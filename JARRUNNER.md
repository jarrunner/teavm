# jarrunner/teavm

A fork of [konsoletyper/teavm](https://github.com/konsoletyper/teavm), kept for [jarrunner/jr](https://github.com/jarrunner/jr), a Java launcher built with TeaVM's C backend and compiled with llvm-mingw (Windows), clang (macOS) and zig (Linux).

The fork exists so that jr builds from source fixes rather than by editing the generated C after the fact. Each fix is a small separate commit meant to go upstream; nothing here is meant to diverge from TeaVM. Where each one stands upstream is noted with it.

## Branches

One branch per upstream release, cut from its tag: `0.17.0-jr` is TeaVM 0.17.0 plus (the last three are not in 0.17.0-jr.1; they go out as 0.17.0-jr.2):

- `build: make the publication groupId configurable`, so this fork can publish under its own groupId (the default stays `org.teavm`). Fork-only: not for upstream.
- `c: detect Windows by target when compiling with mingw`: mingw compilers define `__GNUC__`, so a Windows build was classified as UNIX. Not yet reported upstream.
- `c: give Address.add() a void * result`: a `char *` result does not convert to a typed pointer parameter of an `@Import` function. Not yet reported upstream.
- `c: count UTF-16 units of a C string without crashing, hanging or losing a surrogate half` (after 0.17.0-jr.1): `teavm_c16Size` passed NULL to `mbrtoc16`, which glibc dereferences for the second half of a surrogate pair, so an emoji in an argument crashed a Linux program; it also sized such strings one unit short (UCRT) and spun forever on a string ending inside a UTF-8 sequence (macOS). Reported upstream: konsoletyper/teavm#1438.
- `c: surrogate pairs in the uchar.h fallback (macOS)` (after 0.17.0-jr.1): characters above U+FFFF became U+FFFD. Reported upstream with the one above: konsoletyper/teavm#1438.
- `js: build when Class.getEnumConstants() reaches newArrayInstance without Array.newInstance` (after 0.17.0-jr.1): a JS build failed with a NullPointerException in `ClassInfoGenerator.generateNewArrayInstance` when a program used `Enum.valueOf`, `EnumSet` or `Collectors` but nothing reached `Array.newInstance`. Reported as konsoletyper/teavm#1428 and fixed upstream the same day (7914c17), so it is dropped at the next TeaVM release.

Older branches: `0.16.0-jr` carried the same three plus `c: use the uchar.h fallback for mingw's msvcrt target` (mingw declares `mbrtoc16`/`c16rtomb` only for the UCRT). That one was dropped at 0.17.0: jr builds with the UCRT llvm-mingw since 1.3.1, so nothing here needs it. TeaVM 0.17.0 added `System.exit` and `Runtime.exit` on the C backend, so jr no longer imports libc's `exit` itself.

## Artifacts

Published as `io.github.jarrunner.teavm:<artifact>:<upstream version>-jr.<n>`, with the same artifact names as TeaVM (`teavm-core`, `teavm-classlib`, `teavm-tooling`, ...). To build them into the local Maven repository:

```
gradlew :core:publishToMavenLocal :classlib:publishToMavenLocal :tools:core:publishToMavenLocal ... -Pteavm.project.version=0.17.0-jr.1 -Pteavm.publish.groupId=io.github.jarrunner.teavm
```

(jr needs `classlib`, `core`, `extension:apis`, `extension:spi`, `extension:spi-util`, `interop:core`, `jso:apis`, `jso:core`, `jso:impl`, `metaprogramming:api`, `metaprogramming:impl`, `platform`, the seven `relocated:libs:*` projects, `tools:core`, and for the Maven build `tools:maven:plugin` and `tools:deobfuscator-wasm-gc`: 22 artifacts in all.)

## New upstream release

Cut `<version>-jr` from the new tag, cherry-pick whichever of the commits above upstream has not taken, and publish `<version>-jr.1`.

## Releases on Maven Central

- `0.17.0-jr.1` (2026-12-04): the same 22 artifacts jr builds with (the 20 below plus `teavm-maven-plugin` and `teavm-wasm-gc-deobfuscator`), built from branch `0.17.0-jr` at the three commits above, one upload (deployment e0ab44b8-4bef-45bb-a558-2699465acb4d, 96.8 MB, 708 files), released the same way as 0.16.0-jr.1.
- `0.16.0-jr.1` (2026-10-09): the 20 modules jr needs (`teavm-core`, `teavm-classlib`, `teavm-tooling`, `teavm-interop`, `teavm-platform`, `teavm-jso*`, `teavm-metaprogramming-*`, `teavm-extension-*`, `teavm-relocated-libs-*`), built from this branch at the four commits above.

TeaVM's own JReleaser path (`release.sh`) did not sign on Windows with Git's gpg, so this release was staged with `publishAllPublicationsToTeavmRepository`, signed with gpg (`--pinentry-mode loopback`), and uploaded as a bundle to the Central Portal API. A repeatable release (GitHub Actions) is still to do.
