## Commutative Law
This law states that no matter in which order we use the variables. It means that the order of variables doesn't matter. In Boolean algebra, the OR and the addition operations are similar. In the below diagram, the OR gate display that the order of the input variables does not matter at all.
For two variables, the commutative law of addition and multiplication is written as:

![commutative drawio](https://user-images.githubusercontent.com/102989131/223385647-b069bae8-24ed-4302-a722-e27ebc29ae56.png)


<img src="https://user-images.githubusercontent.com/102989131/223387079-cfb3daa6-217f-482c-8753-1470c119a1f3.jpg" width="600" height="200">
<img src="https://user-images.githubusercontent.com/102989131/223387090-e8471d3e-486d-463b-b3dc-af41b2c5d660.jpg" width="600" height="200">

## Associative Law
The position of parenthesis does not matter. The basic idea of this law is that which set of variables you resolve first is not a matter of fact.
For three variables, the associative law of addition and multiplication is written as:

![Associative drawio](https://user-images.githubusercontent.com/102989131/223390634-181d6924-23bf-49d6-a311-74edfa0b8b97.png)

<img src="https://user-images.githubusercontent.com/102989131/223391551-6a6cde23-ed2a-4329-8325-00de1f7101ce.jpg" width="600" height="200"> 
<img src="https://user-images.githubusercontent.com/102989131/223391560-a24f9414-937f-417e-aefe-c8ffbea2c44c.jpg" width="600" height="200">

## Distributive Law
According to this law, if we perform the OR operation of two or more variables and then perform the AND operation of the result with a single variable, then the result will be similar to performing the AND operation of that single variable with each two or more variable and then perform the OR operation of that product. This law explains the process of factoring.
For three variables, the distributive law is written as:

![Distributive drawio](https://user-images.githubusercontent.com/102989131/223393107-f62306db-07d5-4ddf-8033-c0c4f754b75e.png)

<img src="https://user-images.githubusercontent.com/102989131/223393691-2f41c02e-e0cf-4831-b1c5-4cb1afc5c00f.jpg" width="600" height="200"> 



## Idempotence Law
Boolean logic has idempotence within both AND and OR gates. A logical AND gate with two inputs A will also have an output of A. (1 AND 1 = 1, 0 AND 0 = 0). An OR gate has idempotence because 0 OR 0 = 0, and 1 OR 1 = 1.

![Idempotence drawio](https://user-images.githubusercontent.com/102989131/223398176-4336542d-708e-41df-bd66-917f5e7081c1.png)


## Redundance Law
Redundancy laws are as follows:

          i) A+ĀB = A+B

         ii) A*(Ā+B) = AB

**Proof:**

          i) A+ĀB = (A+Ā)(A+B) [since A+BC = (A+B)(A+C){Distributive law}]
                  = 1 * (A + B) [since A + Ā = 1{Complement}]
                  = A + B

          ii) A*(Ā + B) = A.Ā+AB
                        = 0+AB [since AĀ =0{Complement}]
                        = AB

### Applications of these rules

**Minimization of logic gates:** By simplifying the logical expressions, it is possible to minimize the number of logic gates required to implement a circuit. This can be important in timing analysis, as reducing the number of gates can reduce the circuit's propagation delay and improve its timing performance.

In distributive property, we can observe that it can be implemented using 2 gates and also using 3 gates. The use comes when in a complex circuitry consisting of different blocks, to match the speed of data transfer of one block to another block (suppose for arithmetic operation to avoid delay). Circuitry consisting of more number of gates contributes to more delay, and reducing number of gates used makes circuit faster.

## **What is De-Morgan's Law?**

It describes the relationship between logical operators such as AND and OR, and their negations (NOT).

De Morgan's theorem can be expressed in two equivalent forms:

          i) (A.B)' =  A'+ B'

         ii) (A+B)' = A'.B'

Proof: 

|*A*|*B*|*A'*|*B'*|*A+B*|*A.B*|*(A+B)'*|*A'.B'*|*(A.B)'*|*A'+B'*|                      
|:----|:----|:--------|:---|:---|:---|:---|:---|:---|:---
 0|0|1|1|0|0|1|1|1|1
 0|1|1|0|1|0|0|0|1|1
 1|0|0|1|1|0|0|0|1|1
 1|1|0|0|1|1|0|0|0|0



### Logic simplification steps

* Apply De Morgan’s theorems
* Expanding out parenthesis
* Find the common factors

Example: 1.

 <img src="https://user-images.githubusercontent.com/126846557/223338768-7570b183-0ccb-4aee-97c4-6a6182463574.gif" width="800" height="400">
        
Example: 2.

 
<img src=" https://user-images.githubusercontent.com/126846557/225275046-e4e9a186-b8c4-470e-ba98-81fa9abc1bdf.jpg" width="800" height="400">


Example: 3.

<img src=" https://user-images.githubusercontent.com/102989131/223784081-245e04ac-149f-4036-bcd0-60f4711c6f84.jpg" width="800" height="400">




## **Applications of De Morgan's Law**

   * By using, this law equations can be constructed using only the NAND (AND negated) or NOR (OR negated) gates. This results in cheaper hardware.

   * This law helps to simplify logical expressions written in codes thereby, reducing the number of lines.

## **Limitations:**

   * Limited to Boolean algebra: It cannot be applied to other mathematical systems, such as fuzzy logic or multi-valued logic.

   * Not applicable to all expressions: It cannot be used to simplify expressions involving implication, equivalence, or quantifiers.

## **Consensus Theorem:**

1)Three variables must present in the expression.

2)Here A, B and C are used as variables.

3)Each variables is repeated twice.

4)One variable must present in complemented form.

Consider this example

            AB + A'C + BC = AB + A'C

The consensus or resolvent of the terms AB and A’C is BC. It is the conjunction of all the unique literals of the terms, excluding the literal that appears unnegated in one term and negated in the other.
 
          Proof for the theorem:

          Consider the same example as the above that is AB + A'C + BC = AB + A'C
          According to the theorem BC is the term that is eliminated So
          First Consider the LHS 

          AB + A'C + BC = AB + A'C + BC.1         (Multiply 1 to the term which will be eliminated)
                        = AB + A'C + BC(A+A')     (From Complement Rule we can write 1 as A+A')
                        =AB + A'C + ABC +A'BC     
                        =AB(1+C) + A'C(1+B)       
                        =AB+A'C
                         =RHS

              LHS=RHS

             Hence Proved.


