## BCD Adder
BCD adder is a combinational circuit which adds two decimal numbers. The BCD-Adder accepts the binary-coded form of decimal numbers. The Decimal-Adder requires a minimum of nine inputs and five outputs.

The BCD-Adder is used in the computers and the calculators that perform arithmetic operation directly in the decimal number system. 

An advantage of the Binary Coded Decimal system is each decimal digit is denoted by a group of 4 binary digits and that it allows easy conversion between decimal a base-10 system and binary a base-2 system. A disadvantage is BCD code does not used all the states between binary 1010 for the decimal 10 and binary 1111 for the decimal 15. 

Example: 526 in BCD is written as 

![image](https://user-images.githubusercontent.com/108714280/223352304-63449632-3d0b-4964-a381-bddc442b754f.png)

### When sum is less than or equal to 9 

![image](https://user-images.githubusercontent.com/108714280/223352532-7892c9b6-6570-4b42-8854-3dbe9568b9be.png)

### When sum is greater than 9 

![image](https://user-images.githubusercontent.com/108714280/223352708-a29b6192-988d-4358-8cf8-ab3cfea39837.png)

It can be set right by inserting 0110 to the binary sum. This can make an output carry necessarily for the next pair of significant numbers.

![image](https://user-images.githubusercontent.com/108714280/223353265-dd01699f-88f9-4914-b009-9ef821506a55.png)

### When sum is less than  or equals to 9 with carry 1 

![image](https://user-images.githubusercontent.com/108714280/223353509-00443cd8-8375-40ce-8894-b56a490e620b.png)

It can be corrected by adding 0110

![image](https://user-images.githubusercontent.com/108714280/223353919-4dca3285-4732-4fe7-9d48-864e44c2d4bb.png)


### BCD truth table:

![image](https://user-images.githubusercontent.com/108714280/223354288-40725113-9a41-4fdb-a4d9-2505b039a2d9.png)

### Implementing the BCD adder
* 4-bit binary adder for initial addition
* Logic circuit to detect sum greater than 9 and
* One more 4-bit adder to add 0110 in the sum if sum is greater than 9 or carry is 1.

### The logic circuit to determine whether the sum is greater than 9

![image](https://user-images.githubusercontent.com/108714280/223354634-0add6dfe-c1c0-41f7-ac86-65d35e551cd1.png)

k-map 

![image](https://user-images.githubusercontent.com/108714280/223354799-29203ce4-7b11-4e6f-a5a9-cffb68c5676b.png)

Logic equation 

![image](https://user-images.githubusercontent.com/108714280/223354887-38fcd906-e235-4743-9649-aea911c12d09.png)

### The block diagram of BCD adder 

![image](https://user-images.githubusercontent.com/108714280/223355075-ba7177d5-79cf-41df-bec1-11c3bce3ce09.png)











