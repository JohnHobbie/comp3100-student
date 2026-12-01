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
**Week:** 7
**Work Order No.:** 7

## Milestone 1
**What I did:**
I read the log and the release procedure manual. I recorded the four holds, calculated the time gap between them, and identified which box should be named in the release order.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-07/check'
  ~~~ WAX SEAL of the Guild: 8FB23102 ~~~
  (Paste this seal into your logbook under Milestone 1.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-07/check'
```
**What it means:**
The four boxes took their holds 14 seconds apart. The manual says to choose the box with the youngest claim, meaning the box that took its hold most recently. Based on the log, that box is Kiln Row because it held the lever for the shortest amount of time.
## Milestone 2
**What I did:**
I ran the ring-frame program under gdb and used backtraces to see what each signal box was waiting for. Then, I mapped the waiting relationships between the boxes to create a wait-for graph.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-07/check'
  ~~~ WAX SEAL of the Guild: 7ED21DDD ~~~
  (Paste this seal into your logbook under Milestone 2.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-07/check'
```
**What it means:**
Northgate held its own lever and waited for Waterside's lever.Waterside held its own lever and waited for Old Quarter's lever. Old Quarter held its own lever and waited for Kiln Row's lever. Kiln Row held its own lever and waited for Northgate's lever. This created a complete cycle where every box was waiting for another box in the ring. the ring could not break itself because no box could continue until another box released the lever it needed.
## Milestone 3
**What I did:**
I used gdb to find evidence for the deadlock conditions and then filed a release order for Kiln Row. After continuing the program, I watched the ring clear and all four boxes move.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-07/check'
  ~~~ WAX SEAL of the Guild: FDE452E7 ~~~
  (Paste this seal into your logbook under Milestone 3.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-07/check'
```
**What it means:**
The release broke the no resource preemption condition because Kiln Row gave up its lever. This allowed the other boxes to continue and cleared the deadlock. The manual chooses the youngest claim because it has the least work to lose.
> Fewer or more milestones this week? Copy a block above as needed.

## Reflection

1. **(Prompt 1 from the work order):**In a paragraph: why does a deadlock need all four conditions at once, and why is breaking any one of them enough? Then take two of the table's prevention rows and, for each, describe a program where that remedy would be the wrong one to reach for — because it is impossible there, or because of what it costs. Use the words mutual exclusion, hold and wait, resource preemption and circular wait correctly at least once each. zyBooks Ch 5.

A deadlock needs all four conditions at the same
    time: mutual exclusion, hold and wait, resource preemption, and circular wait. If any one of these conditions is removed, the deadlock can't happen. For example, if there isno circular wait, the chain can never form, and if there is no hold and wait, a thread can't hold one resource while waiting for another.
One way to prevent deadlock is to make every thread
    take locks in the same order. This breaks circular wait, but it may be difficult in a large program with amny different locks. Another way is to ask for all resources at once, which breaks hold and wait. This can waste resource, however, because a thread may hold resources it is not using yeet.

2. **(Prompt 2 from the work order):**The release worked because somebody outside the ring had the authority to tell one box to give way, and a manual that said which. Most real programs have nobody like that: when their threads deadlock they simply stop, and a person notices eventually. In two or three sentences: would you rather build a system that can recover from deadlock, or one that cannot get into it at all — and what does each choice cost you? (There is no answer key. I am asking what you would defend in a design review.)

I would rather prevent deadlocks than recover from them after they happen. Preventing them makes the system more reliable, while recovery means the system has to detect a problem and choose something to give up. the downside is that prevention can make a program more restrictive or harder to design.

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
