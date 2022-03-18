## Assumptions
1. There are 2 currencies, THB and USD
2. Focus on the delivery system
## Story
1. Main cash center creates a CIT (cash-in-transit) by submitting “Amount in THB”, “Amount in USD”, “Receiver branch ID” to the system and the system will generate a label for CIT which contains “QR code that contains CIT ID”, “Sender address”, and “Receiver address”. Then the balance at the sender center is updated.
2. A truck will receive the CIT and scan the QR code to confirm CIT is “received” by the truck.
3. When the truck arrives at the destination, it will scan the QR code again to confirm the CIT is “delivered”.
4. The destination branch/center will count the amount of money and submit “Amount THB confirmed” and “Amount USD confirmed” to the system. The balance in the destination is updated.
5. A dashboard can display truck location and cash balance at Main cash center.
## System scheme
This is the scheme of the system translated from the assignment prompt (The prompt is confidential to the course provider).
![](https://i.ibb.co/4JCtjTj/IMG-0794.jpg)
[System scheme](https://drive.google.com/file/d/1sCGw5BgGs6mNkxiZZ47gPjTSHl4aemxs/view?usp=sharing)