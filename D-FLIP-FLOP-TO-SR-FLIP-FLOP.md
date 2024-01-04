**Step 1: Write the truth table of the required flip-flop**

Here the required flip-flop is [SR flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#sr-set-reset-flip-flop)


![ST TRUTH drawio](https://user-images.githubusercontent.com/73732585/225291920-724631e8-9b74-42df-b2c9-61c4690232b5.png)


**Step 2: Write the excitation table of the given flip-flop**

In this case the given [flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop)
is [D flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#d-flip-flop-data-flip-flop)

![EXCIATIOND drawio](https://user-images.githubusercontent.com/73732585/225360927-6ce9919c-2d2b-408a-be1a-693e2e3bd880.png)



**Step 3: The conversion table, which is a combination of truth table and excitation table**
 
To implement a [SR flip-flop](https://en.wikipedia.org/wiki/Flip-flop_(electronics)) from [D flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#d-flip-flop-data-flip-flop) is as follows

![D TO SR drawio](https://user-images.githubusercontent.com/73732585/225326166-c93a03de-4f5f-4d9b-841d-078ea05c25e5.png)


**Step 4: Find the Boolean expressions for the inputs of the given flip-flop**

In this case, the given [flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) is D.

Therefore, write the Boolean expressions for D from the conversion table using K-Map.

K-Map for D:

![image](https://user-images.githubusercontent.com/73732585/225326799-54994c90-f621-4b8a-9d77-0cc1474c3d20.png)

Expression for D would be

![EXPRESSION D TO SR drawio](https://user-images.githubusercontent.com/73732585/225328656-38afa69d-d6ae-4335-b887-196fdbce7272.png)




**Step 5: Draw the circuit for implementing SR flip-flop from D flip-flop**

For this, connect the D input of the [D flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#d-flip-flop-data-flip-flop) to the circuit of the Boolean expression for D.


Therefore, the circuit would be:

![image](https://user-images.githubusercontent.com/73732585/228817777-04c065f9-80d9-4123-bf14-eecbe3ba810b.png)