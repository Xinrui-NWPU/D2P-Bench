# Why the design document adds information

This refactoring cannot be judged by runtime behavior alone. A patch can leave
all JSON behavior unchanged while failing to replace the global preprocessor
hack or while exposing too many private members. The design document separates
the intended structural change from the preserved public behavior, and the
mapping identifies both the test build and the structural checks needed to
evaluate it.
