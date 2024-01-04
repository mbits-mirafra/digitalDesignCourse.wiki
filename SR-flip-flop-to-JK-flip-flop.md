**Step 1: Write the truth table of the required flip-flop**

Here the required flip-flop is [JK flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#jk-flip-flop)


![JK TRUTH drawio](https://user-images.githubusercontent.com/73732585/225329357-a417a992-bf58-441b-b65e-7ba6dd8ac224.png)



**Step 2: Write the excitation table of the given flip-flop**

In this case the given [flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop)
is [SR flip-flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Latches,flipflops-and-counters#d-flip-flop-data-flip-flop)

![EXCI SR drawio](https://user-images.githubusercontent.com/73732585/225339045-2a12f5ba-3883-421d-b158-f34782453e54.png)


**Step 3: The conversion table, which is a combination of the truth table and excitation table**
 
To implement a JK flip-flop from SR flip-flop is as follows

![SR TO JK drawio](https://user-images.githubusercontent.com/73732585/225339685-b5cb1739-257e-44a2-adb8-737e13ac41ce.png)


**Step 4: Find the Boolean expressions for the inputs of the given flip-flop**

In this case, the given flip-flop is SR.

Therefore, write the Boolean expressions for S AND R from the conversion table using K-Map.

K-Map for S:

![image](https://user-images.githubusercontent.com/73732585/225339928-e827973f-7b64-4ddc-b3eb-daaac0219069.png)


Expression for S would be

![EXPRESSION FOR S (JK) drawio](https://user-images.githubusercontent.com/73732585/225340794-e696f3b0-f4fc-4a4d-a1aa-8f7b9e8b1fb8.png)

K-Map for R:

![image](https://user-images.githubusercontent.com/73732585/225340106-c66f5a8b-8e8f-4272-9b26-3fbd74cbb582.png)

Expression for R would be

![R=KQn drawio](https://user-images.githubusercontent.com/73732585/225568332-1a3b78a3-8ea6-4cea-8fe5-1eebf5c51bc6.png)


**Step 5: Draw the circuit for implementing JK flip-flop from SR flip-flop**

![sr to jkconversion drawio](https://user-images.githubusercontent.com/73732585/228814945-b04800d9-a800-46b9-971d-7a0dabb1815f.png)
