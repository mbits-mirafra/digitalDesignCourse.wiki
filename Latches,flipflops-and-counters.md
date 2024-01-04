## The characteristic equation of flipflops and latches
Assuming clk or enable = 1 for all the states.
### SR flipflop state diagram

![Copy of flipflop state diagram drawio](https://user-images.githubusercontent.com/109354926/227839004-19249041-42c9-49d9-ac60-6e09deddee0e.png)

### Truth table

![sr ff truthtable](https://user-images.githubusercontent.com/109354926/227852735-1509c401-7d09-4c76-9a8f-67f8855f4354.png)

As per the truth table of SR flipflop, there are 4 possible input combinations namely  00, 01, 10, 11, and Q may be either 0 or 1. 
When SR = 00 and Q =0, the next state will be Q = 0 only. 
Similarly, when SR = 00 and Q = 1, the next state will be Q = 1 and it goes on according to the truth table.   

### The characteristic equation of SR flipflop
### K map for Qn+1(next state)

![sr ff kmap](https://user-images.githubusercontent.com/109354926/227840251-688280a7-5627-498f-8724-d9c1034ce535.png)

For the group indicated by brown color Q varies so we do not consider it. And in SR, S is 1 and R is varying. Therefore the expression for this group is “S”.(since we have to consider the values which are not varying in the group).
Another group at the corner has varying S and constant values of Q and S. therefore the value is QR’.
Therefore the expression for Qn+1 can be given as 

**Qn+1 = S+QR’**

### JK flipflop state diagram

![jk ff state diagram](https://user-images.githubusercontent.com/109354926/227840435-8e73e6dc-3cd1-4711-a11c-c3d814378625.png)

### Truth table
![jk ff truthtable](https://user-images.githubusercontent.com/109354926/227852985-f502e668-87cb-4430-abec-f117423e6a2e.png)

Similar to SR there are four states in JK. if J and K both are and if Q is 0 then the next state will be 0 only. It implies that for the condition JK = 00, the state does not change. 
For JK = 01 and Q = 0, the next state will be 0 means the flipflop is in reset condition. 

### The characteristic equation of JK flipflop
### K map for Qn+1(next state)

![jk ff kmap](https://user-images.githubusercontent.com/109354926/227840538-c496af5b-e739-45ab-9727-cf1bea7fa674.png)

There are only 2 groups possible. In group 1(indicated by the brown color) K value is changing and the remaining are constants. So the expression for group 1 is JQ’.
In the second group(indicated by the blue color) J value is changing and the remaining is constants. Therefore the second group becomes K’Q
Combining both groups we get

**Qn+1 = JQ’ + K’Q**

### D flipflop state diagram

![d ff state diagram](https://user-images.githubusercontent.com/109354926/227841044-44eb8cea-bc7e-45eb-8461-e23023f01368.png)

### Truth table

![d ff truthtable](https://user-images.githubusercontent.com/109354926/227853111-692b6147-7da1-4639-a85e-744c4de11743.png)

In D flipflop there are only 2 states either 0 or 1. The output follows the input. 
### The characteristic equation of D flipflop
### K map for Qn+1(next state)

![d ff kmap](https://user-images.githubusercontent.com/109354926/227841172-fe405ed3-e64a-4572-80eb-e0993fa31481.png)

**Qn+1 = D**

### T flipflop state diagram

![t ff state diagram](https://user-images.githubusercontent.com/109354926/227841367-1ff60681-2663-441d-bde0-b7166777e102.png)

### Truth table

![t ff truth table](https://user-images.githubusercontent.com/109354926/227853172-81126bda-71b3-4518-aced-05b914c651fe.png)


In T flipflop, if the input is 0 output does not change and if the input is 1, the output toggles i.e, if the present state is 0 next state will be 1, and vice versa.
### The characteristic equation of T flipflop

![t ff kmap](https://user-images.githubusercontent.com/109354926/227841427-8cab1cbd-ae71-480e-8a09-23f18864ff65.png)

**Qn+1 = T’Q + TQ’** 
Since the above expression is similar to exor it can be rewritten as,

**Qn+1 = T ⊕ Q**

Note: The characteristic equation of flipflops and latches are similar.






