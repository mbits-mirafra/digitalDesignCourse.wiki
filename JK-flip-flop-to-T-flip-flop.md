
# JK flipflop to T flipflop 

**Step 1: Write the truth table of the required flip-flop**

Here the required flip-flop is [T flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#t-flip-flop)

![T TRUTH TABLE drawio](https://user-images.githubusercontent.com/73732585/225273828-54a04f02-beee-4f76-942a-7af1b65a57e7.png)



**Step 2: Write the excitation table of the given flip-flop**

In this case the given [flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) is [JK flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#jk-flip-flop)

![JK EXCITATION drawio](https://user-images.githubusercontent.com/73732585/225204781-897e0174-6869-410b-ad32-33568fbe931a.png)

**Step 3: The conversion table, which is a combination of truth table and excitation table, to implement a [T flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#t-flip-flop) from [JK flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#jk-flip-flop) is as follows**

![T COMB JKTRUTH TABLE drawio](https://user-images.githubusercontent.com/73732585/225275749-e8967597-a396-49f4-a87e-05604b5ecb80.png)




**Step 4: Find the Boolean expressions for the inputs of the given flip-flop**
In this case the given [flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) is JK.


Therefore, write the Boolean expressions for J and K from the conversion table using K-Maps.

K-Map for J:

![image](https://user-images.githubusercontent.com/73732585/225274929-c5ff71d8-544f-49fb-bd16-5ca2738ca499.png)

Expression for J would be

**J=T**


Now, K-Map for K:

![image](https://user-images.githubusercontent.com/73732585/225275013-93197070-bbd2-4319-8bd3-d44857de1981.png)

Therefore, the expression for K would be

**K=T**



**Step 5: Draw the circuit for implementing SR flip-flop from JK flip-flop**
For this, connect both the inputs of the given flip-flop (JK flip-flop) to T as obtained from the expression of J and K.


Therefore, the circuit would be:

![image](https://user-images.githubusercontent.com/73732585/228817593-70ecde4d-4cfe-43e5-bea0-82883ab0635f.png)
