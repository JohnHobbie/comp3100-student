# Case Notes

*Honourable Guild of Enginewrights — Ex Vapore, Ordo*

Copy this into your repo root as `case-notes.md` (or wherever your
work order says) and keep it running all semester. Add one row every
week for anything odd you notice while you work — even if you're not
sure it matters yet. Small, plain notes are more useful later than
you'd expect.

The skill this builds is noticing; explaining comes later, sometimes
weeks later. A half-formed note beats a tidy one you meant to write
and never did.

## The ledger

| Week | What I found | Where/how | What I think it means |
|---|---|---|---|
| 1 | An Exhibition countdown notice, a Civic Pensions Board notice with a handwritten note, and an unstamped punch-card fragment with 12 rows. | I used cat ~/enginehouse/inbox/noticeboard.txt, cat ~/enginehouse/inbox/punch-card-fragment.txt, and wc -l ~/enginehouse/inbox/punch-card-fragment.txt. | The handwritten note and the missing registration stamp seem unusual and may become important later. The punch-card fragment appears incomplete and may contain information that has not yet been explained. |
| 2 | Hidden file: ~/.ledger-annex. Example entry: "12 June — 6 hrs computed by hand, uncompensated. — your diligent servant" | strace -e trace=openat,write ~/enginehouse/bin/card-reader revealed the hidden file path, and cat ~/.ledger-annex showed its contents. | The card-reader was secretly writing information to a hidden file while claiming everything was in order. This demonstrates why system-call traces are more trustworthy than a program's printed output because they show what the program actually asked the kernel to do. |
| 3 | A running process called loom-tender with PATRON=E.K. and a spool file headed "TABLE OF PRODUCTS -- computed by hand, entered fair, in ink". | I used pgrep, pstree, /proc/$tender/status, /proc/$tender/environ, and head ~/enginehouse/spool/loom-tender/tables.out. | The loom-tender process is still running even though the program that started it is gone. Someone appears to have set it up to keep working in the background. |
| 4 | The slowdown was caused by amendment-314.sh, which started many burner processes and was scheduled to run every day at 15:14 | I used top, ps, cat~/enginehouse/machinery/amendment-314.sh, and crontab -1 | The daily slowdown was not caused by worn-out hardware. It was caused by a scheduled job that used most of the CPU and starved other processes. |
| 5 | The Engine's Table IX and the fair copy did not match on the computed rows. The Engine's values were slightly higher than the fair copy's. | I used diff to compare the documents and checked the numbers against the working papers. | The differences appear to come from how the figures were calculated or recorded. The disagreement follows a pattern, so it does not look like a random mistake. |
| 6 | Level 07 was still locked even though the account that took it was no longer active. The lock belonged to UID 1849. | I used ls -ln, stat, cat, and getent passwd 1849 | I think the lock was left behind by some process that ended without releasing it.The account was described as "Computing Room corps, pending archive transfer" and was not meant for normal logins. |
| 7 | the Ring Line was deadlocked. Northgate, Waterside, Old Quarter, and Kiln row were all waiting on each other in a circle | I used gdb, info threads, and thread apply all bt to examine the running program and build a wait-for graph | I think the Ring Line stopped because each box was holding one lever whle waiting for another. The deadlock would not clear on its own and required a release order to break the cycle |
| 9 | The two lines store-siphon printed about itself. Every line x/s read from the leaked blocks, in order. Every comment in the source, and the mark they are signed with. | Used gdb to inspect the leaked memory blocks with x/s and read the source comments. | I think the leaked blocks contain a hidden message that was left in memory on purpose. The cap prevents the program from leaking memory forever, which helps keep memory usage under control even though the leak still exists. Next, I would want to find out where the pointers to those blocks are stored, and I would use gdb commands like bt or info locals to look for them. |

Add more rows as the weeks go on. Keep entries short — a sentence or
two per column is plenty, and a note that turns out to be nothing
costs you nothing.

- **What I found** — the plain fact. Just what you saw.
- **Where/how** — the file, command, or tool that showed it to you.
- **What I think it means** — your own read on it. Guesses are fine;
  label them as guesses if you're unsure, and "no idea yet" is a
  perfectly legitimate entry.

## Current suspicions

*Free-write space. What's your running theory? What doesn't add up
yet? Revise this section any week — nobody's grading you on being
right early, only on citing your own notes later.*

(write here)
Week 1: I suspect the punch-card fragment will become important later because it was found in the inbox and did not have a registration stamp. The handwritten note on the pensions notice also seems significant, so I believe there may be a connection between the two items.

Week 2: I suspect the card-reader is secretly recording unpaid work. The hidden ledger and repeated entries about uncompensated hours suggest there is something important happening behind the scenes that the program does not openly report.

Week 3: I found a process called loom-tender with the patron name E.K.. THe process was still running even though its original parent was gone, and it was creating multiplication tables continuously. I think someone intentionally started it and left it running in the background, but I am not sure yet who E.K. is or why the process was left running.

Week 4: I found that Amdendment 314 was scheduled to run every day at 15:14 and createe many burner processes that consumed CPU time. The slowdown followed a predictable schedule and disappeared when the processes stopped. I suspect the problem was created intentially by the amendment rather than being a hardware issue.

Week 5: The measured values matched in both documents, but the computed values did not. When I checked the working papers, the fair copy matched the figures I calculated from the original numbers. My current suspicion is that the differences in the Engine's table were introduced during the computation process rather than from the measurments themselves.

Week 6: The earlier weeks pointed to problems with the Engine and its calculations, and this week I found a stale lock linked to UID 1849. The account was described as "Computing Room corps, pending archive transfer" and had no normal login shell. I suspect the lock was left behind by something that stopped running before it could clean up properly, but I don't know why it happened yet.

Week 7: The Ring Line failure was caused by a deadlock between the four signal boxes. the release order fixed the problem by making one of the boxes give up their lever, but I don't know why it was allowed to enter deadlock in the first place.

Week 9: Like a few times, I think this memory leak was left there on purpose because of the hidden message its leaked blocks contained. The cap makes me think that the programmer wanted the leak to stay small enough that it would not cause major problems while still being visible during investigation.
---

*Tip: if two weeks' findings seem to point the same direction, say so
in a note — connecting your own dots across weeks is exactly the
skill this ledger is for.*