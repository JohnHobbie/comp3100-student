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
**Week:** 3
**Work Order No.:** 3

## Milestone 1
**What I did:**
I completed the three missing sections of the pantograph program. I used fork() to create a child process, execvp() to replace the child with a new program, and waitpid() to wait for the child to finish and collect its exit status.


**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-03/check'
  ~~~ WAX SEAL of the Guild: BA055E04 ~~~
  (Paste this seal into your logbook under Milestone 1.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-03/check'
```
**What it means:**
ODO 1: `fork()` created a copy of the process and returned different values to the parent and child so each process could identify itself.

TODO 2: `execvp()` replaced the child process's copy of the pantograph program with the command that was requested, such as `echo` or `false`.

TODO 3: `waitpid()` allowed the parent to wait for the child to finish and retrieve its actual exit status, preventing zombie processes and ensuring the correct result was reported.
## Milestone 2
**What I did:**
I ran zombie-maker in the background and used ps to locate a zombie process. I captured the zombie's information in zombie-sighting.txt and examined its status through the /proc filesystem.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-03/check'
  ~~~ WAX SEAL of the Guild: BBDB3293 ~~~
  (Paste this seal into your logbook under Milestone 2.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-03/check'
```
**What it means:**
This milestone showed how a zombie process is created when a child finishes but its parent has not yet called waitpid(). The ps command showed the zombie with a Z state, and /proc/<pid>/status confirmed its status and parent. My pantograph avoids creating zombies because it waits for and collects its children before continuing.
## Milestone 3
**What I did:**
I used pgrep, pstree, and the /proc files to investigate the loom-tender process. I found its parent process, checked its environment variables, and looked at the file it was writing to.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-03/check'
  ~~~ WAX SEAL of the Guild: CC62BF35 ~~~
  (Paste this seal into your logbook under Milestone 3.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-03/check'
```
**What it means:**
I found that loom-tender was not started by my shell and was still running after its original parent exited. I also found the variable PATRON=E.K. and saw that the process was continuously creating entries in a file. This suggests that someone intentionally left the process running in the background to continue its work.
> Fewer or more milestones this week? Copy a block above as needed.

## Reflection

1. **(Prompt 1 from the work order):** fork() copies a process; execvp() replaces the program inside one. Most languages you have used offer a single "run this command" call instead. In a paragraph: what does splitting the job into two steps let a shell do between them that a single call would not? (You built the seam yourself in Task 1 — everything your shell does with redirection and pipes happens in that gap.) zyBooks 2.3–2.4.

Splitting the process of creation into fork() and execvp() gives the shell a chance to set things up before running a new program. It can create pipes, redirect input and output, and make other changes before the new program starts.

2. **(Prompt 2 from the work order):** A zombie has finished but has not been collected; an orphan is still running but its parent is gone. You met one of each this week. In two or three sentences: which resources does each one hold, who is responsible for clearing each, and why is the zombie the one that can bring a machine down?

A zombie process has finished running but is still waiting for its parent to collect it with waitpid(). An orphan process is still running, but its parent is gone, so PID 1 takes care of it. Zombies can bring a machine down if too many of them fill up the process table while orphans keep running normally.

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
