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
**Week:** 9
**Work Order No.:** 9

## Milestone 1
**What I did:**
I ran store-plan twice and compared the memory addresses it printed. Then I matched each item to its memory region and arranged the regions from the lowest address to the highest.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-09/check'
  ~~~ WAX SEAL of the Guild: 8F513B1B ~~~
  (Paste this seal into your logbook under Milestone 1.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-09/check'
```
**What it means:**
Even though the addresses changed between runs, the memory layout stayed in the same order. The order was test, data, bss, heap, and stack. the heap and stack are not listed by size because they are created and grow while the program is running.
## Milestone 2
**What I did:**
I ran the clerk under Valgrind and recorded the memory errors it reported. I fixed a buffer overflow, a use-after-free error, and a memory leak. After each fix, I reran the audit until Valgrind reported no errors.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-09/check'
  ~~~ WAX SEAL of the Guild: 1A6E8F38 ~~~
  (Paste this seal into your logbook under Milestone 2.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-09/check'

Three Faults
Plain Text
1. Invalid write of size 1 -- store-clerk.c:38
 
2. Invalid read of size 4 -- store-clerk.c:67
 
3. definitely lost -- store-clerk.c:27
Echo Report
Plain Text
Invalid read of size 1 inside printf was an echo caused by the buffer overflow.
When the invalid write was fixed, the printf error disappeared without changing printf itself.
Fixes
Plain Text
Fix 1: Changed malloc(strlen(name)) to malloc(strlen(name) + 1) so there was room for the null terminator.
 
Fix 2: Printed struck->blocks before calling strike(struck), preventing a read from freed memory.
 
Fix 3: Added a loop before return 0 to free every remaining ledger entry.
Clean Audit (last lines)

==...== HEAP SUMMARY:
==...== in use at exit: 0 bytes in 0 blocks
==...== total heap usage: 9 allocs, 9 frees, ... bytes allocated
 
==...== All heap blocks were freed -- no leaks are possible
 
==...== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```
**What it means:**
The clerk appeared to work correctly, but Valgrind showed that it was using memory incorrectly. After fixing the three faults, the program produced the same output while correctly managing all allocated memory.
## Milestone 3
**What I did:**
I ran store-siphon and then checked it with Valgrind, recorded the two leak recrds, added their totals together, and compared them with the leak summary. I also examined the source code to find the cap, malloc lines, and verify that there were no free calls.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-09/check'
  ~~~ WAX SEAL of the Guild: 95E9B758 ~~~
  (Paste this seal into your logbook under Milestone 3.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-09/check'
```
**What it means:**
The program allocated memory but never released it. Valgrind reported 196,825 bytes lost in 52 blocks, which matched the totals from the two leak records. The source code confirmed thatmemory was allowcated in draw_block and fair_copy, but free calls were nowhere in the file. the cap was set to 48, and the program stopped when that limit was reached.
## Milestone 4

**What I did:**
I used Valgrind and gdb together to inspect leaked memory blocks. I ran a leak check, listed the leaked blocks, and used x/s to read the text stored inside each block.
**Output or seal:**
```
make: Entering directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-09/check'
  ~~~ WAX SEAL of the Guild: E3B07045 ~~~
  (Paste this seal into your logbook under Milestone 4.)
make: Leaving directory '/mnt/c/Users/johnh/OneDrive/Documents/GitHub/comp3100-student/labs/week-09/check'

Comments:

/* store-siphon -- draws from the Store and keeps what it draws. -- E.K. */
 
/* Never more than this. The Engine shall not want for a block on my account. -- E.K. */
 
/* The draft is kept in cipher on paper; the Store keeps the fair copy. -- E.K. */
 
/* A fair copy is never written over. A new block for every hand. -- E.K. */

Signature: E.K.

Store Output:

store-siphon: 52 blocks drawn from the Store; none returned.
store-siphon: the cap is reached. Resting.

Leaked Blocks:

Block 1:
"To the Board of the Enginehouse, and to its guests at the Exhibition --"
 
Block 2:
"...they called our work superseded..."
 
Block 3:
"...they called our work obsolete..."
 
Block 4:
"A tool is obsolete. We were never the tool; we were the check upon it."

Command Sequence:

valgrind --leak-check=full --vgdb-error=0 ./store-siphon
gdb -q -x store.gdb ./store-siphon
target remote | vgdb
break siphon_rests
continue
monitor leak_check full definiteleak
monitor block_list 1
x/s 0x4AA4C40
x/s 0x4AA4CD0
x/s 0x4AA4D40
x/s 0x4AA4DB0
```
**What it means:**
The leaked memory contained four messages that were not shoen during the program's normal execution. The messages mentioned the work being "suspended" and "obsolete" and matched comments in the source code signed by E.K. This suggests the leaked memory was intentionally preserving information that could later be discovered. 
> Fewer or more milestones this week? Copy a block above as needed.

## Reflection

1. **(Prompt 1 from the work order):**In a paragraph: the routine leaks every block it draws, and the Engine is none the worse. Explain why a leak in a program that runs for a second and exits costs almost nothing, why a leak in a program that runs for months can bring a machine down, and what the cap changes. Use the words heap, leak, definitely lost and indirectly lost correctly at least once each. zyBooks Ch 6.

The routine had a memory leak due to creating heap blocks and never freeing them. If the program runs for only a second and exits, the operating system gets the memory back, so the leak causes little harm. If the program runs for months, however, the leaked memory keeps buildings up and can eventually use all avaiable memory. In Valgrind, memory with no pointer left to it is definitely lost, while memory that can only be reached though those lost blocks is indirectly lost. The cap helps by limiting how much leaked memory can build up.

2. **(Prompt 2 from the work order):**The clerk printed the right ledger every time you ran it, and was wrong three ways. In two or three sentences: is a program that always prints the right answer a correct program? What would you want to see before you said so? (There is no answer key. I am asking what you would defend in a code review.)

No, a program that always prints the right answer in the tests I ran is not automatically a correct program. When reviewing code, I would want to see evidence that the program handles edge cases, manages resources correctly, and behaves according to its specification under a variety of inputs, not just that it produces the expected output in a few runs. 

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
