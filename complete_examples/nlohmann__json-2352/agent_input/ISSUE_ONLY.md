# Issue-only input (comparison)

The task asks the project to remove the `#define private public` workaround
from tests and provide a controlled test-only access mechanism. The issue-level
statement does not enumerate which internal classes are inspected, how normal
builds must retain private access, or which test files must switch their
configuration.

The companion design document states those constraints and identifies the
access-label and macro locations without prescribing unrelated API changes.
