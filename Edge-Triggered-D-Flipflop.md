## Positive Edge Triggered D flip flop

The Positive edge triggered D type flip flop circuit can be designed with three latches, where two input latches are adjoining with the clock pulse, one latch is attached with the input data, the circuit is designed in such a way that the output response happens only at positive transition of the clock pulse.

### Circuit Diagram

D flip – flop has two inputs , a clock (CLK) input and a data (D) input and two outputs; one is main output represented by Q and the other is complement of Q represented by Q’. The symbol of a D flip – flop is shown below.

![image](https://user-images.githubusercontent.com/114757994/226526433-12b6d803-69c3-4fe7-adf2-7eefa43adb5f.png)

### Implementation

<img src="https://user-images.githubusercontent.com/114757994/226525490-971d2d99-1160-493a-8458-66e23935ef90.png" width="500" height="500">

## Working

### 1. When clk=0 and D=0

<img src="https://user-images.githubusercontent.com/114757994/226527001-6505c0e2-2048-4647-a077-b0dcee40f047.png" width="400" height="400">

If the clock is low, both the output signals to the input stage of RS Latch are high regardless of the data input hence the output latch is unaffected and it stores the previous state

### 2.When clk=0 and D=1

<img src="https://user-images.githubusercontent.com/114757994/226529953-1d9527ac-e467-451c-a8ee-aaad3db417a5.png" width="400" height="400">

Now if the Data input is changed to high, but the clock remains low, then again both the output signal to the input to RS latch are high. Hence regardless of the data input the output of the latch is not changed and it again retain its previous state.

### 3. When clk=1 and D=0

<img src="https://user-images.githubusercontent.com/114757994/226531176-89f8ce94-8f0b-4c5c-86c1-8e9bdd3b2605.png" width="400" height="400">

When clock is going through a positive transition ( low to high ) , the outputs of the input stage are responsible for set or reset operation of the final output and are dependent on data signal. If the data input is low, the output of the lower latch becomes low which resets the output to 0.

### 4. When clk=1 and D=1

<img src="https://user-images.githubusercontent.com/114757994/226532307-2a137575-80c4-4ed6-a115-1c2839fde432.png" width="400" height="400">

 When clock is high , the outputs of the input stage are responsible for set or reset operation of the final output and are dependent on data signal. If the data input is high, the output of the upper latch becomes low and thus sets the latch output to 1

## Truth Table 

![ddd](https://user-images.githubusercontent.com/114757994/226543138-48c3da56-ba53-42ec-98cc-9ca9d120ce2d.png)

From the truth table we can conclude that any input given to data D doesnt matter or dont care when the clock is 0, and we get both the output as high to the input of RS latch. Hence regardless of the input given to the RS latch the output will always retain the previous state. 

The circuit is closely related to the [gated D latch](https://en.wikipedia.org/wiki/Flip-flop_%28electronics%29#Gated_D_latch) as both the circuits convert the two D input states (0 and 1) to two input combinations (01 and 10) for the output SR latch by inverting the data input signal (both the circuits split the single D signal in two complementary S and R signals). The difference is that in the gated D latch simple NAND logical gates are used while in the positive-edge-triggered D flip-flop SR NAND latches are used for this purpose. The role of these latches is to "lock" the active output producing low voltage (a logical zero); thus the positive-edge-triggered D flip-flop can also be thought of as a gated D latch with latched input gates.

## Timing diagram

<img src="https://user-images.githubusercontent.com/114757994/226551524-e0b82a4b-6119-4d72-a4cc-858c608d4c4c.png" width="400" height="400">

# Working Example

![www](https://user-images.githubusercontent.com/92175857/229076167-5b421293-0621-46ce-baa2-d49d593ea68e.png)
![record_GIF](https://user-images.githubusercontent.com/92175857/229076345-a6226b64-99d6-4a6d-be0f-123ec948abb3.gif)

The light green wire shows that it is carrying one and dark green wire shows that it is carrying zero. It shows that output Q follows the input D only when the clock input changes from 0 to 1 (positive edge). Then even if the clock input remains 1 the output retains previous state does not change according to input. Hence this circuit acts as a positive edge triggered flip flop.

