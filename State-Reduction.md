**Example:**


**State Diagram** 



![redundancy drawio](https://user-images.githubusercontent.com/103250421/225810631-5a19b75c-bfac-4db3-980f-ede613acf8d5.png)







**Step 1:State Assignment**

a=000

b=001

c=010

d=011

e=100

f=101

g=110


**Step 2: Draw the state Table**

![Screenshot (521)](https://user-images.githubusercontent.com/126802143/225680390-85a9253d-3bed-4244-bb79-bf5dfb12a326.png)



**Step 3:Eliminate the state if its next state and output are same**


![Screenshot (524)](https://user-images.githubusercontent.com/126802143/225685313-00291dc3-b470-418e-8b69-6d344e3543c8.png)


From the above table **e=g**,so eliminate g


Now the state table will be reduced to


![Screenshot (526)](https://user-images.githubusercontent.com/126802143/225687990-837ff8ee-089a-42b3-9915-170b82105686.png)

![Screenshot (528)](https://user-images.githubusercontent.com/126802143/225688993-071f4897-263b-4a02-a208-eb17cf55750b.png)


From the above table **d=f** ,So eliminate f


Now the state table will be reduced to

![Screenshot (532)](https://user-images.githubusercontent.com/126802143/225691085-2fc36870-60d1-4a00-9ff6-62a4ac900558.png)


**Step 4:Draw the state diagram after reducing the states**

![redundancy_2 drawio](https://user-images.githubusercontent.com/103250421/225811791-143b56a0-b7d8-4a44-8ccc-b3b2b9683482.png)



**Conclusion:**


From the above diagram as number of states increases number of flip flop also increases, due to which more space is utilized.
To overcome this we can reduce the number of states which reduces the number of flip flops.

