The SR Flip-Flop is a sequential device with 3 inputs (S, R, CLK (clock signal)) and 2 outputs (Q and Q’). S and R are control inputs. 

PR and CLR  or SET and RST are asynchronous inputs - that is the output responds to these input immediately. They are active low inputs. 

    SET sets the output to 1 and RST resets the output to 0.
    Both SET and RST cannot be low at the same time - the output is undefined.

### Circuit diagram:

![image](https://user-images.githubusercontent.com/73732585/230117765-01574d37-083a-4629-ae82-8a45fb0357d0.png)


### Truth table:

![SR ASYNC TRUTH drawio](https://user-images.githubusercontent.com/73732585/230121556-01491594-4e6d-49de-92de-972ccbc844ed.png)


**TIMING DIAGRAM:**