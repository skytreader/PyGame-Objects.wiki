From commit 1b1c9adb11b2e5dba5032379c6b1e93b93d1cf68 (with additions)

Milestone1, as tagged, should be considered version 0.1.0.

We are skipping straight to minor version 0.3.0 because between Milestone1 and
today, a lot of functionality has been added without being properly noted in
version numbers.

Patches and minor versions (whichever needs updating) will be updated weekly.
Again, they will only be updated, if and only if changes which merit that
update were pushed within the week. During the week, the version string will have a "-dev" suffix. A commit made on Sundays (usually GMT+8) will remove the "-dev" suffic marking off the version increment as final.

Missing tests/coverage are considered bugs.

New features do not increment the minor version until complete. So long as it is a work in progress it can only increment the patch version.