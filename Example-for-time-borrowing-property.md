# Example for time Borrowing property of Latches

Consider three flip flop connected in series. Ideally data is read by first flipflop at first positive edge ,then transferred to second at second edge and same happens for the third.

![A1 drawio (1)](https://user-images.githubusercontent.com/92175857/226186404-9fbe172a-8007-43f5-8bc6-457e7ad6c39e.png)

If combinational logic A has more delay than 10 units say 12 units , then flip flop 2 cannot read the data at the second positive edge which occurs at 10 units, and the data will read at third positive edge. To prevent this second flip flop is replaced by latch.

![A2 drawio (1)](https://user-images.githubusercontent.com/92175857/226186628-825a9699-6999-40ae-976d-31e247e98394.png)

Since Latch is level sensitive, Latch will remain active for entire positive level that is from 10-15 units, because of this the path from flip flop to latch takes 12 units, But this time is reduced from time taken by latch to flip flop path, that is while this path would have 10 units now left with 8 units. since path ending with latch is borrowing time from next path this is called time borrowing property. 

