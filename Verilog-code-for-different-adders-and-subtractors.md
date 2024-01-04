
## Half adder (Data flow model)

![Half_Adder](https://user-images.githubusercontent.com/126483491/223635584-66f92ed1-4cc6-4706-b044-1b00fd1314e9.jpg)

    module Half_adder(output SUM, Carry, input A, B);
    assign SUM = A ^ B;
    assign Carry = A & B;
    endmodule

## Full adder (Behavioral model)

![full ad](https://user-images.githubusercontent.com/126483491/223635576-64c40bfd-7cb4-4c5c-b07c-d5ec75918e42.png)
![image](https://user-images.githubusercontent.com/126483491/225274463-04ce5b4c-96bf-4a3d-9a98-3a5030107695.png)


    `timescale 1ns / 1ps
     module full_adder( A, B, Cin, S, Cout);
     input wire A, B, Cin;
     output reg S, Cout;
     always @(A or B or Cin)
     begin
     if(A==0 && B==0 && Cin==0)
     begin
     S=0;
     Cout=0;
     end

     else if(A==0 && B==0 && Cin==1)
     begin
     S=1;
     Cout=0;
     end

     else if(A==0 && B==1 && Cin==0)
     begin
     S=1;
     Cout=0;
     end

     else if(A==0 && B==1 && Cin==1)
     begin
     S=0;
     Cout=1;
     end

     else if(A==1 && B==0 && Cin==0)
     begin
     S=1;
     Cout=0;
     end

     else if(A==1 && B==0 && Cin==1)
     begin
     S=0;
     Cout=1;
     end

     else if(A==1 && B==1 && Cin==0)
     begin
     S=0;
     Cout=1;
     end

     else if(A==1 && B==1 && Cin==1)
     begin
     S=1;
     Cout=1;
     end

     end

     endmodule

## Half subtractor (Data flow model)

![image](https://user-images.githubusercontent.com/126483491/225275287-53c59a9a-08d3-49ba-8523-4281a867c982.png)

     module Half_Subtractor(output D, B, input A, B);
     assign D = A ^ B;
     assign B = ~A & B;
     endmodule

## Full subtractor (Data flow model)

![image](https://user-images.githubusercontent.com/126483491/225283146-080839c2-429f-43dc-8d27-5756d84383ec.png)
     
     module Full_Subtractor(output D, B, input A, B, C);
     assign D = A ^ B ^ C;
     assign B = ~A & B | B & C | C & ~A;
     endmodule
