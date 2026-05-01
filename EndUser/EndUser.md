# Mona.py end-user manual

This document explains how to run `mona`, how to get help for individual commands, how global options influence searches, and where to find the full command reference.

## Table of Contents

- [Running mona](#running-mona)
- [Global options](#global-options)
- [Available commands](#available-commands)

## Running mona

You can run `mona` from both **WinDBG / WinDBGX** and **Immunity Debugger**.

### Running mona in WinDBG / WinDBGX

In WinDBG, `mona` is typically launched through **PyKD** and Python 3.9:

```text
!load pykd
!py -3.9 C:\Tools\mona3\mona.py
```

That works, but it is much more convenient to create an alias so you can simply run:

```text
!mona
```

Create the alias like this:

```text
as !mona !py -3.9 C:\Tools\mona3\mona.py
```

If you are using **WinDBG Classic**, use the debugger `-c` flag when launching it so PyKD is loaded and the alias is created automatically at startup:

```text
windbg.exe -hd -c "!load pykd; as !mona !py -3.9 C:\Tools\mona3\mona.py"
```

This is the recommended way to work, because it lets you open WinDBG and immediately use `!mona` without having to manually run setup commands every session.

For **WinDBGX**, you can do the same setup once through the startup settings:

1. Go to `File > Settings > Debugging settings > Startup`
2. Add:

```text
!load pykd
as !mona !py -3.9 C:\Tools\mona3\mona.py
```

### Running mona in Immunity Debugger

In Immunity, `mona.py` is run as a PyCommand. Once `mona.py` is present in the `PyCommands` folder and Python 2.7 is available, you can simply start Immunity Debugger and run:

```text
!mona
```

If `C:\Python27` is not in your system `PATH`, start Immunity through a small launcher batch file that temporarily adds the Python 2.7 folder to `PATH` before launching `immunitydebugger.exe`.

### Getting help for a command

To get usage information for a specific command, either:

- run the command with `-h`
- run `!mona help <command>`


## Global options

Most search-style commands in `mona` are affected by **global options**. In other words: when you ask `mona` to search for pointers, gadgets, modules, or related results, the output is filtered not only by the command itself, but also by any global filters you provide.

Many commands already have **default filters** built in. Global options let you override or refine those defaults.

There are **two main types** of global options:

### 1. Module filters

These options control **which modules or memory regions are searched**.

- `-m <modules>`: only search the specified modules. This overrides other module criteria.
- `-cm <criteria>`: apply module-selection criteria such as `aslr`, `rebase`, `safeseh`, `nx`, and `os`.
- `-o`: exclude operating system modules from search operations.
- `-n`: skip modules whose addresses start with a null byte.

Examples:

```text
-m "essfunc.dll"
-m "essfunc.dll,libspp.dll"
-m *
-cm aslr=false,rebase=false,safeseh=false
-cm os=false
```

Use module filters when you want to constrain the search to likely useful modules, or when you want to override the default module-selection behavior of a command.

### 2. Pointer and result filters

These options control **what kind of pointers or results are returned** after the search is performed.

- `-cp <criteria>`: require returned pointers to match specific byte properties.
- `-cpb <badchars>`: exclude pointers that contain specific bad characters.
- `-x <level>`: limit results by page access level such as `X`, `RX`, `RWX`, `R`, or `*`.
- `-p <number>`: limit the number of results returned.

Examples:

```text
-cp nonull
-cp asciiprint
-cpb "\x00\x0a\x0d"
-x X
-x RWX
-p 5
```

These filters are especially useful during exploit development, where the “right” pointer is often not just a valid pointer, but one that also avoids bad characters, lands in executable memory, or matches a printable/alphanumeric constraint.

### Why this matters

When a command says it searches for pointers or gadgets, the actual result set is shaped by:

1. the command's own default behavior
2. any module filters you provide
3. any pointer/result filters you provide

So if a command appears to “miss” a result, the explanation is often that a default filter or a global option excluded it.

For more background on default filters and global-option behavior, see:

- [Mona v3 release notes - Global options / default filters](https://www.corelan.be/index.php/2026/05/01/mona-v3-released/#Global_options_default_filters)
- [mona.py - the manual](https://www.corelan.be/index.php/2011/07/14/mona-py-the-manual/)

## Available commands

The full command reference is documented in the companion [Commands](wiki/Commands) page.

That page lists every available command, including aliases, debugger compatibility, architecture support, usage summaries, and arguments. Use it as the primary reference when you want to look up what a command does or which debugger/architecture combinations it supports.
