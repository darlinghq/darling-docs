# Running the tests

Darling has two kinds of tests: tests that run on your Linux system, and tests that run inside Darling.

## Host tests

These cover the parts that run on Linux, such as the launcher and the loader (`mldr`), and also the build and packaging scripts. They are registered with CTest, so you can run them from a build directory after you've [built Darling](../build-instructions.md#build-from-source):

```bash
ctest --test-dir build --output-on-failure
```

Use `-R` to run only the tests whose name matches a pattern, for example `ctest --test-dir build -R sudo`.

Some tests are skipped when a tool they need isn't installed. CTest lists them as `Skipped` and they don't count as failures, so check the list if you expected one of them to run.

If you only work on the Linux side, you don't need to build the macOS libraries. Configure with `-DDARLING_BUILD_MACHO=OFF` to build only the launcher, darlingserver, `mldr` and the other host programs. The Debian packaging runs the host tests in such a build.

## Tests that run inside Darling

Most files in the [`tests`](https://github.com/darlinghq/darling/tree/master/tests) directory are small programs for macOS that check one feature. Most of them aren't part of the CMake build, so you compile them by hand. Many have a comment at the top that says how, and what they print. For example, `tests/cfprefsd-service.c` has this near the top:

```c
// Compile in the guest: clang tests/cfprefsd-service.c -framework CoreFoundation -o /tmp/cfprefsd_service_test
// Prints "PASS: ..." and exits 0; on a prefix without the daemon the lookup fails and the test fails.
```

"The guest" is the environment inside Darling. To compile there, install the [command-line developer tools](../installing-software.md#command-line-developer-tools) in your prefix first. Then start a shell in the source tree:

```bash
cd darling
darling shell
```

`darling shell` keeps the current directory, so you can run the commands from the comment as they are. If a file has no such comment, look at which headers it includes and link the matching frameworks.

A few libraries also have tests that CMake builds and installs into Darling. They're enabled with `-DENABLE_TESTS=ON`, and some of them need the i386 slice.

Some submodules have tests of their own. See their `README.md` or their `test` or `tests` directory.

## Testing a change

After you rebuild and install Darling, run `darling shutdown` before you test. A container that's still running can keep using the old files.

If a macOS API doesn't behave as its documentation says, it helps to compile the same test program on a Mac and compare the results. Say in the pull request which macOS version you used.
