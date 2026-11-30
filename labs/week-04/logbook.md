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

**Name:**
**Week:**
**Work Order No.:**

## Milestone 1
**What I did:**
I started two loom jobs with a nice value of 19 and monitored their performance. I used top to observe their CPU usage, state, and courtesy level while they were running.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-04/check'
  ~~~ WAX SEAL of the Guild: E9891F11 ~~~
  (Paste this seal into your logbook under Milestone 1.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-04/check'
```
**What it means:**
The looms showed their work rate in lines per second. Even with a nice value of 19, they still ran at full speed because nothing else was competing for CPU time. Nice values only matter when jobs have to share the CPU.
## Milestone 2
**What I did:**
I ran the drill and watched the loom rates drop. I found the burner processes, traced them back to amendment-314.sh, checked the crontab entry, removed it, and used renice to increase the burners' courtesy.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-04/check'
  ~~~ WAX SEAL of the Guild: D3EB0E13 ~~~
  (Paste this seal into your logbook under Milestone 2.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-04/check'
```
**What it means:**
The loom rates dropped because the burner processes were using most of the CPU. I followed the problem from a process ID to the script that started it and then to the daily scheduled job. Increasing the burners' courtesy helped the looms recover without stopping the processes.
## Milestone 3
**What I did:**
I tested a real-time process with chrt and compared it to a process controlled by a CPU quota. I observed how each one affected CPU usage.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-04/check'
  ~~~ WAX SEAL of the Guild: E0EF418A ~~~
  (Paste this seal into your logbook under Milestone 3.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-04/check'
```
**What it means:**
The FF scheduling class has higher priority than normal processes. A CPU quota limits how much CPU time a process can use. If I were protecting a public demonstration, I would use a CPU quota because it prevents a process from using too much CPU time.
> Fewer or more milestones this week? Copy a block above as needed.

## Reflection

1. **(Prompt 1 from the work order):**You now hold three levers: courtesy (nice/renice), the real-time class (SCHED_FIFO), and the governor (CPUQuota). The Guild wants the 3 o'clock Demonstration protected from any future queue-jumper. In a paragraph: which lever do you pull, on which jobs, and what does each alternative cost or risk? (There is more than one defensible answer; costs are the point.) zyBooks 3.1–3.3.

I would use a CPU quota to protect the Demonstration because it puts a hard limit on how much CPU time a process can use. Increasing coutsey helps, but another process could still take too much CPU time. Using the real-time class would give a process the highest priority, but it could cause other jobs to wait too long. A CPU quota seems like the safest option because it limits resource usage without taking over the system.

2. **(Prompt 2 from the work order):**During the drill your courtesy-19 loom fell to a handful of lines per second — on a floor with many engines it may even have reported a flat 0, its share having rounded below a single card — and the moment the burners matched its courtesy it climbed two orders of magnitude. In two or three sentences: what was the scheduler still promising the loom at the bottom of the queue (a reported zero is not the same as never being run), and when is courtesy 19 the right setting for a job you love?

Even when the loom reported very low numbers, the scheduler was still giving it some CPU time. A reported zero only meant its share was so small that it rounded down, not that it stopped running completely. Courtesy 19 is the right setting for a background job that is not urgent and should let other work go first.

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
