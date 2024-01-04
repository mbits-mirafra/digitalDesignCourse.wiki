## Types of Latches
* SR Latch
* D Latch
* JK Latch
* T Latch

## SR (Set-Reset) Latch 

![Screenshot 2023-03-13 103046](https://user-images.githubusercontent.com/92175857/224614874-fd063ab8-2599-4c47-a616-39a4e88b580d.png)


The SR latch is a sequential circuit which performs function of hold, set and reset. It depends on the S-states and R-inputs. 

The SR latch design by connecting two [NOR gates](https://www.javatpoint.com/nor-gate-in-digital-electronics) with a cross loop connection. 

The SR latch can also be designed using the [NAND gate](https://www.javatpoint.com/nand-gate-in-digital-electronics). Below are the circuit diagram and the truth table of the SR latch.

## Working 


**Case-1: S’=R’=1 (S=R=0)**

If Q = 1, Q and R’ inputs for 2nd NAND gate are both 1. 

If Q = 0, Q and R’ inputs for 2nd NAND gate are 0 and 1 respectively.
![](https://media.geeksforgeeks.org/wp-content/uploads/RS-with-NAND-gates-2.png)

**Case-2: S’=0, R’=1 (S=1, R=0)**

As S’=0, the output of 1st NAND gate, Q = 1(SET state). 

In the 2nd NAND gate, as Q and R’ inputs are 1, Q’=0. 

![](https://media.geeksforgeeks.org/wp-content/uploads/RS-with-NAND-gates-3.png)

**Case-3: S’= 1, R’= 0 (S=0, R=1)**

As R’=0, the output of 2nd NAND gate, Q’ = 1. 

In the 1st NAND gate, as Q and S’ inputs are 1, Q=0(RESET state). 

![](https://media.geeksforgeeks.org/wp-content/uploads/RS-with-NAND-gates-5.png)

**Case-4: S’= R’= 0 (S=R=1)** 

When S=R=1, both Q and Q’ becomes 1 which is not allowed. So, the input condition is prohibited.


# D Latch

The problematic condition of the S-R latch is the de-assertion of S and R inputs at a similar timing. Such a condition of the indeterminant state is removed in D-latch. These circuits are constructed by using universal gates.

**Block Diagram:**

![t block diagram drawio](https://user-images.githubusercontent.com/73732585/226560450-8b4f6bd6-11ca-42ef-9ca3-05f24437b662.png)

**The implementation of this latch using NAND gates is**

![D latchWITHOUT ENABLE  drawio](https://user-images.githubusercontent.com/73732585/228443953-fd0d8de4-52e6-444b-a244-78c76614911d.png)



This type of latch doesn’t require any separate S or R inputs. This can be constructed by using single input ‘S’ and the other input R is obtained by connecting the inverter at the input.  This single input can be referred to as D. The extension of the S-R latch is known as D-latch.

**Truth Table of D-latch**

![T drawio](https://user-images.githubusercontent.com/73732585/226542538-37d2b34d-3857-4aae-b971-ca837e2a62c6.png)


As the purpose of the S-R latch is to set or reset but the D-latches are capable of storing a single bit of information.


# JK Latch

The Latches in which the output is fed back to the input is known as a J-K latch. The condition of the state under ambiguous has been eliminated in this circuit. When both the inputs J and K are HIGH the output states get toggled. It is similar to the basic S-R gate. The only difference is the feedback path application.

**Block Diagram:**

![t block diagram drawio](https://user-images.githubusercontent.com/73732585/226560758-8ead2f02-71ba-4938-8883-c78f721634fd.png)


**Circuit Diagram:**

![WhatsApp Image 2023-03-21 at 12 50 05 PM (1)](https://user-images.githubusercontent.com/73732585/226540497-5b4f2931-3033-45e0-a6e5-30996eb049e5.jpeg)

**Truth table:**

![JK TRUTH drawio](https://user-images.githubusercontent.com/73732585/226542131-f5095d02-5311-4ab6-ae77-9a74e6a01ff9.png)


# T Latch

The short-circuiting of the inputs of J-K latches are resulting in the formation of T-Latches.  If the input applied is HIGH then the output states results inn Toggling.


**Block diagram:**

![t block diagram drawio](https://user-images.githubusercontent.com/73732585/226560269-d37a74b3-29b6-4969-8995-5a81b2227e15.png)


**Circuit Diagram:**

![image](https://user-images.githubusercontent.com/73732585/226559964-2892cb74-e8f6-4b10-a462-789eb555f09e.png)



**Truth table:**

![T drawio](https://user-images.githubusercontent.com/73732585/226542653-58481638-6152-49a1-81e8-9820c36781fb.png)


