### Progress:

### Week 1
1. Found the original [PI AQM paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=916670)
2. Read through the paper to understand how it is different from PIE. Immediate observations - different ```T_Update``` (sampling frequency), alpha and beta are set differently - possibly dependant on the sampling frequency. Different drop probability equation.
3. Read through PIE fully, to understand its components and which components we would be chopping off.

### Week 2
1. Started reading through the PIE [source code](https://github.com/torvalds/linux/blob/63bdf4284c38a48af21745ceb148a087b190cd21/net/sched/sch_pie.c) in Linux. We finished one pass of the code till line 450 and have accumulated a bunch of doubts