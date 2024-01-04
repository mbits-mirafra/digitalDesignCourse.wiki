# What is overlapping method?


Overlapping method in Moore model is used for detecting the sequence for the given input. When there are multiple pattern overlap with each other then it will be very challenging for detecting the sequence hence we go with overlapping method.

# Why overlapping method is used in FSM?


The overlapping method in finite state machines (FSM) is used to recognize multiple patterns in an input , even when those patterns overlap with each other. This method is used when we want to identify all the occurrences of multiple patterns in a given input.


### **Application of Overlapping method in real world:**

1.Text recognition: The overlapping method can be used to recognize all the keywords in the query, even when they appear in different orders or are separated by other text.

2.Speech recognition: In speech recognition, the input signal is a continuous stream of audio data, and the system needs to recognize multiple spoken words in the input stream. Since spoken words can overlap with each other, Moore's overlapping method can be used to design an FSM that can recognize all the spoken words in the input stream, even when they overlap.

## How Overlapping Moore model is implemented?

Let us consider an example of a sequence detector where the given sequence is 1001, and x be the inputs.

Sequence=1001.

State Diagram:

In the state diagram the (/)in the circle represents the bifurcation of present state and its output.

![overlapping 1 drawio](https://user-images.githubusercontent.com/107295276/229485161-8a07f5c4-6d57-4467-ae44-25fb7a1de88b.png)

Note:**As Moore Model depend only on current state hence one extra state is required for the output to be high**

State Table:

![moore ovstd](https://user-images.githubusercontent.com/107295276/229409536-22d5f74b-dee9-4799-acd6-b6d3d191a222.png)

State assignment:

* A=000
* B=001
* C=010
* D=011
* E=100

D flip-flop excitation table:

![image](https://user-images.githubusercontent.com/107295276/229460271-26e0ca40-dbc9-4349-adf0-4861b8baa8d1.png)

K-Map for D<sub>C</sub>:

![kmap d-ff drawio1](https://user-images.githubusercontent.com/107295276/229468502-5e1d9901-446b-4369-9bd9-2276a9ed306c.png)


D<sub>C</sub>=XQ<sub>B</sub>Q<sub>A</sub>

K-Map for D<sub>B</sub>:

![kmap d-ff drawio 2](https://user-images.githubusercontent.com/107295276/229469386-8f7ade1b-9b8f-431f-96d9-9ddf0b12d677.png)

D<sub>B</sub>=X<sup>'</sup>(Q<sub>C</sub>Q<sub>B</sub>+(Q<sub>A</sub>^Q<sub>B</sub>))

K-Map for D<sub>B</sub>:

![kmap d-ff drawio 3](https://user-images.githubusercontent.com/107295276/229470561-754a0ed6-9723-4528-a822-697532e09f37.png)


D<sub>A</sub>=XQ<sub>B</sub><sup>'</sup>(Q<sub>A</sub><sup>'</sup>+Q<sub>C</sub><sup>'</sup>)+(Q<sub>C</sub><sup>'</sup>Q<sub>B</sub>Q<sub>A</sub><sup>'</sup>)


K-Map for output y:


![kmap d-ff drawio 4](https://user-images.githubusercontent.com/107295276/229473906-3c48d497-5b1b-489d-89b4-46e527c49a33.png)

Y=Q<sub>C</sub>Q<sub>B</sub><sup>'</sup>Q<sub>A</sub><sup>'<sup>





