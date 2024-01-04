 # Binary Coded Decimal
## What is BCD?
The BCD system offers relative ease of conversion between machine-readable and human-readable numerals. 
## Why BCD? 
With BCD, coders represent every decimal digit with four to eight digits, often called bits, using only zero and one. For example, you could represent a decimal value of five in BCD as 0101. The goal of BCD is to make it simpler to convert human numbers into values that a machine can understand.
## Advantage
An advantage of the Binary Coded Decimal system is each decimal digit is denoted by a group of 4 binary digits and that it allows easy conversion between decimal a base-10 system and binary a base-2 system.



![image](https://user-images.githubusercontent.com/126642704/223405221-27be0e58-d953-4c29-af7d-66622cc9faec.png)

A disadvantage is BCD code does not used all the states between binary 1010 for the decimal 10 and binary 1111 for the decimal 15. 
## Binary coded decimal disadvantage


![image](https://user-images.githubusercontent.com/126642704/223406903-f4200322-27fa-405c-8c5e-0c17f39b7a30.png)
## BCD Application
## BCD Usage in Alpha-Numeric Display and RTC
BCD was commonly used for displaying alpha-numeric in the past but in modern-day BCD is still used with real-time clocks or RTC chips to keep track of wall-clock time and it’s becoming more common for embedded microprocessors to include an RTC.

RTC (Real-Time Clock) is a hardware component that keeps track of the current date and time. BCD (Binary-Coded Decimal) is a way of representing decimal numbers in a binary format. Combining these two, an RTC application using BCD involves programming the RTC to keep track of the current date and time in BCD format.

## Alphanumeric Display


![image](https://user-images.githubusercontent.com/126642704/225321257-08f58467-547e-41ee-8fff-25ec6a07faa0.png)

It’s very common for RTCs to store the time in BCD format.

A binary clock might use LEDs to express binary values. With this clock each column of LEDs displays a binary-coded decimal numeral.

## Real Time Clock (RTC) Chips


## BCD Format

![image](https://user-images.githubusercontent.com/126642704/225322302-59786646-081e-4224-9996-40c484e19dc4.png)





## BCD Representation

<img src="https://user-images.githubusercontent.com/126642704/226091353-65cb2119-54f0-46f0-aec9-cc11a9f6707b.png" height="700" width="700">

## BCD Classification


BCD is classified into two categories weighted and non weighted codes.

<img src="https://user-images.githubusercontent.com/126642704/227110808-4f82426b-fcd7-432c-bc36-8dd62f6e26bb.png" height="500" width="500">

## Weighted Binary Code
Weighted binary codes are those binary codes which obey the positional weight principle. 


Each position of the number represents a specific weight. Several systems of the codes are used to express the decimal digits 0 through 9.
In these codes each decimal digit is represented by a group of four bits.

![image](https://user-images.githubusercontent.com/126642704/225515416-08b57c01-0c1c-4cba-8181-e4ce23dfd47c.png)

Weighted codes are used in:

a) Data manipulation during arithmetic operation.

Data is manipulated by using the arithmetic instructions in digital computers. Data is manipulated
to produce results necessary to give solution for the computation problems. The Addition,
subtraction, multiplication and division are the four basic arithmetic operations.


b) For input/output operations in digital circuits

A digital I/O board is an interface board that adds the ability to input and output digital signals in parallel to a computer. Using a digital I/O device makes it possible to monitor (read) the statuses of measuring devices as well as the relays and operation switches of various types of control circuits. In addition to controlling output for lamps, LEDs, 7-segment displays, and relays, such products can also be used as an interface for digital communication with controllers such as a PLC (sequencer).

![ezgif com-resize (2)](https://user-images.githubusercontent.com/126642704/225645575-7e2f7c72-4028-43f8-b1da-b60e58f4787a.gif)


c) To represent the decimal digits in calculators, volt meters etc.
## Weighted code Examples

8421 code

2421 code

5211 code

## 2421 Code

This code also a 4 bit application code where the binary weights carry 2, 4, 2, 1 from left to right.

<html>
<body>
<!--StartFragment-->

DECIMAL NUMBER | BINARY NUMBER | 2421 CODE(1st possibility) | 2421 CODE(2nd possibility) | 
-- | -- | -- | -- | 
0 | 0 | 0000 | 0000 |
1 | 1 | 0001 | 0001 |
2 | 10 | 0010 | 1000 |
3 | 11 | 0011 | 1001 |
4 | 100 | 0100 | 1010 |
5 | 101 | 1011 | 0101 |
6 | 110 | 1100 | 0110 |
7 | 111 | 1101 | 0111 |
8 | 1000 | 1110 | 1110 |
9 | 1001 | 1111 | 1111 |

<!--EndFragment-->
</body>
</html>


## why 2421 code?

The weights of this code are 2, 4, 2 and 1.

This code has all positive weights. So, it is a positively weighted code.

It is an unnatural BCD code. Sum of weights of unnatural BCD codes is equal to 9.

It is a self-complementing code. 

![ezgif com-resize (1)](https://user-images.githubusercontent.com/126642704/225366922-d40556e1-c7df-4db7-8b76-8eb186bcf21c.gif)

Self-complementing binary codes are those whose members complement on themselves.

## Example 
Let us find the 2421 equivalent of the decimal number 786. This number has 3 decimal digits 7, 8 and 6. From the table, we can write the 2421 codes of 7, 8 and 6 are 1101, 1110 and 1100 respectively.

Therefore, the 2421 equivalent of the decimal number 786 is 110111101100.

# 5211 Code
This code is also a 4 bit application code where the binary weights carry 5, 2, 1, 1 from left to right.
<html>
<body>
<!--StartFragment-->

DECIMAL NUMBER | BINARY NUMBER | 5211 CODE(1st possibility) | 5211 CODE(2nd possibility) |
-- | -- | -- | -- |
0 | 0 | 0000 | 0000 |
1 | 1 | 0001 | 0010 |
2 | 10 | 0011 | 0100 |
3 | 11 | 0101 | 0110 |
4 | 100 | 0111 | 0111 |
5 | 101 | 1000 | 1000 |
6 | 110 | 1010 | 1001 |
7 | 111 | 1100 | 1011 |
8 | 1000 | 1110 | 1101 | 
9 | 1001 | 1111 | 1111 |

<!--EndFragment-->
</body>
</html>

## why 5211 Code? 
Because, 5211 is reflective

A code is said to be reflective when code for 9 is complement for the code for 0, and so is for 8 and 1 codes, 7 and 2, 6 and 3, 5 and 4. 
In the above table

* "9" is the 1's complement of "0".

* "8" is the complement of "1".

* "7" is the complement of "2" etc..


 


## Non-Weighted Codes
In this type of binary codes, the positional weights are not assigned.
The examples of non-weighted codes are Excess-3 code and Gray code.

# Non-weighted Code Application

In Shift position encoding

Shift position encoding is a technique used in some non-weighted code applications, such as in text processing or natural language processing (NLP). 


In the context of real-time applications, shift position encoding can be used in various scenarios, such as audio or video processing, where different data streams may have different delays or latencies. By aligning these data streams through shift position encoding, it is possible to improve the overall performance and accuracy of the application.



























## Why Excess-3 Code?
Excess-3 is sometimes preferred over other BCD codes because it has some advantages in certain applications.

These are unweighted binary decimal codes.

These are self-complementary codes.

It has no limitation, and it considerably simplifies arithmetic operations.

It is particularly significant for arithmetic operations as it overcomes shortcoming encountered while using 8421 BCD code to add two decimal digits whose sum exceeds 9.


## BCD to Excess-3 conversion
The process of converting BCD to Excess-3 is quite simple from other conversions. The Excess-3 code can be calculated by adding 3, i.e., 0011 to each four-digit BCD code
![image](https://user-images.githubusercontent.com/126642704/225836376-4689edbb-e347-4c7b-b148-31b9c5d61831.png)








Now, we will use the K-map method 

![image](https://user-images.githubusercontent.com/126642704/227250129-84059238-7523-4cfd-8c55-0cbac53d90f6.png)

![image](https://user-images.githubusercontent.com/126642704/227251910-05c8fd44-6c18-4c80-82c1-010e4fd1c15c.png)

  **(b) K map for X**

![image](https://user-images.githubusercontent.com/126642704/227252984-f95bd1e7-10ab-4374-89e7-8ebd940518dd.png)

![image](https://user-images.githubusercontent.com/126642704/227253236-4ec9c172-547e-4a58-be4b-81346d06079c.png)



w=A+BC+BD

x=B' C+B' D+BC' D'

y=CD+C'D'

z=D

![image](https://user-images.githubusercontent.com/126642704/223627585-9e37448c-74ab-46d6-b4d8-2880b2f95fa6.png)

### Example: (00001011001)BCD

 first, we will make the group of 4 bits from right to left. Then, we will add 0011 in each group of 4 bits in order to get the excess-3 code.

<img src="https://user-images.githubusercontent.com/126846557/227427083-33344942-64fb-4ead-ac91-b851bf38514d.jpg">




## Excess-3 to BCD conversion
The process of converting Excess-3 to BCD is opposite to the process of converting BCD to Excess-3. The BCD code can be calculated by subtracting 3, i.e., 0011 from each four-digit Excess-3 code.

![image](https://user-images.githubusercontent.com/126642704/223629248-961df2c8-dd44-45d8-a611-22adfc3f1074.png)


![image](https://user-images.githubusercontent.com/126642704/227262879-ac83dfad-9ed0-4cc3-94dc-cec1358fb8dc.png)



Corresponding minimized Boolean expressions for Excess-3 code 
 
w = A+B'C+BD

x = BC + B'D +BC'D'

y = CD + C'D'

z = D  


![image](https://user-images.githubusercontent.com/126642704/227267073-a52bdbca-8424-4ad5-b34b-96844588d117.png)



 






## Example: (101110001100)Excess-3
To find the BCD code of the given BCD number, first, we make the group of 4 bits from right to left. Then, we subtract 0011 in each group of 4 bits in order to get the BCD code.

![image](https://user-images.githubusercontent.com/126642704/223632616-1cbe55c9-f1f6-4325-b9c8-8280cdad08c9.png)
## The procedure behind above solution

![2's complement of 0011(i e3) First take 1's complement of 0011 i e 1100 Then add 1 1100+1=1101 For each grp of 4 bit add 1101 We get 1011+ 1000+ 1100+ 1101 1101 1101 = 1000 =0101 =1001](https://user-images.githubusercontent.com/126642704/225358176-3ccfc13b-3339-4ac5-b07a-8f907ccb89c8.gif)

*For 1011

*We have to subtract 1011 by 0011 (i.e by 3)

* Follow the 2's complement method

*For 2's complement first we have to take the 1's complement of 0011

* i.e, 1100

*Then add 1

 1100+
     1
=1101

*Finally add      1011+
                 1101

 We get output   =1000


*For 1000

*We have to subtract 1000 by 0011 (i.e by 3)

Follow the 2's complement method

*For 2's complement first we have to take the 1's complement of 0011

i.e, 1100

*Then add 1

1100+ 1 =1101

*Finally add 1000 + 1101

We get output =0101

# For 1100

*We have to subtract 1100 by 0011 (i.e by 3)

Follow the 2's complement method

*For 2's complement first we have to take the 1's complement of 0011

i.e, 1100

*Then add 1

1100+ 1 =1101

*Finally add 1100 + 1101

We get output =1001


















 
# Sequential Codes

Sequential codes are the codes in which 2 subsequent numbers in binary representation differ by only one digit.
<html>
<body>
<!--StartFragment-->

DECIMAL NUMBER | BINARY NUMBER | 8421 CODE | EXCESS-3
-- | -- | -- | --
0 | 0 | 0000 | 0011
1 | 1 | 0001 | 0100
2 | 10 | 0010 | 0101
3 | 11 | 0011 | 0110
4 | 100 | 0100 | 0111
5 | 101 | 0101 | 1000
6 | 110 | 0110 | 1001
7 | 111 | 0111 | 1010
8 | 1000 | 1000 | 1011
9 | 1001 | 1001 | 1100

<!--EndFragment-->
</body>
</html>









