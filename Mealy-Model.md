# What is a Mealy model?
The Mealy model is a type of finite state machine used in digital electronics and computer science. It is named after its creator, George H. Mealy.

In the Mealy model, the outputs of the machine are a function of both its current state and its inputs. This means that the machine can have different outputs for the same input, depending on its current state.

![MEALY drawio](https://user-images.githubusercontent.com/103250421/223628018-44b4e122-50f4-429b-9d6b-c9177051feeb.png)

**Q**= Present state of the circuit

**Q**<sup>+</sup>=Next state of the circuit

**X**=Present input

**Y**=Outputs

**The next state is a Boolean function of the present inputs and the present state**

Q<sup>+</sup>=f<sub>1</sub>(X,Q)

**The outputs are also the functions of present inputs and present state**

Y=f<sub>2</sub>(X,Q)

### **Here is an example for understanding the working of Mealy model.**

Design a synchronous circuit using positive edge JK flip flop with minimal combinational gating to generate the following sequence
0-1-2-0 if input X=0 and 0-2-1-0 if input X=1. Provide an output which goes to high to indicate the non zero states in the 0-1-2-0 sequence. Is this a Mealy machine?


### Step 1: Draw the state diagram

There are 3 states:

* 0-00

* 1-01

* 2-10

<img src="https://user-images.githubusercontent.com/107295276/225204479-2c598cc8-e9a5-4729-851d-09b2a31667e0.png">


### Step 2: Draw the State Table

<img src="https://user-images.githubusercontent.com/103250421/228821187-8bef0146-e678-4deb-bfea-a04f180e65ed.PNG" width="40%" height="40%">




Since there r only 3 states the 4th state **11** is represented with -


### Step 3:Write the excitation table of JK flip flop

![Screenshot (537)](https://user-images.githubusercontent.com/126802143/228890377-7b4316a3-e956-4202-aa0d-9e12b56f6c9a.png)


**Excitation Table with Flip flop inputs**





### Step 4: Considering the present state and the input, find the equations using Kmap

<img src="https://user-images.githubusercontent.com/103250421/229550273-b1520aff-df17-4485-bda2-ffccbd4d49b5.PNG" width="800" height="400">


**The Karnaugh maps for simplifying flip-flop inputs and the output are shown below**

* ### Kmap for JB

<img src="https://user-images.githubusercontent.com/103250421/223640328-6c4f81d2-34e6-4e35-8ef6-0feb79600495.gif" width="800" height="400">

**J<sub>B</sub>=X<sup>|</sup>Q<sub>A</sub>+XQ<sup>|</sup><sub>A</sub>**  

 **J<sub>B</sub>=X^Q<sub>A</sub>**

* ### Kmap for KB

<img src="https://user-images.githubusercontent.com/103250421/223640866-ea8eea46-bc4a-4ed8-ae22-3d9805863657.gif" width="800" height="400">


 **K<sub>B</sub>=1**


* ### Kmap for JA

<img src="https://user-images.githubusercontent.com/103250421/223641023-c6a53e72-0e0c-4bc3-ac8d-91f29ed84883.gif" width="800" height="400">

**J<sub>A</sub>=X<sup>'</sup>Q<sub>B</sub><sup>'</sup> + XQ<sub>B</sub>**

**J<sub>A</sub>=(X^Q<sub>B</sub>)<sup>'</sup>**


* ### Kmap for KA

<img src="https://user-images.githubusercontent.com/103250421/223641264-c582676c-056d-40d9-a5f1-7acf76b12969.gif" width="800" height="400">


 K<sub>A</sub>=1


* ### Kmap for Y

<img src="https://user-images.githubusercontent.com/103250421/223641404-aa83728b-9d50-4405-8252-52604911209c.gif" width="800" height="400">

**Y=X<sup>|</sup>Q<sub>B</sub>+X<sup>|</sup>Q<sub>A</sub>**  



**Step 5: Design the Circuit**

![MEALY1 drawio](https://user-images.githubusercontent.com/103250421/223631815-567c0660-402c-4cca-8d1a-ece08d158fe5.png)

Here,

Q={A,B}   ,  Q<sup>+</sup>={A<sup>+</sup>,B<sup>+</sup>}

Q<sup>+</sup>=f<sub>1</sub>(X,Q) = f<sub>1</sub>(X,A,B)

Y=f<sub>2</sub>(X,Q)=f<sub>2</sub>(X,A,B) = X<sup>|</sup>(A+B)

Observe that both the next state and the output are Boolean functions of the input and the present state.

**Therefore the given synchronous circuit is a Mealy machine.**

[Implementation using D flip flop](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Implementation-using-D-flip-flop)


[State Reduction](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/State-Reduction)

[Overlapping Model](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Overlapping-Model)
