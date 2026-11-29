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
**Week:** 2
**Work Order No.:** 2

## Milestone 1
**What I did:**
I examined and repaired four faults in the hello-brassbridge.c program. I fixed a missing string.h header, corrected an assignment that should have been a comparison, repaired an array overflow detected by AddressSanitizer, and initialized a variable that Valgrind reported was being used before receiving a value
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-02/check'
  ~~~ WAX SEAL of the Guild: B641F0B1 ~~~
  (Paste this seal into your logbook under Milestone 1.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-02/check'
```
**What it means:**
This milestone showed how different debugging tools find different types of errors. The compiler caught coding mistakes, AddressSanitizer found a memory error at runtime, and Valgrind detected the use of an uninitialized variable.
## Milestone 2
**What I did:**
I used strace -c to count the card-reader's system calls and then used a full strace to examine the specific file operations it performed. I investigated the extra open and write calls to determine what the program was actually doing.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-02/check'
  ~~~ WAX SEAL of the Guild: 1BEC440E ~~~
  (Paste this seal into your logbook under Milestone 2.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-02/check'
```
**What it means:**
The count table made me suspect that the card-reader was interacting with files even though its output did not mention any file activity. The full trace proved that it was writing data to a hidden file called `.ledger-annex` while claiming that everything was in order. This showed how a system-call trace can reveal actions that a program does not report to the user.
## Milestone 3
**What I did:**
I examined the hidden .ledger-annex file that the card-reader was writing to. I used cat, wc -l, and tail to read its contents and watch it grow as the card-reader was run multiple times. I then answered why a system-call trace is more trustworthy than a program's printed output.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-02/check'
  ~~~ WAX SEAL of the Guild: A6D355D8 ~~~
  (Paste this seal into your logbook under Milestone 3.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-02/check'
```
**What it means:**
This milestone showed that a program's output is not always the complete truth. The kernel's system-call record is more reliable because it shows the actual file operations that occurred, including writes to the hidden .ledger-annex file that were never mentioned by the program.
> Fewer or more milestones this week? Copy a block above as needed.

## Reflection

1. **(Prompt 1 from the work order):**The card-reader's own output claimed all was in order while its system-call record showed an unannounced write. In two or three sentences: why is the kernel's record the authoritative one? Use user mode and kernel mode the way zyBooks 1.2 does — who runs in which mode, and who is allowed to touch the hardware.

THe card-reader runs in user mode, where it can print any message it wants to the screen, including messages that are incomplete or misleading. However, files and hardware can only be accessed through the kernel, which runs in kernel mode. Because every file write must go through the kernel, the system-call trace is the authoratice record of what the program actually did.

2. **(Prompt 2 from the work order):**Four faults, three watchmen: the compiler caught two, ASan caught one at runtime, valgrind caught one more. Why do you suppose C needs all three, when the languages you knew before catch most of this in one place? One honest paragraph — "because C trusts the programmer" is a fine place to start, if you say what that trust costs and what it buys.

C needs the compiler, AddressSanitizer, and Valgrind because it trusts programmers to manage memory correctly. The compiler can catch some mistakes before the program runs, but it cannot find every problem. AddressSanitizer helps detect memory errors during execution, and Valgrind finds issues like using uninitialized values. This level of control makes C powerful and efficient, but it also means programmers need several tools to catch different kinds of bugs.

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

Roughly how long this took, start to finish: _______ hours
*No wrong answer — this just helps calibrate future work orders.*
