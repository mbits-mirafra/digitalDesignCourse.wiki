# What is overlapping method?


Overlapping method in Moore model is used for detecting the sequence for the given input. When there are multiple pattern overlap with each other then it will be very challenging for detecting the sequence hence we go with overlapping method.

# Why overlapping method is used in FSM?


The overlapping method in finite state machines (FSM) is used to recognize multiple patterns in an input , even when those patterns overlap with each other. This method is used when we want to identify all the occurrences of multiple patterns in a given input.






**Example 1:**

Let us consider an example of a sequence detector where the given sequence is 1001, and x be the inputs.

Sequence=1001.

**Step 1: Draw the State Diagram**

In the state diagram the (/)in the circle represents the bifurcation of present state and its output.

![dio drawio](https://user-images.githubusercontent.com/108125369/229689793-a24bbc39-2c7a-4997-81ba-9e695cbb750f.png)

**Step 2: State Assignment**
                  
                  a=00
      
                  b=01
        
                  c=10

                  d=11

**Step 3: Write the State Table**

<img src="https://user-images.githubusercontent.com/103250421/229690284-508a7003-a864-4b4b-8455-8d34677d2bd0.PNG" width="50%" height="50%">

**Step 4: Excitation Table for D flip flop**

<p> <img src="https://user-images.githubusercontent.com/103250421/229105101-bfa924ac-4061-4a13-9ab4-810023d57032.PNG" width="25%" height="25%">


**Step 5: Excitation Table with Flip flop inputs**

<img src="https://user-images.githubusercontent.com/103250421/229693387-66a2de56-9f18-49bd-b80a-ab407a67257a.PNG" width="50%" height="50%">





**Step 6: Considering the present state and the input, find the equations using Kmap**

The Karnaugh maps for simplifying flip-flop inputs and the output are shown below

**Kmap for DB**

![KMAP_OVERLAP drawio_UPDATED](https://user-images.githubusercontent.com/103250421/229745090-2e98579a-e7cf-45df-8552-206cde3f49ec.png)

![1DB](https://user-images.githubusercontent.com/103250421/229752775-0733553b-7b93-4986-abad-61b7c6e04a81.png)





**kmap for DA**

![KMAP_OVERLAP1 drawio_updated](https://user-images.githubusercontent.com/103250421/229745189-9cd38fc2-e35c-4623-99d8-057bec96097e.png)
![1DA](https://user-images.githubusercontent.com/103250421/229752832-6c25d10c-6c07-47e8-ae43-fbe715fc9b57.png)



**Kmap for Y**

![KMAP3Updated](https://user-images.githubusercontent.com/103250421/229489494-58d65e05-0149-480c-941f-a164d09ac6ec.png)

![Y_EXPRESSION](https://user-images.githubusercontent.com/103250421/229489310-03fb065e-d426-4e18-b990-5fafac2adeb6.png)



**Example 2:**

Design a digital system that reads in a sequence of binary numbers using a Mealy machine that detects if the input sequence contains two 
consecutive 1's.Implement using D flip flop.

**Solution:**

State 0: Initial state

Input 0: Stay in state 0, output 0

Input 1: Transition to state 1, output 0

State 1: Detected first 1 in the input sequence

Input 0: Transition to state 0, output 0

Input 1: Transition to state 2, output 0

State 2: Detected two consecutive 1's in the input sequence

Input 0: Transition to state 0, output 0

Input 1: Transition to state 3, output 0

State 3: Detected more than two consecutive 1's in the input sequence

Input 0: Transition to state 0, output 0

Input 1: Stay in state 3, output 1

**Step 1:** Draw state diagram

![State_diagram_mealy_overlapping](https://user-images.githubusercontent.com/103250421/229488046-a0d6ce98-5406-45be-aecf-37bb7f4eb29f.png)





**Step 2:** Draw state Table

<img src="https://user-images.githubusercontent.com/103250421/229488181-497c410f-db17-4975-ab63-8f2675d54082.PNG" width="30%" height="30%">



**Step 3:** Excitation Table of D flip flop

<p> <img src="https://user-images.githubusercontent.com/103250421/229105101-bfa924ac-4061-4a13-9ab4-810023d57032.PNG" width="25%" height="25%">


**Step 4:** Excitation Table with Flip flop inputs

<img src="https://user-images.githubusercontent.com/103250421/229488622-cad1c4d2-a5d5-4498-a3f9-ffa7c72dfa75.PNG" width="50%" height="50%">


**Step 5:** Considering the present state and the input, find the equations using Kmap

![KMAP1Updated](https://user-images.githubusercontent.com/103250421/229488926-26bd9c77-0b7d-48a3-8fa9-120f512c39bf.png)
![DB_EXPRESSION](https://user-images.githubusercontent.com/103250421/229489006-6dadec78-4738-4e42-8bbe-3c42ea338bb3.png)


![KMAP2Updated](https://user-images.githubusercontent.com/103250421/229489232-b2fa857a-01b8-4dec-a5e4-5f6beb59f188.png)
![DA_EXPRESSION](https://user-images.githubusercontent.com/103250421/229489263-321dc802-743a-423c-95bc-55d80748f7a1.png)


![KMAP3Updated](https://user-images.githubusercontent.com/103250421/229489494-58d65e05-0149-480c-941f-a164d09ac6ec.png)

![Y_EXPRESSION](https://user-images.githubusercontent.com/103250421/229489310-03fb065e-d426-4e18-b990-5fafac2adeb6.png)


**Step 6:** Design the Circuit

![updated_mealy](https://user-images.githubusercontent.com/103250421/229547503-4c29f146-1847-4197-9b42-e1aa351f0dfe.png)
