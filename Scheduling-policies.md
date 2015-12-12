0. Big picture:
  1. Creating new PIDs will always block the original **thread**
  2. Use fork() to create new **thread**
    1. Thus spawning new process <=> fork() then exec()/makeKThread()
  3. different from Linux because of course requirements.
1. exec() actually creates a new *Process*
  1. and it's the only function to create a new **user** process
2. fork() creates a new *Thread*
  0. **this is the only way to create a new task without blocking the original one**
  1. **Thus, this is very useful for instantiating multiple terminals**
3. makeKThread() creates a new Kernel "Process" (A new *process* with a single kernel thread). makeKThread accepts argument to customize everything about this "Kernel Process"
  1. Although "Kernel Process" does not have its own memmap, 
  2. Kernel Process's execChild process inherit its Terminal/GUI client handle.
  3. Thus we utilize makeKThread when creating new Terminals/GUIs

### About tasklets

Just use makeKThread() in the interrupt handler.

### About terminal read & blocking:

We disallow "blocking inside syscall": 

We have to split all code related to "blocking" into two pieces:

"before-blocking" + "after-blocking", executed in two different interrupt handlers.

 - we can pass important variables as C++ lambda capture

### About signals (draft):

1. terminal is owned by single thread, not a whole process
2. signal is sent between whole processes.
  1. For each process there is one thread only used to execute signal handlers.

<!---
3. Two ways to implement "keyboard blocking":
  1. Keep the current approach and disable signals
  2. Use signals to implement all "blocking". Never provide other approaches:
    0. BAD design: read() may fail due to other signals' interruption... 
    1. Define a SIG_BLKOVER signal.
      1. Currently we **do not care** about what the handler does.
      2. Its only function is to bring the task back into scheduler.
    2. Then drivers can implement blocking in many ways. Here is a SIMPLE way (NOT best way):
      1. Upon syscall request: block the user thread by removing it from scheduler queues. Then the scheduler will find another active task to switch to.
        1. Don't worry about context though, when the syscall happened, everything has been saved to PCB.
        2. Driver should store the syscall arguments (such as `buffer, nbytes`) in PCB or File Descriptor.
      2. Upon interrupt (completion of blocking): Read syscall arguments stored in File Descriptor or PCB, and Modify the user thread's PCB->getRegs() to complete the syscall. In the end, it sends a SYS_BLKOVER signal to that thread to wake it up.

-->