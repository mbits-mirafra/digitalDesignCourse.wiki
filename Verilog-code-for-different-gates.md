

## NOT gate

![Untitled Diagram](https://user-images.githubusercontent.com/126483491/224614890-d15d8129-b079-460c-adb2-d7d1c1ada67b.jpg)




    module NOT_GATE(output Y, input A);
    not (Y, A);
    endmodule

## AND gate

![and](https://user-images.githubusercontent.com/126483491/223635245-c3f89720-fa9b-4939-a18c-9105aa353fb5.jpg)


    module AND_GATE(output Y, input A, B);
    and(Y, A, B); 
    endmodule


## OR gate

<img src="https://user-images.githubusercontent.com/126483491/223632832-794a3cfb-7614-4966-b562-94d286a47de8.png" width="300" height="100">

    module OR_GATE(output Y, input A, B);
    or(Y, A, B); 
    endmodule

## NAND gate

<img src="https://user-images.githubusercontent.com/126483491/223632828-9a7b7ff0-836d-40a2-88dc-d7b27d3f36ac.jpg" width="300" height="100">

    module NAND_GATE(output Y, input A, B);
    wire Z;
    and(Z, A, B);
    not(Y, Z);
    endmodule

## NOR gate

<img src="https://user-images.githubusercontent.com/126483491/223632830-8d7ee64a-fb12-43c8-b622-abbb35b9ebca.png" width="300" height="100" >

    module NOR_GATE(output Y, input A, B);
    nor(Y, A, B); 
    endmodule

## XOR gate

<img src="https://user-images.githubusercontent.com/126483491/223632836-13876cf3-3980-4bc9-90aa-728d25be58da.png" width="300" height="100">

    module XOR_GATE(output Y, input A, B);
    xor (Y, A, B); 
    endmodule

## XNOR gate

<img src="https://user-images.githubusercontent.com/126483491/223632835-3aa2f294-5e43-4400-83fd-50547c1bb546.png" width="300" height="100">

    module XNOR_GATE(output Y, input A, B);
    xnor(Y, A, B);
    endmodule

