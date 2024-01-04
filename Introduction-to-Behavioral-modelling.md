# Behavioral Modelling
## **What is Behavioral modelling?**
Behavioral modelling is a way of describing the function of a design as a set of concurrent algorithms in contrast to structural modelling which is a way of describing functions defined using basic components such as inverters, multiplexers, adders, decoders and basic logic gates 

## **Overall structure of Behavioral Modelling**
First let us see how a verilog module looks like:

![components of vhdl](https://user-images.githubusercontent.com/118187955/223634192-37ea7b57-ad5c-445c-8759-7a77d5d76fe0.png)



Let us start with types of assignment statements involved in behavioural modelling.
There are two types of assignment statements. They are:
1. Continuous assignment statement
2. Procedural assignment statement

### 1. Continuous assignment statement:
In Verilog, continuous assignment statements are used to assign a value to a wire or reg continuously, based on the current value of one or more inputs. Continuous assignment statements are always active and continuously update the value of the assigned wire or reg.
<br>**Syntax:**<br>

     assign output = expression;
**Example:**

     wire a, b;
     assign b = a;

In this example, any change in the value of the input wire a will immediately propagate to the output wire b.

### 2. Procedural assignment statement:
Procedural assignments update values of reg, integer, real or time variables. The value placed on a variable will remain unchanged until another procedural assignment updates the variable with a different value. These are unlike continuous assignment statements. These appear only under the always block. 
<br>**Syntax:**<br>

    variable = expression;
Verilog also provides various assignment operators that can be used in procedural assignment statements, such as +=, -= , *=, /=, <<=, >>=, &=, ^=, and |=, to perform arithmetic or bitwise operations and assign the result to a variable.
There are two types of procedural assignment statements:
1. Blocking assignment: A blocking assignment statement is used to assign a value to a variable or    signal. The value is assigned immediately, and the execution of the statement blocks until the assignment is complete.

**Example:**

    a = b + c;

In this example, the value of b + c is assigned to a. The execution of this statement will block until the assignment is complete.

2. Non-blocking assignment: A non-blocking assignment statement is used to schedule an update to a variable or signal. The update occurs at the end of the current time step, allowing other statements to execute before the update takes place.

**Example:**

     a <= b + c;

In this example, the value of b + c is scheduled to be assigned to a at the end of the current time step. Other statements may execute before this assignment takes place. 
Another example to be considered for non blocking statements is swapping of two numbers without a temporary variable.

    a <= b;
    b <= a;

### The primary construct of a behavioral model includes:
### Structured procedural statement
The primary mechanism for modeling the behavior of design are the following statements:

1. Initial statement
2. Always statement

### 1. Initial:
In Verilog, the initial statement is used to initialize the value of one or more variables at the beginning of the simulation. The syntax for the initial statement is as follows:
**Syntax:**

    initial begin 
      // code to initialize variables; 
    end 

 **Example:**
    

    initial begin 
       my_register = 0; 
       my_wire = 1'b1; 
    end

### 2. Always:
In Verilog, the always statement is used to define a procedural block that executes continuously based on the specified sensitivity list. The syntax for the always statement is as follows:
<br> **Syntax:**

     always @ (sensitivity_list) begin
         // code to be executed continuously;
      end

**Example:**
      
      reg [2:0] state;

      always @ (posedge clk) begin
        case (state)
          3'd0: state <= 3'd1;
          3'd1: state <= 3'd2;
          3'd2: state <= 3'd0;
        endcase
      end

An example with sections is given below:

<img height="500" width="700" src="https://user-images.githubusercontent.com/109401667/223632878-fabc612a-75d4-4939-851f-fdab37370553.png">

### Advantages:
1. Flexibility: Behavioral modeling in Verilog is highly flexible, allowing designers to describe complex circuits using higher-level programming 
   constructs. This approach makes it easier to modify and maintain the design, as changes can be made using familiar programming languages.
2. Verification: Behavioral models in Verilog can be simulated using software tools, allowing designers to verify the circuit's behavior before physical 
   implementation. This approach reduces the risk of errors and helps ensure that the circuit meets the desired specifications.
3. Portability: Behavioral models in Verilog are portable, meaning they can be easily reused in different projects or applications. This approach saves 
   time and reduces the need to start from scratch for each new design.

### Disadavantages:
1. Limited accuracy: Behavioral models in Verilog may not always accurately represent the actual physical behavior of the circuit. This is because 
   behavioral modeling focuses on the circuit's overall function rather than its detailed implementation.
2. Incompatibility: Some design tools may not support behavioral modeling in Verilog, which can limit its use in certain environments. This can create 
   compatibility issues when trying to integrate with other tools or systems.





        

