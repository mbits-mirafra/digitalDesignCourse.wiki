## Why called universal?
Because any basic gates can be implemented using these logic gates.

## Why universal gates are preferred in logic design?
When compared with basic gates these gates operate faster because of lesser resistance hence lesser delay.

NAND and NOR gates are called universal gates because they can be combined to produce any of the other gates like OR, AND, and NOT gates.

### Implementation of NOT gate
**1. using NAND gates**

<img src="https://user-images.githubusercontent.com/102989131/224923443-93c727fb-2df8-4d58-95c1-b1fcfae6814e.png" width="600" height="200"> 


**2. using NOR gates**

<img src="https://user-images.githubusercontent.com/102989131/224923979-fc3b1eac-1de1-4ac7-8620-35dacf942266.png" width="600" height="200"> 



### Implementation of AND gate
**1. using NAND gates**

<img src="https://user-images.githubusercontent.com/102989131/224922376-f0ac7bf9-3cab-4859-871d-5b515b2977ee.png" width="600" height="200"> 


**2. using NOR gates** 

<img src="https://user-images.githubusercontent.com/102989131/224922520-11b32f89-e9df-4560-84ec-140cc721c3b2.png" width="600" height="200"> 


### Implementation of OR gate
**1. using NAND gates**

<img src="https://user-images.githubusercontent.com/102989131/224922904-859037ea-b5cc-4eb3-a44b-2e1173c78dc2.png" width="600" height="200"> 


**2. using NOR gates**

<img src="https://user-images.githubusercontent.com/102989131/224923170-521faa1c-0e8e-4949-8e61-61ffad0ed014.png" width="600" height="200"> 

### Implementation of XOR gate

To implement XOR first take double complement and solve using De-Morgans theorem
       
       To represent using NAND gates, write in SOP form
       Y=((A'B+AB')')'
       Y=((A'B)'.(AB')')'
 
<img src="https://user-images.githubusercontent.com/102989131/228607631-92d6e043-f528-44b6-a7a5-20800417b68d.png" width="600" height="200"> 


       To represent using NOR gates, write in POS form
       Y=((A'B+AB')')'
       Y=((A'B)'.(AB')')'
       Y=((A+B').(A'+B))'
       
 
<img src="https://user-images.githubusercontent.com/102989131/228609353-d4245a69-2720-4895-adee-889fd079d9ef.png" width="600" height="200"> 

The above two representations of XOR gates can be optimized using boolean algebra as shown in below logic circuit.

**1. using NAND gates**

<img src="https://user-images.githubusercontent.com/102989131/225206303-e20e9eb8-c6d8-4926-b38e-34e2d7f93b57.png" width="600" height="200"> 



**2. using NOR gates** 

<img src="https://user-images.githubusercontent.com/102989131/225206430-4a7186a5-6be0-49fe-ae5e-4b6063116b9e.png" width="600" height="200">

### Implementation of XNOR gate

Similarly take double complement of the XNOR equation and apply De-Morgan's theorem.(Refer above example of XOR gates)
       
       To represent using NAND gates, write in SOP form
       To represent using NOR gates, write in POS form

After implementing using the above mentioned method we get a circuit, which can be further optimized as shown below.

**1. using NAND gates**

<img src="https://user-images.githubusercontent.com/102989131/225206679-5c26a74c-fca7-4352-82a7-9026f84bc0fc.png" width="600" height="200">



**2. using NOR gates** 

<img src="https://user-images.githubusercontent.com/102989131/225206752-49026c8c-417c-4fa4-a14b-9d43c476b98a.png" width="600" height="200">


### Implementation of NOR using NAND gate
<img src="https://user-images.githubusercontent.com/102989131/225261195-30538c8b-8d25-4341-8add-cb7abf5c0812.png" width="600" height="200">

### Implementation of NAND using NOR gate
<img src="https://user-images.githubusercontent.com/102989131/225261915-628780b8-39b1-4ae9-b942-639c2006cfa9.png" width="600" height="200">







