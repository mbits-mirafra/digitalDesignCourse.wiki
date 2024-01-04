

## 2:1 multiplexer (Data flow model)

![image](https://user-images.githubusercontent.com/126483491/225265869-3be06293-47dc-43ea-aee2-cb9978cd6819.png) 
![image](https://user-images.githubusercontent.com/126483491/225266010-3c3386ca-177a-4c38-90e1-adb433c017a3.png)



    module m2_1(I0, I1, S, Y);
    output Y;
    input I0, I1, S;
    assign Y=(S)?I1:I0;
    endmodule


## 4:1 multiplexer (Data flow model)

![image](https://user-images.githubusercontent.com/126483491/225266304-57718033-95ef-4b71-b9c4-6061f9b60a8f.png)
![image](https://user-images.githubusercontent.com/126483491/225266380-b01da7c3-9e06-4eb0-a072-d0a827a26355.png)



    module m4_1 ( input I0,input I1, input I2, input I3, input S0, S1,output Y); 
    assign Y = S1 ? (S0 ? I3 : I2) : (S0 ? I1 : I0); 
    endmodule

## 8:1 multiplexer (Data flow model)

![image](https://user-images.githubusercontent.com/126483491/225267942-ca32de9a-54d3-4cef-85d1-86236b7d1645.png)
![image](https://user-images.githubusercontent.com/126483491/225268030-f82f625f-cf3d-4eb3-82a8-56e351d0caa8.png)



    module m8_1(output Y, input D0, D1, D2, D3, D4, D5, D6, D7, S0, S1, S2);
    assign S1bar=~S1;
    assign S0bar=~S0;
    assign S2bar=~S2;
    assign Y = (D0 & S2bar & S1bar & S0bar) | (D1 & S2 & S1bar & S0bar) | (D2 & S2bar & S1 & S0bar) | (D3 & S2 & S1 & S0bar) | (D4 & S2bar & S1bar & S0) | (D5 & S2 & S1bar & S0) | (D6 & S2bar & S1 & S0) | (D7 & S2 & S1 & S0);
    endmodule