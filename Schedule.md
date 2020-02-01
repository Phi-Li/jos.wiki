| Week | Monday | Tuesday | Wednesday | Thursday | Friday |
| --- | --- | --- | --- | --- | --- |
|  1 | Feb 13 |  | __LEC 1__: [Operating systems][l-overview.md] ([html][l-overview]) (handouts: [xv6 source][xv6-rev9.pdf], [xv6 book][book-rev9.pdf])<br>__Preparation__: [Unix intro][unix-intro]<br>__Homework 1__: [HW: Boot xv6][xv6-boot]<br>__Homework 2__: [HW: shell][xv6-shell]<br>__Lab__: [Lab 1: C, Assembly, Tools, and Bootstrapping][lab1] |  | Feb 17 |
|  2 | Feb 20<br>__LEC 2__: [PC hardware and x86 programming slides][l-x86.pdf], [notes][l-x86]<br>__Preparation__: [Read Bootstrap/PC hardware appendices and the related xv6 source files][book-rev9.pdf] |  | __LEC 3__: C and [gdb][gdb_slides.pdf] ([pointers example][pointers.c])<br>__Preparation__: Read 2.9 (Bitwise operators), 5.1 (Pointers and Addresses) through 5.5(Character Pointers and Functions) and 6.4 (pointers to structures) in K&R<br>__Homework 1 due__<br>__Lab__: [Lab 2: Memory management][lab2] |  | Feb 24 |
|  3 | Feb 27<br>__LEC 4__: [Shell & OS organization][l-shell.md]<br>__Preparation__: [Read chapter 0 of the xv6 book.][book-rev9.pdf]<br>__Homework 2 due__ |  | Mar 1<br>__LEC 5__: [Isolation mechanisms][l-internal.md]<br>__Preparation__: Read ["Chapter 1: The first process" and the related xv6 source files][book-rev9.pdf]<br>__Homework 3__: [HW: system calls][xv6-syscall] |  | Mar 3 |
|  4 | Mar  6<br>__LEC 6__: [Virtual memory][l-vm.md] (handouts: [page table translation and registers][x86_translation_and_registers.pdf])<br>__Preparation__: Read ["Chapter 2: Page Tables"][book-rev9.pdf]<br>__Homework 3 due__<br>__Homework 4__: [HW lazy page allocation][xv6-zero-fill] |  | __LEC 7__: [Using virtual memory][l-usevm.md] (handout: [JOS virtual memory layout)][l-josmem]<br>__Homework 4 due__<br>__Homework 5__: [HW xv6 CPU alarm][xv6-alarm]<br>__Assignment__: [Lab 3: User-Level Environments][lab3] |  | Mar 10 |
|  5 | Mar 13<br>__LEC 8__: [System calls, interrupts, exceptions][l-interrupt.md] (handouts: [IDT][x86_idt.pdf])<br>__Preparation__: Read ["Traps, interrupts, and drivers" and the related xv6 source files][book-rev9.pdf]<br>__Homework 5 due__ |  | __Homework 6__: [HW multithreaded programming][lock] |  | Mar 17 |
|  6 | Mar 20 |  | __LEC 9__: [Multiprocessors and locking][l-lockv2.txt]<br>__Preparation__: Read ["Locking"][book-rev9.pdf] with `spinlock.c` and skim `mp.c`<br>__Homework 6 due__<br>__Homework 7__: [HW xv6 locks][xv6-lock]<br>__Lab__: [Lab 4: Preemptive Multitasking][lab4] |  | Mar 24 |
|  7 | Mar 27<br>__LEC 10__: [Processes and switching][l-threadsv1.md]<br>__Preparation__: Read ["Scheduling"][book-rev9.pdf] up to "Sleep and wakeup" with `proc.c`, `swtch.S`, and `sys_fork` (in `sysproc.c`)<br>__Homework 7 due__<br>__Homework 8__: [HW uthreads][xv6-uthread] |  | __LEC 11__: [sleep&wakeup][l-coordinationv1.md]<br>__Preparation__: Read remainder of ["Scheduling"][book-rev9.pdf]; read remainder of `proc.c` and `sys_wait`, `sys_exit`, `sys_kill`<br>__Homework 8 due__<br>__Homework 9__: [HW barrier][barrier] |  | Mar 31 |
|  8 | Apr  3 (清明)<br>__LEC 12__: [File systems][l-fs.txt]<br>__Preparation__: Read `bio.c`, `fs.c`, `sysfile.c`, `file.c` and "File system" except for the logging sections<br>__Homework 9 due__<br>__Homework 10__: [HW big files][xv6-big-files] | Apr 4 (清明) | __LEC 13__: [Crash recovery][l-crash.md]<br>__Preparation__: Read `log.c` and the logging sections of "File system"<br>__Homework 10 due__<br>__Homework 11__: [HW crash][xv6-new-log]<br>__Lab__: [Lab 6: Networking][lab6]<br>__Lab__: [Lab 7: Final project][lab7] |  | Apr 7 |
|  9 | Apr 10 |  | __Lab__: Lab 5: [File system, spawn, and sh][lab5] |  | Apr 14 |
| 10 | Apr 17<br>__LEC 14__: [File system performance and fast crash recovery][l-journal.md]<br>__Homework 11 due__<br>__Preparation__: Read [Journaling the Linux ext2fs Filesystem (1998)][journal-ext2fs] |  | __LEC 15__: [OS Organization][l-organization.md]<br>__Preparation__: Read [Exokernel (1995)][engler95exokernel.pdf]<br>__Homework 12 due__: [HW exokernel question][exok] |  | Apr 21 |
| 11 | Apr 24<br>__LEC 16__: [Language/OS co-design][l-singularity.md]<br>__Preparation__: Read [Singularity (2007)][hunt07singularity.pdf]<br>__Homework 13 due__: [Singularity question][singularity] |  |  |  | Apr 28 |
| 12 | May  1<br> |  |  |  | May 5<br>数理方程考试 |
| 13 | May  8 | 操作系统结课 |  |  | May 12<br>计算方法考试 |
| 14 | May 15<br>__LEC 17__: [Scalable locks][l-scalable-lock.md] ([code][scalable-lock-code.c])<br>__Preparation__: Read [Non-scalable locks paper (2012)][linux-lock.pdf]<br>__Homework 14 due__: [ticket lock question][ticketlock] |  |  |  | May 15 |
| 15 | May 22<br>__LEC 18__: [Scaling OSes][l-os-scaling.md]<br>__Preparation__: Read [RadixVM (2013)][radixvm.pdf]<br>__Homework 15 due__: [refcache question][radixvm] |  | __LEC 19__: [Virtual Machines][l-vmm.md]<br>__Preparation__: Read [Dune: Safe User-level Access to Privileged CPU Features (2012)][belay-dune.pdf]<br>__Homework 16 due__: [Dune question][dune] |  | May 26 |
| 16 | May 29 (端午)<br>__LEC 20__: [High-performance networking][l-net.md]<br>__Preparation__: Read [IX: A Protected Dataplane Operating System for High Throughput and Low Latency (2014)][osdi14-paper-belay.pdf]<br>__Homework 17 due__: [IX question][ix] | May 30 (端午) |  |  | Jun  2 |
| 17 | Jun  5 | 数字逻辑考试 |  |  | Jun  9 |
| 18 | Jun 12 |  |  | 操作系统考试 | Jun 16 |
| 19 | Jun 19<br>__LEC 21__: [Certified systems][l-fscq.md] ([nodup.v][nodup.v], [slides][fscq-slides.pdf])<br>__Preparation__: Read [Using Crash Hoare Logic for Certifying the FSCQ File System (2015)][fscq-slides.pdf]<br>__Homework 18 due__: [FSCQ question][fscq] |  | LAST DAY OF CLASSES<br>__LEC 22__: demos in class<br>Project sign-offs |  | Jun 23 |

[l-overview.md]: https://pdos.csail.mit.edu/6.828/2016/lec/l-overview.md
[l-overview]: https://pdos.csail.mit.edu/6.828/2016/lec/l-overview.html
[xv6-rev9.pdf]: https://pdos.csail.mit.edu/6.828/2016/xv6/xv6-rev9.pdf
[book-rev9.pdf]: https://pdos.csail.mit.edu/6.828/2016/xv6/book-rev9.pdf
[unix-intro]: https://www.youtube.com/watch?v=tc4ROCJYbm0
[l-x86.pdf]: https://pdos.csail.mit.edu/6.828/2016/lec/l-x86.pdf
[l-x86]: https://pdos.csail.mit.edu/6.828/2016/lec/l-x86.html
[gdb_slides.pdf]: https://pdos.csail.mit.edu/6.828/2016/lec/gdb_slides.pdf
[pointers.c]: https://pdos.csail.mit.edu/6.828/2016/lec/pointers.c
[l-shell.md]: https://pdos.csail.mit.edu/6.828/2016/lec/l-shell.md
[l-internal.md]: https://pdos.csail.mit.edu/6.828/2016/lec/l-internal.md
[l-vm.md]: https://pdos.csail.mit.edu/6.828/2016/lec/l-vm.md
[x86_translation_and_registers.pdf]: https://pdos.csail.mit.edu/6.828/2016/lec/x86_translation_and_registers.pdf
[l-usevm.md]: https://pdos.csail.mit.edu/6.828/2016/lec/l-usevm.md
[l-josmem]: https://pdos.csail.mit.edu/6.828/2016/lec/l-josmem.html
[l-interrupt.md]: https://pdos.csail.mit.edu/6.828/2016/lec/l-interrupt.md
[x86_idt.pdf]: https://pdos.csail.mit.edu/6.828/2016/lec/x86_idt.pdf
[l-lockv2.txt]: https://pdos.csail.mit.edu/6.828/2016/lec/l-lockv2.txt
[l-threadsv1.md]: https://pdos.csail.mit.edu/6.828/2016/lec/l-threadsv1.md
[l-coordinationv1.md]: https://pdos.csail.mit.edu/6.828/2016/lec/l-coordinationv1.md
[l-fs.txt]: https://pdos.csail.mit.edu/6.828/2016/lec/l-fs.txt
[l-crash.md]: https://pdos.csail.mit.edu/6.828/2016/lec/l-crash.md
[l-journal.md]: https://pdos.csail.mit.edu/6.828/2016/lec/l-journal.md
[l-organization.md]: https://pdos.csail.mit.edu/6.828/2016/lec/l-organization.md
[l-singularity.md]: https://pdos.csail.mit.edu/6.828/2016/lec/l-singularity.md
[l-scalable-lock.md]: https://pdos.csail.mit.edu/6.828/2016/lec/l-scalable-lock.md
[scalable-lock-code.c]: https://pdos.csail.mit.edu/6.828/2016/lec/scalable-lock-code.c
[l-os-scaling.md]: https://pdos.csail.mit.edu/6.828/2016/lec/l-os-scaling.md
[l-vmm.md]: https://pdos.csail.mit.edu/6.828/2016/lec/l-vmm.md
[l-net.md]: https://pdos.csail.mit.edu/6.828/2016/lec/l-net.md
[l-fscq.md]: https://pdos.csail.mit.edu/6.828/2016/lec/l-fscq.md
[nodup.v]: https://pdos.csail.mit.edu/6.828/2016/lec/nodup.v
[fscq-slides.pdf]: https://pdos.csail.mit.edu/6.828/2016/lec/fscq-slides.pdf

[xv6-boot]: https://pdos.csail.mit.edu/6.828/2016/homework/xv6-boot.html
[xv6-shell]: https://pdos.csail.mit.edu/6.828/2016/homework/xv6-shell.html
[lab1]: https://pdos.csail.mit.edu/6.828/2016/labs/lab1/
[lab2]: https://pdos.csail.mit.edu/6.828/2016/labs/lab2/
[xv6-syscall]: https://pdos.csail.mit.edu/6.828/2016/homework/xv6-syscall.html
[xv6-zero-fill]: https://pdos.csail.mit.edu/6.828/2016/homework/xv6-zero-fill.html
[xv6-alarm]: https://pdos.csail.mit.edu/6.828/2016/homework/xv6-alarm.html
[lab3]: https://pdos.csail.mit.edu/6.828/2016/labs/lab3/
[lock]: https://pdos.csail.mit.edu/6.828/2016/homework/lock.html
[xv6-lock]: https://pdos.csail.mit.edu/6.828/2016/homework/xv6-lock.html
[lab4]: https://pdos.csail.mit.edu/6.828/2016/labs/lab4/
[xv6-uthread]: https://pdos.csail.mit.edu/6.828/2016/homework/xv6-uthread.html
[barrier]: https://pdos.csail.mit.edu/6.828/2016/homework/barrier.html
[xv6-big-files]: https://pdos.csail.mit.edu/6.828/2016/homework/xv6-big-files.html
[xv6-new-log]: https://pdos.csail.mit.edu/6.828/2016/homework/xv6-new-log.html
[lab6]: https://pdos.csail.mit.edu/6.828/2016/labs/lab6/
[lab7]: https://pdos.csail.mit.edu/6.828/2016/labs/lab7/
[lab5]: https://pdos.csail.mit.edu/6.828/2016/labs/lab5/
[journal-ext2fs]: https://pdos.csail.mit.edu/6.828/2016/homework/journal-ext2fs.html
[engler95exokernel.pdf]: https://pdos.csail.mit.edu/6.828/2016/readings/engler95exokernel.pdf
[exok]: https://pdos.csail.mit.edu/6.828/2016/homework/exok.html
[hunt07singularity.pdf]: https://pdos.csail.mit.edu/6.828/2016/readings/hunt07singularity.pdf
[singularity]: https://pdos.csail.mit.edu/6.828/2016/homework/singularity.html
[linux-lock.pdf]: https://pdos.csail.mit.edu/6.828/2016/readings/linux-lock.pdf
[ticketlock]: https://pdos.csail.mit.edu/6.828/2016/homework/ticketlock.html
[radixvm.pdf]: https://pdos.csail.mit.edu/6.828/2016/readings/radixvm.pdf
[radixvm]: https://pdos.csail.mit.edu/6.828/2016/homework/radixvm.html
[belay-dune.pdf]: https://pdos.csail.mit.edu/6.828/2016/readings/belay-dune.pdf
[dune]: https://pdos.csail.mit.edu/6.828/2016/homework/dune.html
[osdi14-paper-belay.pdf]: https://pdos.csail.mit.edu/6.828/2016/readings/osdi14-paper-belay.pdf
[ix]: https://pdos.csail.mit.edu/6.828/2016/homework/ix.html
[fscq-sosp15.pdf]: https://pdos.csail.mit.edu/6.828/2016/readings/fscq-sosp15.pdf
[fscq]: https://pdos.csail.mit.edu/6.828/2016/homework/fscq.html
