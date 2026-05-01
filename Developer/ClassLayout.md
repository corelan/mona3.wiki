This document is a working copy - it describes the desired structure of classes in mona.py:

```
+------------------------------+
| MnDebugger                   |
+------------------------------+
Raw debugger/session interface.
Memory read/write, debugger output, conversions, formatting,
parsing helpers, command execution, logging, etc.

Ideally this should be the only class that uses libraries such as pykd

               uses / inspects

+------------------------------+
| MnProcess                    |
+------------------------------+
Represents the process being debugged.
Owns process-level memory layout, entities, threads, pointers,
and higher-level runtime structures.

  |
  +-- raw memory pages
  |
  |   +--------------------------+
  |   | MnPage                   |
  |   +--------------------------+
  |   A raw memory page/range.
  |   Exposes start, end, size, ACL/protection, state, type, etc.
  |
  +-- process pointers
  |
  |   +--------------------------+
  |   | MnPointer                |
  |   +--------------------------+
  |   Represents pointers discovered inside the process.
  |
  +-- threads
  |
  |   +--------------------------+
  |   | MnThread                 |
  |   +--------------------------+
  |   Represents a thread in the debugged process.
  |
  |      |
  |      +-- has
  |          +----------------------+
  |          | MnTeb                |
  |          +----------------------+
  |          Thread Environment Block.
  |
  |             |
  |             +-- has
  |                 +------------------+
  |                 | MnStack          |
  |                 +------------------+
  |                 Stack belonging to the thread.
  |
  +-- process environment
      |
      +--------------------------+
      | MnPeb                    |
      +--------------------------+
      Process Environment Block.
      One per process. Owns process-wide runtime lists.

          |
          +-- modules
          |
          |   +----------------------+
          |   | MnModule             |
          |   +----------------------+
          |   Loaded module / image.
          |   Internally backed by one or more MnPage ranges.
          |
          +-- heaps
              |
              +----------------------+
              | MnHeap               |
              +----------------------+
              Represents a process heap.
              Internally backed by one or more MnPage ranges.
              Heap type can be NT or Segment.

                  |
                  +-- has segments
                  |
                  |   +------------------+
                  |   | MnSegment        |
                  |   +------------------+
                  |   Heap segment.
                  |   Should probably have a type flag:
                  |   NT segment vs Segment Heap segment.
                  |
                  |      |
                  |      +-- if NT heap segment
                  |      |
                  |      |   +--------------+
                  |      |   | MnChunk      |
                  |      |   +--------------+
                  |      |   Heap chunk.
                  |      |
                  |      |   +----------------------+
                  |      |   | MnLFHSubSegment       |
                  |      |   +----------------------+
                  |      |   Low Fragmentation Heap subsegment.
                  |      |
                  |      |      |
                  |      |      +-- has
                  |      |          +--------------+
                  |      |          | MnChunk      |
                  |      |          +--------------+
                  |      |          LFH chunk.
                  |      |
                  |      +-- if Segment Heap segment
                  |          |
                  |          +----------------------+
                  |          | MnBackEndBlock       |
                  |          +----------------------+
                  |          Segment Heap backend block.
                  |
                  +-- if NT heap
                  |
                  |   +------------------+
                  |   | MnVADBlock       |
                  |   +------------------+
                  |   VirtualAllocdBlocks belonging to the NT heap.
                  |
                  +-- if Segment heap
                      |
                      +------------------+
                      | LargeBlocks      |
                      +------------------+
                      Segment Heap large blocks.
                      Possible future class: MnLargeBlock.
```