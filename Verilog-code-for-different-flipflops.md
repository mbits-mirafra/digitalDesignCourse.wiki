
## SR flipflop (Gate Level)

<img src="https://user-images.githubusercontent.com/126483491/224623409-d9197783-0d8f-4ef3-9997-38ede294feee.png" height="300" width="500"> 

![image](https://user-images.githubusercontent.com/126483491/225258131-16c36216-dd82-43dd-a6bf-373c3c3c68b1.png)


    module srff(q, qbar, s, r, clk);
    input s,r,clk; 
    output q, qbar;
    wire nand1_out; // output of nand1 
    wire nand2_out; // output of nand2 
    nand (nand1_out,clk,s); 
    nand (nand2_out,clk,r); 
    nand (q,nand1_out,qbar);
    nand (qbar,nand2_out,q);
    endmodule

## D flipflop (Behavioral model)

![d](https://user-images.githubusercontent.com/126483491/223636484-2ecc12b0-4d60-4af4-b838-49ddc191eb99.png)
 ![image](https://user-images.githubusercontent.com/126483491/225259636-be8dd8b9-a355-4fbd-b2f6-9604130ae57a.png)


    module dff(d,clk,q,qbar); 
    input d, clk; 
    output reg q, qbar; 
    always@(posedge clk) 
    begin
    q <= d; 
    qbar <= !d; 
    end 
    endmodule

## JK flipflop (Gate level)

![JK](https://user-images.githubusercontent.com/126483491/223636486-11ab768d-1c3c-464b-9c49-2915ee80b736.jpg)



<img src="https://user-images.githubusercontent.com/126483491/225489582-c330853c-28f3-49d5-b77e-652ee4506cd5.jpg" height="300" width="450">



    module jkff(q,qbar,clk,j,k);
    input j,k,clk;
    output q,qbar;
    wire nand1_out; // output from nand1
    wire nand2_out; // output from nand2
    nand(nand1_out, j,clk,qbar);
    nand(nand2_out, k,clk,q);
    nand(q,qbar,nand1_out);
    nand(qbar,q,nand2_out);
    endmodule

