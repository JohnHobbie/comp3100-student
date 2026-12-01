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
**Week:** 6
**Work Order No.:** 6

## Milestone 1
**What I did:**
I ran the interlocking program and saw that multiple trains ould get onto the single line at the same time. I then added a mutex and a condition variable, rebuilt the program, and ran it again to verify the fix.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-06/check'
  ~~~ WAX SEAL of the Guild: 883642FC ~~~
  (Paste this seal into your logbook under Milestone 1.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-06/check'
```
**What it means:**
In the broken version, trains could get onto the line at the same time and the day-book could be overwritten. In the fized version, both problems went away because the mutex protected the shared data. The condition variable let the gatemen sleep instead of constantly checking the lever. On my bench, idle looks dropped from 6865439 to 15750 because the threads no longer had to keep checking if the line was free.
## Milestone 2
**What I did:**
I added two semaphores and a mutex to the sorting floor program. Then I rebuilt the program and ran it several times to make sure all cards were processed correctly.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-06/check'
  ~~~ WAX SEAL of the Guild: 2DA46117 ~~~
  (Paste this seal into your logbook under Milestone 2.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-06/check'
```
**What it means:**
The room semaphore counts empty spaces, and cards_waiting counts cards in the chute. The mutex protects the shared counters and chute positions, while the semaphores make threads wait when the chute is full or empty. The bell wakes the sorters when no more cards are coming. After the fix, every card came out and the chute never exceeded its limit.
## Milestone 3
**What I did:**
I added a reader/writer lock to the ledger hall and used it to protect the page while it was being read and written. Then I rebuilt the program and checked that every page balanced correctly.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-06/check'
  ~~~ WAX SEAL of the Guild: 85DAAF22 ~~~
  (Paste this seal into your logbook under Milestone 3.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-06/check'
```
**What it means:**
A torn read happens when a reader sees part of an old page and part of a new page at the same time. A mutex would have fixed the problem, bit it would only allow one reader at a time. A reader/writer lock lets multiple readers read together while still blocking writers when needed. Starvation happens when a thread waits so long for a lock that it never gets a chance to run.
## Milestone 4
**What I did:**
I ran the philosophers program, identified the circular waiting pattern, and then changed the fork-picking order so that philosophers always take the lower-numbered fork first.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-06/check'
  ~~~ WAX SEAL of the Guild: F4BE746C ~~~
  (Paste this seal into your logbook under Milestone 4.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-06/check'
```
**What it means:**
The stalled version had each philosopher holding one fork and waiting for the fork they want that is held by another philosopher, creating a circular chain. After changing the rule so that everyone took the lower-numbered fork first, the circular wait could not form and every philospher was able to eat all three meals.
## Milestone 5
**What I did:**
I examined the interlocking files, checked the lock information, and looked up UID 1849 in the system's accounting records.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-06/check'
  ~~~ WAX SEAL of the Guild: 2A5CA4EF ~~~
  (Paste this seal into your logbook under Milestone 5.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-06/check'
```
**What it means:**
I found that lever 07 was still locked. The lock belonged to UID 1849, but nothing was running anymore. Using getent passwd 1849, I found that the account was described as "Computing Room corps, pending archive transfer." The account's login shell was /usr/sbin/nologin, which suggests it was not intended for normal user logins.
> Fewer or more milestones this week? Copy a block above as needed.

## Reflection

1. **(Prompt 1 from the work order):**ou used four different tools this week: a mutex, a condition variable, two semaphores, and a reader/writer lock. In a paragraph each for any three of them, say what the tool does that the others cannot, and name a situation where reaching for the wrong one would produce a program that is correct but useless. Use the words critical section, bounded buffer and starvation correctly at least once each. zyBooks Ch 4.2–4.5.

    A mutex protects a critical section so only one
thread can use shared data at a time. We used it to protect shared variables. Using a more complex tool when a mutex is enough would make the program correct but harder to manage.
    A semaphore keeps count of things. In the
sortng floor, it helped create a bounded buffer by keeping reack pf empty spaces and waiting cards. Without it, threads would waste time checking if space was available.
    A reader/writer lock lets many readers access
data at the same time but only one writer. It worked well in the ledger hall because several readers could read together. If raders were always allowed to go first, the writer could suffer starvation and never get a turn.

2. **(Prompt 2 from the work order):**The long table stalls because every philosopher follows the same reasonable rule at the same time. Nobody is greedy and nobody is wrong. In two or three sentences: what does that tell you about testing? Specifically — your fixed table ran fifteen meals in under a second, three times out of three. What would you need to see before you were willing to tell the Guild that a piece of concurrent machinery is safe, given that "I ran it and it worked" is the same sentence a student says about a program that stalls once a fortnight? (There is no answer key. I am asking what standard you hold yourself to.)

The philosphers showed that a program can seem fime but still have problems. Running a concurrent program a few times is not enough to prove it is safe. I would want to test it many times and understand why the design works before saying it is reliable.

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
