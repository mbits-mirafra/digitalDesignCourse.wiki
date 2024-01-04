# What is Moore model?
Moore model is a type of finite state machine used in digital logic design and computer science. It is named after its inventor, Edward F. Moore.

In a Moore machine, the output of the machine is determined solely by its current state. The next state of the machine is determined by the combination of the current state and the input applied to the machine.

![WhatsApp Image 2023-03-08 at 3 07 49 PM](https://user-images.githubusercontent.com/103250421/223677443-5a25933b-39a1-4ced-929e-7d77669e7063.jpeg)


**Q**= Present state of the circuit

**Q**<sup>+</sup>=Next state of the circuit

**X**=Present input

**Y**=Outputs

**The next state is a Boolean function of the present inputs and the present state**

Q<sup>+</sup>=f<sub>1</sub>(X,Q)

**The outputs are also the functions of present inputs and present state**

Y=f<sub>2</sub>(Q)

### **Here is an example for understanding the working of Moore model.**

Design a synchronous circuit using positive edge JK flip flop with minimal combinational gating to generate the following sequence
0-1-2-0 if input X=0 and 0-2-1-0 if input X=1. Provide an output which goes to high whenever the circuit is in non-zero states irrespective of the sequence. Is this a Moore machine?

  **Step 1**:Draw the state diagram

<img src="https://user-images.githubusercontent.com/107295276/225290569-c0e3d7b0-3b52-434b-98ff-525a75b8c491.png">

  **Step 2**: Write the State table 

  
<p> <img src="https://user-images.githubusercontent.com/103250421/229048851-a959705a-69f6-48af-95a0-587b90583c99.PNG" width="600" height="400">




**Step 3:** Excitation table of JK Flip-Flop.



<p> <img src="https://user-images.githubusercontent.com/126802143/228891382-176eec1d-c156-49d8-8071-db10ae26c497.png" width="450" height="250">




**Step 4**:Building truth table using state diagram.

<p> <img src="https://user-images.githubusercontent.com/103250421/228875462-5f7f41ed-1653-4374-be7e-a15805865352.jpeg" width="600" height="400">


**Step 5**: Forming equations using K-maps.

**The Karnaugh maps for simplifying flip-flop inputs and the output are shown below**

**Kmap for JB:**

<img src="https://user-images.githubusercontent.com/103250421/223640328-6c4f81d2-34e6-4e35-8ef6-0feb79600495.gif" width="800" height="400">

J<sub>B</sub>=X<sup>|</sup>Q<sub>A</sub>+XQ<sup>|</sup><sub>A</sub>  

 J<sub>B</sub>=X^Q<sub>A</sub>

**Kmap for KB:**

<img src="https://user-images.githubusercontent.com/103250421/223640866-ea8eea46-bc4a-4ed8-ae22-3d9805863657.gif" width="800" height="400">

 K<sub>B</sub>=1

**Kmap for JA:**

<img src="https://user-images.githubusercontent.com/103250421/223641023-c6a53e72-0e0c-4bc3-ac8d-91f29ed84883.gif" width="800" height="400">

J<sub>A</sub>=X<sup>'</sup>Q<sub>B</sub><sup>'</sup> + XQ<sub>B</sub>

 J<sub>A</sub>=(X^Q<sub>B</sub>)<sup>'</sup>


**Kmap for KA:**


<img src="https://user-images.githubusercontent.com/103250421/223641264-c582676c-056d-40d9-a5f1-7acf76b12969.gif" width="800" height="400">


 K<sub>A</sub>=1

**Kmap for Y:**


<img src="https://user-images.githubusercontent.com/103250421/223683510-306821d3-7d18-468f-acbe-d603c513e823.gif" width="800" height="400">


Y=Q<sub>B</sub>+Q<sub>A</sub>  

**Step 6**:Circuit diagram using k-map equations.


![WhatsApp Image 2023-03-08 at 3 48 01 PM](https://user-images.githubusercontent.com/103250421/223686658-db77eb17-2897-4166-9541-db7471e82cdf.jpeg)


**Therefore the synchronous circuit is Moore machine**

**In Moore Model state reduction is not possible because the output is not directly dependent on the input given.**

[Moore over-lapping Model](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/Moore-over-lapping-Method)










