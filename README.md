## jattach

### JVM Dynamic Attach utility

> **Note:** this is a fork of [jattach/jattach](https://github.com/jattach/jattach) (upstream, by Andrei Pangin)
> with a set of fixes applied on top of v2.2, listed in the [changelog](CHANGELOG.md). See
> [Releases](https://github.com/marcogomiero/jattach/releases) for the current build.

The utility to send commands to a JVM process via Dynamic Attach mechanism.

All-in-one **jmap + jstack + jcmd + jinfo** functionality in a single tiny program.  
No installed JDK required, works with just JRE. Supports Linux containers.

This is the lightweight native version of HotSpot Attach API  
https://docs.oracle.com/javase/8/docs/jdk/api/attach/spec/

[Supported commands](http://hg.openjdk.java.net/jdk8u/jdk8u/hotspot/file/812ed44725b8/src/share/vm/services/attachListener.cpp#l388):
 - **load**            : load agent library
 - **properties**      : print system properties
 - **agentProperties** : print agent properties
 - **datadump**        : show heap and thread summary
 - **threaddump**      : dump all stack traces (like jstack)
 - **dumpheap**        : dump heap (like jmap)
 - **inspectheap**     : heap histogram (like jmap -histo)
 - **setflag**         : modify manageable VM flag
 - **printflag**       : print VM flag
 - **jcmd**            : execute jcmd command

### Download

Statically linked Linux binaries built from this fork are available on the
[Releases](https://github.com/marcogomiero/jattach/releases) page.

For the original, upstream-maintained binaries and package-manager installation options
(apt, apk, AUR, pkg), see [jattach/jattach](https://github.com/jattach/jattach).

### Examples
#### Load native agent

    $ jattach <pid> load <.so-path> { true | false } [ options ]

Where `true` means that the path is absolute, `false` -- the path is relative.

`options` are passed to the agent.

#### Load Java agent

Java agents are loaded by the special built-in native agent named `instrument`,
which takes .jar path and its arguments as a single options string.

    $ jattach <pid> load instrument false "javaagent.jar=arguments"

#### List available jcmd commands 

    $ jattach <pid> jcmd help -all

### Exit status

`jattach` exits with the result code sent by the JVM, or 1 if it could not attach, read the
response or write the output. Errors reported by an OpenJ9 VM give 255.

HotSpot returns 0 for `dumpheap` even when the dump failed or is incomplete: the reason is only
in the text of the response.

On Linux, a process with no SIGQUIT handler is refused unless its attach socket already exists,
because the signal would terminate it.

### Building from source

    $ make

produces `build/jattach`. See the [Makefile](Makefile) for the shared-library (`make dll`)
and RPM (`make rpm`) targets.

### Installation

For package-manager installation on Debian/Ubuntu, Alpine Linux, Archlinux and FreeBSD, see the
[upstream README](https://github.com/jattach/jattach#installation) — those packages track the
original project, not this fork.