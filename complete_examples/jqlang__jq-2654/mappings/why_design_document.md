# Why the design document adds information

The issue-only text names an exit-code symptom but does not identify the main
loop branch, the no-result path that must remain unchanged, or the shell test
that distinguishes the two outcomes. The design document makes those
constraints explicit without supplying the reference edit. A failed agent can
therefore be localized correctly yet still reuse the wrong status or alter
unrelated exit paths, which the target test exposes.
