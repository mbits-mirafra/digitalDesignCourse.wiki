
# T flipflop to SR flipflop 

**Step 1: Write the truth table of the required flip-flop**

Here the required flip-flop is [SR flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#sr-set-reset-flip-flop)

![ST TRUTH drawio](https://user-images.githubusercontent.com/73732585/225282333-af9b5554-e74f-4699-8c84-02d38c7d9d8c.png)



**Step 2: Write the excitation table of the given flip-flop**

In this case the given [flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) is [T flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#t-flip-flop)

![EXC T drawio](https://user-images.githubusercontent.com/73732585/225277915-31041746-d297-4a1c-adf5-59e497238cea.png)


**Step 3: The conversion table, which is a combination of truth table and excitation table, to implement a [SR flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#sr-set-reset-flip-flop) from [T flip-flop](hhttps://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#t-flip-flop) is as follows**

![T SR COMB drawio](https://user-images.githubusercontent.com/73732585/225279479-deb7156b-e2ef-4065-ae44-646bebc09d6f.png)





**Step 4: Find the Boolean expressions for the inputs of the given flip-flop**

In this case the given [flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) is T.


Therefore, write the Boolean expression for T from the conversion table using K-Maps.

K-Map for T:

![image](https://user-images.githubusercontent.com/73732585/225286551-5b9c5deb-1546-48d4-b874-d7c28d6236fa.png)


Expression for T would be

![image](https://user-images.githubusercontent.com/73732585/225280670-af9ec5ad-75b6-47e4-a8c9-205807f01225.png)



**Step 5: Draw the circuit for implementing SR flip-flop from T flip-flop**

For this, connect the input of the [T flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#t-flip-flop) to the circuit of the Boolean expression for T.


Therefore, the circuit would be:


![image](https://user-images.githubusercontent.com/73732585/228818417-3bef038a-a226-4d5a-b694-eda105acc5d9.png)

