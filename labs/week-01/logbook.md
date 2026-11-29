# Engineer's Logbook

*Honourable Guild of Enginewrights — Ex Vapore, Ordo*

Copy this into your week's folder as `logbook.md` and fill it in as you
work. Paste your wax seals where marked — that's how a milestone gets
marked done.

Write it the way you'd explain the week to a classmate who missed it:
plain sentences, no polish. An honest half-answer under "what it
means" — *I got the seal but I'm still fuzzy on why the second run
differed* — beats a confident sentence you don't believe, and it tells
me where to start when you bring it to studio.

**Name:** Andy Hobbie
**Week:** 1
**Work Order No.:** 1

## Milestone 1
**What I did:**
I ran the four smoke-test commands to verify that my Linux environment was configured correctly and had the required tools installed.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/comp3100-student/labs/week-01/check'
Makefile
  ~~~ WAX SEAL of the Guild: 918F632F ~~~
  (Paste this seal into your logbook under Milestone 1.)
make: Leaving directory '/mnt/c/Users/johnh/comp3100-student/labs/week-01/check'
```
**What it means:**
These commands verified that my Linux environment was properly configured and contained the tools needed for the course.
## Milestone 2
**What I did:**
Explored the ~/enginehouse directory and found four subdirectories: inbox, ledgers, machinery, and spool. Using ls, file, cat, and wc, I exampined the inbox contents and found a noticeboard file and a punch-card fragment containing twelve rows.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/comp3100-student/labs/week-01/check'
  ~~~ WAX SEAL of the Guild: EE2D2911 ~~~
  (Paste this seal into your logbook under Milestone 2.)
make: Leaving directory '/mnt/c/Users/johnh/comp3100-student/labs/week-01/check'
```
**What it means:**
It helped me practice navigating the Linux filesystem and reading files from the command line. It also showed how several simple shell commands can be combined to look at information stored on a system. 
## Milestone 3
**What I did:**
I used whatis, man, and man -k to explore Linux manual pages and learn how the manual system is organized. I sldo learned the difference between write(1) and write(2).
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/comp3100-student/labs/week-01/check'
  ~~~ WAX SEAL of the Guild: 22664701 ~~~
  (Paste this seal into your logbook under Milestone 3.)
make: Leaving directory '/mnt/c/Users/johnh/comp3100-student/labs/week-01/check'
```
**What it means:**
That Linux manual pages are organized into numbered sections and that the section number is part of the command's identity. Looking at the correct section helps avoid confusion when multiple manual pages share the same name.
> Fewer or more milestones this week? Copy a block above as needed.

## Reflection

1. **(Prompt 1 from the work order):**In two or three sentences: what does an operating system actually do for a program like ls? You watched it happen — the strace table in Task 1 is ls asking the OS for things, one row at a time. (zyBooks 1.1 vocabulary welcome but not required.)

An operating system provides services and resources that programs need in order to run. For a command like ls, the operating system accesses files, manages memory, amd interacts with hardware through system calls, which allow the program to get information it cannot access directly.

2. **(Prompt 2 from the work order):**The same name, write, means a chat command in section 1 and a kernel call in section 2. Why is a sectioned manual a sensible design — and when this week did the section number save you (or cost you) time?

A sectioned manual is useful because the same name can refer to different things in different contexts. this week, the section number helped tell the difference between write(1), a user command for sending messages, and write(2), a system call used by programs to write data, making it much easier to find the correct documentation.

## Sources and help

Anyone or anything that helped you this week — a classmate, a man page,
a Stack Overflow answer, an AI assistant. One line each: who or what,
and what you used it for. This is **not graded and never costs points**;
it is the habit professional engineers keep, and the syllabus asks for
it under *Academic integrity* and *Use of AI tools*.

- *(example)* Worked through the `fork` ordering with Sam in studio.
- *(example)* Used an AI assistant to explain what `EAGAIN` means in the trace.

*Nothing to report? Write "None" — that's a perfectly normal week.*

## Time spent

Roughly how long this took, start to finish: ___1.5____ hours
*No wrong answer — this just helps calibrate future work orders.*
