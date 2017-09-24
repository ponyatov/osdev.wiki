This page [http://wiki.osdev.org/FORTH was kicked out] from [http://wiki.osdev.org], so I will place it here

= FORTH as system core =

=== What is F ===

F is old programming language was designed by Charles Moore in 70th for automation purposes (radiotelescope control).

It is designed as most simple '''lowlevel''' language, so have no large usage thus its crypty syntax and has lot of assembly-like bitbang with stack and memory.

=== Why F ===

So here we will use F as first intro to interpreter (and compiler) design thanks to its '''terrible simplicity'''. In fact F has no lot of things must be implemented in programing language implementation so we focus on whole feel of interpreter.

=== Don't stuck with F ===
'''DISCLAIMER:'''

'''F simplicity is catch for newbie'''. You feel that understand system whole, and in every point. You can rewrite it from scratch in few days. When I was at school I did 64K F in assembly language in two weeks having no knowledge about 8086 architecture from start.

But F was first written in machine code, and not goes to be far away. Writing they say high-level code, you must take in mind you current stack state, operand order and do continuous dup/swap. You don’t see operand in code, and even variable usage require direct coding.

If you do some error in code, you totally crash you system because you write something randomly in memory, or lost some operand in stack.

So use F only for demo purposes, or if you need some command interface must be ultra compact.

And don’t ever think about writing some less or more complex application in it. In result you will end up with something cryptic and not supportable.

'''Don't stuck with F. You was warned'''

=== FVM: Virtual Forth Machine ===
