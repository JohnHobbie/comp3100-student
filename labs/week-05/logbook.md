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
**Week:** 5
**Work Order No.:** 5

## Milestone 1
**What I did:**
I compiled and ran twin-looms several times. I recorded the number of entries woven by each loom and compared those values to the shared ledger total.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-05/check'
  ~~~ WAX SEAL of the Guild: AB2DDCB5 ~~~
  (Paste this seal into your logbook under Milestone 1.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-05/check'
```
**What it means:**
Each run printed the number of entries woven by the north and south loom and the shared ledger total. The loom numbers are trustworthy becasue they only update their own counter. The shared totalis written by both looms at the same time. The two shared ledger totals were different, which shoes that the result changes from run to run when shared data is not protected.
## Milestone 2
**What I did:**
I added a mutex to protect the shared total variable and rebuilt the program. Then I ran the program several times to ver ify that the ledger total was correct every time.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-05/check'
  ~~~ WAX SEAL of the Guild: 8D7A745E ~~~
  (Paste this seal into your logbook under Milestone 2.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-05/check'
```
**What it means:**
The entries were being lost because both threads were updating the shared total variable at the same time. The mutex makes one thread wait while the other updates the ledger, preventing lost updates. I left l->woven++ outside the lock because each loom has its counter and no other thread can change it. The guarded version is slower because the threads must take turns using the shared ladger, but the results are now correct every run.
## Milestone 3
**What I did:**
I compared the Engine's Table IX with the fair copy and then checked both against the original working papers. I used diff to find the differences and added the figures from the working papers myself.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-05/check'
  ~~~ WAX SEAL of the Guild: 70DAB71D ~~~
  (Paste this seal into your logbook under Milestone 3.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-05/check'
```
**What it means:**
The measured rows agreed, but the computed rows did not. The Engine's values were larger than the fair copy's values by 0.001 for computed loss and 0.02 for district balance. I added the numbers before rounding so that my calculation matched the original working papers and did not introduce extra rounding errors.
> Fewer or more milestones this week? Copy a block above as needed.

## Reflection

1. **(Prompt 1 from the work order):**
2. **(Prompt 2 from the work order):**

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
