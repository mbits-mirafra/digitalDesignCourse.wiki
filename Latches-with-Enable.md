The enable signal can be synchronous and Asynchronous as well.
A synchronous signal is periodic in nature, its duty cycle need not always be 50%,  but typical Digital ICs nowadays try to maintain the Duty cycle as close as possible to 50 %. The main reason for this practice is the existing Half-cycle paths. If you have Rise to Fall edge or fall to rise edge paths, the duty cycle needs to be close to 50 percent. As lesser the duty cycle, lesser that time is available for that data to flow from one register to other.

An asynchronous signal is not periodic in nature. It doesn't have any pattern. 

Example: Keyboard

|**Sr.no**| **topics**                             | 
|:--------|:-----------------------------------------------|
1|[Latch with Asynchronous enable](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches-with-Asynchronous-Enable)| 
2|[Latch with Synchronous enable](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches-with-Synchronous-Enable) | 
