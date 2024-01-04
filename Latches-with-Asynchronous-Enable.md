

# Gated S-R Latch

A Gated SR Latch is a special type of SR Latch having three inputs, i.e., Set, Reset, and Enable. The enable input must be active for the SET and RESET inputs to be effective.

The ENABLE input of gated SR Latch enables the operation of the SET and RESET inputs.This ENABLE input connects with a switch.

The Set-Reset inputs are enabled when this switch is on. Otherwise, all the changes are ignored in the set and reset inputs.

**The logical circuit of a Gated SR Latch  and truth table are shown below.**

![SR ASYNC](https://user-images.githubusercontent.com/73732585/228459811-d513a340-d9c0-4250-a04c-22ee7c4e61fe.png)


**Working:**
![4th asyncronus](https://user-images.githubusercontent.com/116264695/229411774-268e118e-a7c0-405f-be5a-e4afa7f72ea8.PNG)
<img src="https://user-images.githubusercontent.com/116264695/229412020-80719514-2562-4ea2-9b42-b252184d4d74.PNG" width="500" height="500">


![Untitled Diagram drawio (3)](https://user-images.githubusercontent.com/116264695/228439913-ac41f8a4-7a48-4d9c-b569-1d1b90124c45.png)



**Timing Diagram:**

![SR timing diagram async (1) drawio](https://user-images.githubusercontent.com/73732585/228435993-df8be767-3c77-4ba9-bc75-fb995d7431f3.png)


# Gated D Latch
 
The output of the latch is the same as the input passed to the Data input when the ENABLE input is set to 1. At that time, the latch is open, and the path is transparent from input to output.
If the ENABLE input is set to 0, the D latch's output is the last value of the latch, i.e., independent from the input D, and the latch is closed.

**Block Diagram:**

![Dasync block drawio](https://user-images.githubusercontent.com/73732585/228428709-a44dda77-047f-42d8-8b7d-2844938f77b2.png)



**Circuit diagram:**

![D CIRCUIT drawio](https://user-images.githubusercontent.com/73732585/228429474-027b05e6-0275-47f7-b4b9-7e3d0f755904.png)


**Truth table:**

![D DRUTH ASYNC drawio](https://user-images.githubusercontent.com/73732585/228432262-e03fd7a5-0f34-4ecb-b835-63e161555820.png)



**Working:**

![d case1 d_0 png](https://user-images.githubusercontent.com/73732585/228423385-3e75161b-be20-47a4-a165-845fa85c3225.png)


![case2 d_1](https://user-images.githubusercontent.com/73732585/228486761-9cee482d-6299-4e5d-ab3c-a96ddc54398a.png)



**Timing diagram:**

![d timing diagram async drawio](https://user-images.githubusercontent.com/73732585/228424773-d6ed9695-b041-49ef-838c-27f7c178496e.png)



# Gated J-K Latch

The Latches in which the output is fed back to the input is known as a J-K latch. The condition of the state under ambiguous has been eliminated in this circuit. When both the inputs J and K are HIGH the output states get toggled. It is similar to the basic S-R gate. The only difference is the feedback path application.

**Block Diagram:**
 
![async block drawio](https://user-images.githubusercontent.com/73732585/228427959-a3e1eebf-aa27-48a4-9968-3f46e74736c4.png)


**Circuit diagram:**

![WhatsApp Image 2023-04-03 at 10 22 10](https://user-images.githubusercontent.com/116264695/229414837-22861b9a-df47-484b-a0b0-e08f22cc6c8c.jpeg)



**Truth table:**

![JK ASYNCTRUTHTABLE drawio](https://user-images.githubusercontent.com/73732585/228430277-3acbdc06-db56-4e50-a892-f6416907688a.png)



**Working:**

![jk case1](https://user-images.githubusercontent.com/116264695/229412991-9a6af265-5b7f-4134-92b9-690b1bc26e95.PNG)
![jk acse2](https://user-images.githubusercontent.com/116264695/229413026-ce71dcd9-28e0-47fb-9c2b-22591a71e422.PNG)
![jk case3](https://user-images.githubusercontent.com/116264695/229413294-c29462e8-eb80-41f3-aa9f-85ad8fd44e8d.PNG)
![jk acse 4](https://user-images.githubusercontent.com/116264695/229413321-43ec0701-c7c5-4417-8e98-7bb6ed6ddbb8.PNG)




**Timing diagram of Jk Latch**


![JK MOD timing diagram async (1) drawio](https://user-images.githubusercontent.com/73732585/228435495-f7be81f3-c1d2-4065-81fa-6c931e8d83f8.png)




# Gated T latch

The JK latch inputs are shorted to create the T latch. The T latch’s output switches on and off when the input is set to 1 or high.When the input of T is 0 then the output will retain the same (no change).

**Block Diagram:**

![T async block drawio](https://user-images.githubusercontent.com/73732585/228428495-e4f91997-441b-4015-b4c6-e8f825674408.png)



**Circuit diagram:**

![T ASYNC drawio](https://user-images.githubusercontent.com/73732585/228424344-bd31a916-d568-4939-9ebb-9be9912946e5.png)



**Truth table:**

![T drawio](https://user-images.githubusercontent.com/73732585/228431539-14d90613-867c-4b37-80e2-dd0f4a3dfa2c.png)



**Working:**

![Untitled Diagram drawio (4)](https://user-images.githubusercontent.com/116264695/228440252-b2439ada-b8dd-452d-87a2-5c010120acd5.png)



**Timing Diagram:**

![t timing diagram async drawio](https://user-images.githubusercontent.com/73732585/228424269-062691e2-bf85-44f9-9825-e47be39f06e1.png)

