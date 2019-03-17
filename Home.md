Welcome to the Linux PI programmers wiki!  
## Purpose
The purpose of this organisation is to implement the PI AQM in the Linux Kernel. With PIE already implemented, implementing PI would involve removing the parts of PIE that are not involved in PI.  

## Progress
### Week 1
1. Found the original [PI AQM paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=916670)
2. Read through the paper to understand how it is different from PIE. Immediate observations - different `T_Update` (sampling frequency), alpha and beta are set differently - possibly dependant on the sampling frequency. Different drop probability equation. Wiki doc [here](https://github.com/linux-pi-programmers/linux/wiki/Differences-between-PI-and-PIE)
3. Read through PIE fully, to understand its components and which components we would be chopping off.

### Week 2
1. Started reading through the PIE [source code](https://github.com/torvalds/linux/blob/63bdf4284c38a48af21745ceb148a087b190cd21/net/sched/sch_pie.c) in Linux. We finished one pass of the code until line 450 and have accumulated a bunch of doubts. We have documented our findings [here](https://github.com/linux-pi-programmers/linux/wiki/PIE-Implementation-in-Linux-Kernel)
2. Created an organisation. Forked the kernel and pushed existing wiki articles here.
3. Began Implementation. 

## Development
This is just a summary of the changes we've made till now. For more details, look at commit history.
 - Created a copy of `sch_pie.c`
 - Renamed all `pie` functions to `pi`.
 - Removed `burst_time` related statements. 
 - Added `tc_pi_xstats`
 
## Members
 - [Adwaith G. Gautam](https://github.com/adwait1-G)
 - [Gurupungav Narayanan](https://github.com/gurupunskill)
 - [Suraj Singh](https://github.com/suraj44)

## Mentors
 - [Mohit P. Tahiliani](https://github.com/mohittahiliani)