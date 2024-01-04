
# JK flipflop to D flipflop 

**Step 1: Write the truth table of the required flip-flop**

Here the required flip-flop is [D flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#d-flip-flop-data-flip-flop)

![D TRUTH TABLE drawio](https://user-images.githubusercontent.com/73732585/225269245-f38c40a1-1094-43cc-a6f5-0a27faeec03f.png)


**Step 2: Write the excitation table of the given flip-flop**

In this case the given [flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) is [JK flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#jk-flip-flop)

![JK EXCITATION drawio](https://user-images.githubusercontent.com/73732585/225204781-897e0174-6869-410b-ad32-33568fbe931a.png)

**Step 3: The conversion table, which is a combination of truth table and excitation table, to implement a [D flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#d-flip-flop-data-flip-flop) from [JK flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#jk-flip-flop) is as follows**

![COMB D AND JK drawio](https://user-images.githubusercontent.com/73732585/225359533-04e39446-6b13-4296-a28f-058ebde946c9.png)



**Step 4: Find the Boolean expressions for the inputs of the given flip-flop**
In this case the given [flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) is JK.


Therefore, write the Boolean expressions for J and K from the conversion table using K-Maps.

K-Map for J:

![image](https://user-images.githubusercontent.com/73732585/225270400-ddc59b28-b16d-4d6f-bb4d-4890d96bbb6f.png)

Expression for J would be

**J=D**


Now, K-Map for K:

![image](https://user-images.githubusercontent.com/73732585/225270637-40c7ea34-b06c-4663-b68f-0818f1e13316.png)


Therefore, the expression for K would be

**K=D'**



**Step 5: Draw the circuit for implementing SR flip-flop from JK flip-flop**
For this, connect the J input of the given [flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) (JK flip-flop) to D as obtained from the expression of J.

And connect the K input of the [JK flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#jk-flip-flop) to D', as obtained from the expression of K.

Therefore, the circuit would be:

![image](https://user-images.githubusercontent.com/73732585/228817485-ba60d122-2f5e-4478-a1b1-7e9549de6551.png)


