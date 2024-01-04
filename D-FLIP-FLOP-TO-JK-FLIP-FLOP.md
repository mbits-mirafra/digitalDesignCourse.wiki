**Step 1: Write the truth table of the required flip-flop**

Here the required flip-flop is [JK flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#jk-flip-flop)


![JK TRUTH drawio](https://user-images.githubusercontent.com/73732585/225329357-a417a992-bf58-441b-b65e-7ba6dd8ac224.png)



**Step 2: Write the excitation table of the given flip-flop**

In this case the given [flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop)
is [D flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#d-flip-flop-data-flip-flop)

![EXCIATIOND drawio](https://user-images.githubusercontent.com/73732585/225361349-4a8c839b-893a-4397-a0a5-83509fea87ae.png)

**Step 3: The conversion table, which is a combination of the truth table and excitation table**
 
To implement a JK flip-flop from D flip-flop is as follows

![D TO JK drawio](https://user-images.githubusercontent.com/73732585/225331065-b788d766-98eb-469a-bf8a-14cde7f1891e.png)


**Step 4: Find the Boolean expressions for the inputs of the given flip-flop**

In this case, the given flip-flop is D.

Therefore, write the Boolean expressions for D from the conversion table using K-Map.

K-Map for D:

![image](https://user-images.githubusercontent.com/73732585/225331383-aa225178-b4c7-4515-8a07-80ce1f66b24d.png)

Expression for D would be

![EXPRESSION D TO JK drawio](https://user-images.githubusercontent.com/73732585/225332132-856a4299-c735-4788-a807-f275d07e7e9e.png)

**Step 5: Draw the circuit for implementing JK flip-flop from D flip-flop**

For this, connect the D input of the [D flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#d-flip-flop-data-flip-flop) to the circuit of the Boolean expression for D.


Therefore, the circuit would be:

![image](https://user-images.githubusercontent.com/73732585/228817945-96620817-d5cb-41fc-93d7-868ea81df7cd.png)