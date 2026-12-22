# Changelog

Changes of this fork on top of jattach 2.2.

## Unreleased

### Fixed

- Linux: do not send SIGQUIT to a process that has no handler for it. The signal
  killed non-Java processes, JVMs still starting and JVMs running with `-Xrs`
  whose attach socket had been deleted.
- Exit with 1 when the output cannot be written (for example, disk full) or when
  reading the HotSpot response fails halfway. Both cases returned 0.
- OpenJ9: exit with 255 when the VM reports an error. It returned 0.
- OpenJ9: print `\uXXXX` escapes as UTF-8, so thread names with accented letters
  are readable.
- OpenJ9: out-of-bounds read on a response ending with a backslash.
- Windows: attach to a process of another user as Administrator. Since 2.3 the
  debug privilege was dropped before opening the process.
- Report a timeout as "Operation timed out" instead of "No such file or
  directory" when the JVM does not open the attach socket.
- Reject process IDs with trailing characters or out of range.

## 2.3

- OpenJ9: memory leaks in `read_response`, errors from `semop` and `write` are
  reported.
- Linux: memory leak in the container PID lookup.
- Windows: error messages go to stderr, remote memory is freed on failure, the
  pipe name includes the process ID.
- Release workflow that publishes a static Linux binary.
