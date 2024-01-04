**Step 1: Write the truth table of the required flip-flop**

Here the required flip-flop is [SR flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#sr-set-reset-flip-flop)

![ST TRUTH drawio](https://user-images.githubusercontent.com/73732585/224949530-dd8a9075-19f2-4cd3-8a2d-2a550a5ad46e.png)


**Step 2: Write the excitation table of the given flip-flop**

In this case the given [flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) is [JK flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#jk-flip-flop)

![JK EXCITATION drawio](https://user-images.githubusercontent.com/73732585/225204781-897e0174-6869-410b-ad32-33568fbe931a.png)

**Step 3: The conversion table, which is a combination of truth table and excitation table, to implement a [SR flip-flop](https://en.wikipedia.org/wiki/Flip-flop_(electronics)) from [JK flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#jk-flip-flop) is as follows**

![CONVERSIONTABLE drawio](https://user-images.githubusercontent.com/73732585/225205846-e7230d35-c462-4d6e-83e3-a233649ff187.png)

**Step 4: Find the Boolean expressions for the inputs of the given flip-flop**
In this case the given [flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) is JK.


Therefore, write the Boolean expressions for J and K from the conversion table using K-Maps.

K-Map for J:

![image](https://user-images.githubusercontent.com/73732585/225206102-6a7ccddb-5c94-45dc-874b-3a1fa6f6a4a0.png)

Expression for J would be

**J=S**


Now, K-Map for K:

![image](https://user-images.githubusercontent.com/73732585/225206159-b5cd4b2b-9811-40e8-b0fc-7effbabf8228.png)


Therefore, the expression for K would be

**K=R**



**Step 5: Draw the circuit for implementing SR flip-flop from JK flip-flop**
For this, connect the J input of the given [flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) (JK flip-flop) to S as obtained from the expression of J.

And connect the K input of the [JK flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#jk-flip-flop) to R, as obtained from the expression of K.

Therefore, the circuit would be:

![image](https://user-images.githubusercontent.com/73732585/228817361-9e59c0e7-9571-4092-8883-e017ec55554d.png)



