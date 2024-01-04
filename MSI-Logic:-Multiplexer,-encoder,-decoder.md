

# Combinational circuit

The output is a pure function of the present input only.
 
Types of combinational logic circuits, such as Multiplexer,  De-multiplexer, Decoder, Encoder,Adder, Subtractor,Comparator,Divider, Multipler. 

# Multiplexer

A multiplexer  is defined as a combinational circuit that selects one of several data inputs and forwards it to the output.
A multiplexer  has 2^n input lines,n select lines and a single output line. 
 The inputs to a multiplexer can be analog or digital. 
Multiplexers that are built from transistor and relays are termed as analog multiplexers which are used in analog applications. 
 Multiplexers that are built from logic gate termed as digital multiplexers which are used in digital applications. 
The multiplexer or MUX is a digital switch, also called as data selector.

# why multiplexer?
In digital systems, many times it is necessary to select a single data line from several data-input lines and the data from the selected data input line should be available on the output line. The digital circuit which does this task is a multiplexer.

A multiplexer reduces the number of wires used.Hence it reduces the circuit complexity and overall cost.

The below figure shows the block diagram of a multiplexer consisting of 2^N  input lines, N selection lines and one output line.

When Enable=0,irrespective of the input the output is zero always.

When Enable=1,the data at the selected input appears as output.


![UU](https://user-images.githubusercontent.com/115996964/225261540-90566ee7-1468-4fb5-83dd-fefdd981882a.jpg)


**The equation for Number of Selection lines given below**

**Number of selection line =log2(Number of input )**

and also we can find Number of input by using following equation

**Number of input= 2 ^ (Number of selection line)**

For example, 

for 4 :1 mux  the Number of selection lines =log2(4)
                                      = **2**

for 2 selection lines the number of inputs=2^2
                                           =**4**

# Type of  Multiplexer
|**Sr.no**| **topics**                             | 
|:--------|:-----------------------------------------------|
1|[2-to-1](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/MSI-Logic:-Multiplexer,-encoder,-decoder#2-to-1-multiplexer)| 
2|[4-to-1](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/MSI-Logic:-Multiplexer,-encoder,-decoder#41-multiplexer) | 
3|[8-to-1 ](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/MSI-Logic:-Multiplexer,-encoder,-decoder#8-to-1-multiplexer) |

# 2 to 1 Multiplexer
In 2×1 multiplexer, there are only two inputs, i.e., A0 and A1, 1 selection line, i.e., S0 and single outputs, i.e., Y. 
On the basis of the combination of inputs which are present at the selection lin e S0, one of these 2 inputs will be connected to the output.

**Block Diagram**

<img width="362" alt="11" src="https://user-images.githubusercontent.com/115996964/225265421-360df258-bf19-44fb-8233-c4313cfee8c5.png">


**Truth Table**

![](https://static.javatpoint.com/tutorial/digital-electronics/images/multiplexer2.png)

**Logical expression**

Y=S0'.A0+S0.A1

![multiplexer3](https://user-images.githubusercontent.com/115996964/223381809-dc1ff73e-4244-4730-8781-0dd92c3b146b.jpg)

# 4×1 multiplexer

In the 4×1 multiplexer, there is a total of four inputs, i.e., A0, A1, A2, and A3, 2 selection lines, i.e., S0 and S1 and single output, i.e.,Y.
 On the basis of the combination of inputs that are present at the selection lines S0 and S1, one of these 4 inputs are connected to the output. 

**Block Diagram**



<img width="175" alt="4 1 mux b" src="https://user-images.githubusercontent.com/115996964/223384468-f3323713-bb93-45f4-85c8-14f14475cb32.png">

**Truth Table**

<img width="140" alt="4 1 muc t" src="https://user-images.githubusercontent.com/115996964/223385027-d394b8ec-1eb9-47c6-a799-40a719e95da9.png">


**logical expression**

Y=S1' S0' A0+S1' S0 A1+S1 S0' A2+S1 S0 A3


Logical circuit

<img width="335" alt="4 1 mux cr" src="https://user-images.githubusercontent.com/115996964/223385284-f28e07d0-5839-4dbb-b374-76939d83e041.png">

# 8 to 1 Multiplexer

In the 8 to 1 multiplexer, there are total eight inputs, i.e., A0, A1, A2, A3, A4, A5, A6, and A7, 3 selection lines, i.e., S0, S1and S2 and single output, i.e., Y. 
On the basis of the combination of inputs that are present at the selection lines S0, S1, and S2, one of these 8 inputs are connected to the output.

**Block Diagram** 

<img width="362" alt="12" src="https://user-images.githubusercontent.com/115996964/225266075-84cfc64b-28a5-491b-824c-7108e7c7a57d.png">


**Truth Table**

<img width="212" alt="8 1 mux t" src="https://user-images.githubusercontent.com/115996964/223386216-e68f64ad-5f9d-4663-98ac-be7e44e2bd07.png">

 
**logical expression**

Y=S0'.S1'.S2'.A0+S0.S1'.S2'.A1+S0'.S1.S2'.A2+S0.S1.S2'.A3+S0'.S1'.S2 A4+S0.S1'.S2 A5+S0'.S1.S2 .A6+S0.S1.S3.A7

**Logical circuit**

<img width="362" alt="8 1 mux cc" src="https://user-images.githubusercontent.com/115996964/223386646-b21076fe-5032-4d93-b9ee-b8e99d9dd202.png">

# 6 to 1 Multiplexer

To make an 8:1 mux work as a 6:1 mux, we can tie the two most significant input lines of the 8:1 mux to either ground or VCC. This effectively eliminates those two input lines and leaves you with six remaining inputs, which can be used to implement a 6:1 mux. The select lines of the 8:1 mux should be adjusted to only select from the remaining six input lines.

****Block Diagram:****

![f](https://user-images.githubusercontent.com/115388361/225096355-8056d913-9896-4d15-a821-0e3d160f571b.png)

****Truth table:****

![ww](https://user-images.githubusercontent.com/115388361/225096687-1741ffcc-757b-41fb-b581-63c92b8ec509.png)

**logical expression**

Y=S0'.S1'.S2'.A0+S0.S1'.S2'.A1+S0'.S1.S2'.A2+S0.S1.S2'.A3+S0'.S1'.S2 A4+S0.S1'.S2.A5

**Logical circuit**

![6 to 1 mux](https://user-images.githubusercontent.com/115996964/225811347-4f454cd3-0638-4f2f-8f84-dec1e11e1fb8.jpg)


## Advantages of a Multiplexer
A multiplexer reduces the number of wires used. Hence it reduces the circuit complexity and overall cost.
Multiplexer does not need the k-maps (Karnaugh map) and simplification.

## Disadvantages of multiplexer 

Additional delays required within switching ports & I/O signals which propagate throughout the multiplexer.
The controlling of multiplexer can be done by using additional I/O ports.

## Applications of a Multiplexer

**Communication Systems**

![images (1)](https://user-images.githubusercontent.com/115996964/225786490-533f68c0-86b9-44d3-93a5-f1cbe6f79b31.jpeg)

 Multiplexers are used as a data selector to select one out of many data inputs in communication systems to transmit the various types of data (audio, video, etc.) at the same instant. Hence it increases the efficiency of the communication system by allowing various types of data into single transmission lines

**Telephone Networks**

![images (2)](https://user-images.githubusercontent.com/115996964/225786516-e8f2c285-a45c-489c-856d-b9f494d346ab.jpeg)


In a telephone network, multiplexers can be used to transmit multiple audio signals into a single channel.

**Implementation Of 4x1 Mux Using 2x1 Mux**

We can implement 4x1 Mux using Three 2x1 Mux as show below.

<img width="403" alt="ww" src="https://user-images.githubusercontent.com/115996964/228126752-6d19305b-b21e-4a82-a1db-4de6e4638369.png">


**Implementation Of 8x1 using Two 4x1 Mux and One  2x1 Mux**

![8_1_multiplexer](https://user-images.githubusercontent.com/115996964/225053389-6c78ad71-3f5e-4fbd-9734-99ccbcf6515d.jpg)

**Implementation Of 8x1 using Seven 2x1 Mux**

![eeeeee](https://user-images.githubusercontent.com/115996964/225054327-737de45f-3a67-4f84-88aa-516e76d07774.png)

**Implementation Of 16x1 using  4x1 Mux**

We can implement 16x1 Mux using Five 4x1 Mux as show below.

![12-4](https://user-images.githubusercontent.com/115996964/225054997-283e6097-e9fc-40ce-a0ec-844146d1ae70.png)

**Implementation Of 16x1 using  two 8x1 Mux and One  2x1 Mux**

![multiplexer14](https://user-images.githubusercontent.com/115996964/225055609-385b296d-b8a0-48e1-afdc-57d7a546ed3e.png)


***

# De-multiplexer
A De-multiplexer is a combinational circuit that has only 1 input line ,N select line and 2N output lines.
 Demultiplexer is also known as data distributor

# Why De-multiplexer?
In digital systems, many times it is necessary to select a  multiple data line from one data-input lines and the data from the selected data input line should be available on the output line. The digital circuit which does this task is a de-multiplexer.



# Type of De-multiplexer (De-mux)
|**Sr.no**| **topics**                             | 
|:--------|:-----------------------------------------------|
1|[1-to-2](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/MSI-Logic:-Multiplexer,-encoder,-decoder#1-to-2-de-multiplexer)| 
2|[1-to-4](https://github.com/mbits-mirafra/digitalDesignCourse/wiki/MSI-Logic:-Multiplexer,-encoder,-decoder#1-to-4-de-multiplexer) | 

# 1 to 2 De-multiplexer
In the 1 to 2 De-multiplexer, there are only two outputs, i.e., Y0, and Y1, 1 selection lines, i.e., S0, and single input, i.e., A. 
On the basis of the selection value, the input will be connected to one of the outputs.

# Block Diagram 

<img width="500" alt="13" src="https://user-images.githubusercontent.com/115996964/225267471-a654a74d-9a47-45f4-b565-f2e85f0baea7.png">


# Truth Table

![de-multiplexer2 tr](https://user-images.githubusercontent.com/115996964/224612789-2dadae42-a4a0-4059-b44c-9adf50c4e74f.png)


# Logical expression 

Y0=S0'.A

Y1=S0.A

# Logical circuit

![de-multiplexer3 crui](https://user-images.githubusercontent.com/115996964/224612899-1877e173-feb5-48f7-8f65-119d4ebc890c.png)


# 1 to 4 De-multiplexer

In 1 to 4 De-multiplexer, there are total of four outputs, i.e., Y0, Y1, Y2, and Y3, 2 selection lines, i.e., S0 and S1 and single input, i.e., A. 
On the basis of the combination of inputs which are present at the selection lines S0 and S1, the input be connected to one of the outputs.


# logical expression 

Y0=S1' S0' A

y1=S1' S0 A

y2=S1 S0' A

y3=S1 S0 A

# Block Diagram



![de-multiplexer4 4 1 bl](https://user-images.githubusercontent.com/115996964/224613344-1b110f6d-bd09-4d64-ba1a-275ba929ce50.png)


# Truth Table

![4 1 demux tr](https://user-images.githubusercontent.com/115996964/224613467-f790efbe-5733-4e39-a93e-df4da866876c.png)


# Logical circuit

![1 4 cri de](https://user-images.githubusercontent.com/115996964/224613493-fd8a2d27-d431-455f-b4f5-90257fd80000.png)

# Advantages of De-multiplexer
    
The Audio or Video signals transmission needs a combination of Mux and Demux.

Demux is used as a decoder within the security systems of banking sectors.

The communication system efficiency can be enhanced through the combination of Mux & Demux.
 
 
#  Disadvantages of De-multiplexer

Bandwidth wastage might happen.

Because of the synchronization of the signals, delays might take place


# Applications of De-multiplexer

**Communication System**  

The demultiplexer receive the output signals of the multiplexer and converts them back to the original form of the data at the receiving end.

**Data Routing**

![images (2)](https://user-images.githubusercontent.com/115996964/225789212-429d660c-0100-4bba-8897-1e1bd13c3b07.png)

Selecting different IO devices for data transfer.



**Implementation Of  4x1 De-Mux using 2x1 De-Mux**

![download](https://user-images.githubusercontent.com/115996964/225056578-5b9b2957-6b2d-4a1c-8be8-31c18a020da5.png)

# Encoder:

****What is a Encoder?****

The combinational circuits that change the binary information into N output lines are known as Encoders. The binary information is passed in the form of 2^N input lines.

![image](https://user-images.githubusercontent.com/115388361/223391484-3a7fbf3d-d017-459a-97bf-80a802b1f0af.png)

****Why is it used?****

The main idea behind using encoders is to save space occupied by data and reduce the number of wires required to implement circuits.

****When is it used?****

Encoders are used to translate the decimal values to the binary in order to perform the binary functions such as addition, subtraction.

****Advantage of Encoder:****

The main advantage of using an encoder in digital electronics is that it allows for the 
1. reduction of data size: one of the example is compression
2. simplification of data transmission.
 
  Real time Examples of Encoder?
* Communication Systems: In communication systems, encoders are used to convert analog signals into digital signals, which are then transmitted over 
  digital networks. For example, a modem encodes analog signals from a telephone line into digital signals that can be transmitted over the internet.

![image](https://ictsmart.tripod.com/ict4/images/modem2.gif)

* Barcode Readers: Barcode readers use encoders to convert the patterns of lines and spaces on a barcode into readable characters. This allows barcodes 
  to be used to identify products, track inventory, and perform other tasks.

![image](https://learnlearn.uk/igcseict/wp-content/uploads/sites/3/2015/10/barcode.jpg)


### 4 to 2 Line Encoder:
There are total of four inputs, i.e., Y0, Y1, Y2, and Y3, and two outputs, i.e., A0 and A1.

![image](https://user-images.githubusercontent.com/115388361/223392747-0f9df548-82a2-495e-9cbd-293d8c0e3a7b.png)

****Truth Table:****

![Untitled Diagram drawio (4) drawio](https://user-images.githubusercontent.com/115388361/225295312-e7e57dca-f17b-4340-ab1c-9ef7d6889112.png)

Logical Expression of 4 to 2 line Encoder:

A1=Y3+Y2    

A0=Y3+Y1

****Logic Circuit:****

![Untitled Diagram drawio (6)](https://user-images.githubusercontent.com/115388361/225293087-6bbe5fa2-46e1-40b7-921c-adb5d8764744.png)

* If input line "0010" and "0100" are active, the encoder will output "100", which represents the binary value of 4 (because "0100" has a higher value 
  than "0010"). If more than one input line is active, the encoder will output the code corresponding to the highest-value input.
* In a 4 to 2 line encoder, each input line should represent a unique binary value. Therefore, if an input such as "0011" is applied to the 4 to 2 line 
  encoder, it will not match any of the valid inputs, and the encoder will output "00", which represents an invalid or unused input condition.

****8 to 3 Line Encoder:****

The 8 to 3 line Encoder is also known as Octal to Binary Encoder. In 8 to 3 line encoder, there is a total of eight inputs, i.e., Y0, Y1, Y2, Y3, Y4, Y5, Y6, and Y7 and three outputs, i.e., A0, A1, and A2.

![image](https://user-images.githubusercontent.com/115388361/223396204-048ab44d-e85d-4334-b7bf-5b4db77c6e8e.png)

![image](https://user-images.githubusercontent.com/115388361/223397524-a3597d60-48ed-40b3-b114-985b258f7254.png)

****Logical Expression:****

A2=Y4+Y5+Y6+Y7

A1=Y2+Y3+Y6+Y7

A0=Y7+Y5+Y3+Y1

****Logical circuit:****

![image](https://user-images.githubusercontent.com/115388361/223399462-7c1c76a9-56f2-416c-b52f-e1897f4ff15c.png)

### Priority Encoder:

In this priority encoder, there are total of 4 inputs, i.e., Y0, Y1, Y2, and Y3, and two outputs, i.e., A0 and A1. The Y3 has high and Y0 has low priority inputs.

****Why****

If more than one input signal is active at the same time, the priority encoder will prioritize the input signal with the highest priority and produce a code for that input signal.

****Application:**** 
Priority encoders are commonly used in microprocessors and digital systems where multiple interrupt signals may be active at the same time, and the highest-priority interrupt needs to be serviced first.

****Logical Expression:****

![image](https://www.tutorialspoint.com/digital_circuits/images/k_map.jpg)

A1=Y3+Y2

A0=Y3+Y2'.Y1

V=Y0+Y1+Y2+Y3

****Truth Table:****

![image](https://user-images.githubusercontent.com/115388361/223400345-9f6a8f14-f2b2-428b-91ea-cd98758869e7.png)

****Logic Circuit:****

![image](https://user-images.githubusercontent.com/115388361/223400510-6f3f8234-c26e-4ef6-b758-c9132b0da93d.png)

Difference between Normal encoder and One hot encoder:

![Untitled Diagram drawio (2)](https://user-images.githubusercontent.com/115388361/225284708-a090f77f-f17d-470d-8da4-985c2c57dd94.png)

***

# Decoder:

![image](https://user-images.githubusercontent.com/115388361/223404261-8de7c78b-ce31-4039-bd80-70f46a3d8cd8.png)

****What is a decoder?****

 The combinational circuit that changes the binary information into 2N output lines is known as Decoders.

****Where is it used?****

Decoders are used to convert an analogue signal into digital data, which can then be processed by a computer.

****When is it used?****

when we need to input data to a specific output line.

****How does it work?****

One of these outputs will be active High based on the combination of inputs present, when the decoder is enabled. That means the decoder detects a particular code.

****Advantages of Decoder:****

The advantage of a decoder is that it enables the efficient transmission, storage, and execution of digital data and instructions by allowing the original information to be retrieved from a compressed or encoded format.

### Real time examples:

1. Remote Control: When you press a button on a remote control, the signal is transmitted to the TV as a series of encoded pulses. The decoder in the TV 
   then decodes these pulses to determine which button was pressed, and it responds accordingly.

 <img src="https://64.media.tumblr.com/42a5d003a625211cbc069cbeacfa6be1/tumblr_n9yfhtNWAn1tdhimpo1_640.gifv" width="200" height="200">


2. Security System: A security system may use a decoder to decode an encoded signal from a sensor or detector. The decoder then determines if the signal 
   indicates a breach of security and triggers an alarm if necessary. 
### 2 to 4 line Decoder:

In the 2 to 4 line decoder, there is a total of three inputs, i.e., A0, and A1 and E and four outputs, i.e., Y0, Y1, Y2, and Y3. 
For each combination of inputs, when the enable 'E' is set to 1, one of these four outputs will be 1.

****Block Diagram :****

![image](https://user-images.githubusercontent.com/115388361/223405261-f0a696f5-ad8c-42f9-b2dd-9aa9beef3fd6.png)

Truth Table:

![image](https://user-images.githubusercontent.com/115388361/223405344-44c4bf8b-3ab2-452a-aee6-99d30c3eec2a.png)

****Logical Expression:****

Y3=E.A1.A0

Y2=E.A1.A0'

Y1=E.A1'.A0

Y0=E.A1'.A0'

****Logic Circuit:****

![image](https://user-images.githubusercontent.com/115388361/223405770-6e1bf3f4-2a70-4c6c-832d-c441a89a78e4.png)

### 3 to 8 line decoder:

The 3 to 8 line decoder is also known as Binary to Octal Decoder. In a 3 to 8 line decoder, there is a total of eight outputs, i.e., Y0, Y1, Y2, Y3, Y4, Y5, Y6, and Y7 and three outputs, i.e., A0, A1, and A2. This circuit has an enable input 'E'. 
when enable 'E' is set to 1, one of these four outputs will be 1.

****How a 3 to 8 line decoder is known as binary to octal decoder ?****

For example,
if the inputs are A2 = 1, A1 = 0, and A0 = 1, 
output will be Y7 = 0, Y6 = 0, Y5 = 0, Y4 = 0, Y3 = 1, Y2 = 0, Y1 = 1, and Y0 = 0, which represents the octal number 12.
So, in this example, the 3-bit binary input (A2, A1, A0) is being decoded into an 8-bit output (Y7, Y6, Y5, Y4, Y3, Y2, Y1, Y0) that represents an octal number.

****Block Diagram:****

![Untitled Diagram drawio (13)](https://user-images.githubusercontent.com/115388361/225670465-c20e1389-af33-41b5-86e2-1955c81384b1.png)

****Truth Table:****

![image](https://user-images.githubusercontent.com/115388361/223406473-36cf1025-9978-462d-8f6f-0db7796d16d8.png)

****Logical Expression:****

Y0=A0'.A1'.A2'

Y1=A0.A1'.A2'

Y2=A0'.A1.A2'

Y3=A0.A1.A2'

Y4=A0'.A1'.A2

Y5=A0.A1'.A2

Y6=A0'.A1.A2

Y7=A0.A1.A2

****Logic Circuit:****

![image](https://user-images.githubusercontent.com/115388361/223406978-9bebbc34-d585-4cdb-b714-885c3f30ea68.png)


***











 






















