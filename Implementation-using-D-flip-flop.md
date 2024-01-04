### Step 1: Draw the state diagram

There are 3 states:

* 0-00

* 1-01

* 2-10

<img src="https://user-images.githubusercontent.com/107295276/225204479-2c598cc8-e9a5-4729-851d-09b2a31667e0.png">


### Step 2: Draw the State Table

<p> <img src="https://user-images.githubusercontent.com/103250421/228821187-8bef0146-e678-4deb-bfea-a04f180e65ed.PNG" width="50%" height="50%">




Since there r only 3 states the 4th state **11** is represented with -

### Step 3: Excitation Table for D flip flop

<p> <img src="https://user-images.githubusercontent.com/103250421/229105101-bfa924ac-4061-4a13-9ab4-810023d57032.PNG" width="25%" height="25%">









### Step 4: Excitation Table with Flip flop inputs

<p> <img src="https://user-images.githubusercontent.com/103250421/229102809-f4aa1c52-a9ec-4fce-baeb-e11694d03beb.PNG" width="80%" height="60%">

### Step 5: Considering the present state and the input, find the equations using Kmap

The Karnaugh maps for simplifying flip-flop inputs and the output are shown below

**K Map for D<sub>B</sub>**

![Kmap1](https://user-images.githubusercontent.com/103250421/229335988-a6c5ccb1-13af-418d-b100-f2e5db20f310.png)


![Db_EXP](https://user-images.githubusercontent.com/103250421/229336063-1b9c6f78-0480-4b20-aa12-2829df611dd3.png)

**K Map for D<sub>A</sub>**

![Kmap2](https://user-images.githubusercontent.com/103250421/229336128-a7a9d90d-3bdc-4cac-bab4-3dbb674d6ae4.png)


![Da_EXP](https://user-images.githubusercontent.com/103250421/229336174-84e3e204-2fa0-4741-be0a-746db59875a0.png)

**K Map for output Y**

![Kmap3](https://user-images.githubusercontent.com/103250421/229336197-6bec9a13-401d-4d22-a419-902395e8e892.png)


![Y_EXP](https://user-images.githubusercontent.com/103250421/229336205-1cd9077b-b439-402d-8055-a54735620db6.png)




### Step 6: Design the Circuit

![d_ff_mealy drawio](https://user-images.githubusercontent.com/103250421/229102887-a2441b93-fd25-4aea-a918-c1168e466cd5.png)