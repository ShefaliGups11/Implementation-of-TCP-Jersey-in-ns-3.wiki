## **Pseudocode of the ABE(available bandwidth Estimation) algorithm.**



**Initialization:**

   ABE=0

   Tprev=0

   Tlast=0

(1) **ABE()**

(2) **{**

(3)        TW = RTT * K

(4)        Delta = now - Tprev

(5)        Tprev = now

(6)  **if**  (now - Tlast) >= RTT

(7)     ABE = (TW * ABE + L ) / ( Delta + TW)

(8)  **end if**

(9) **return ABE**

(11) **}**
***


## **Pseudocode of TCP-Jersey’s sender receiving procedure**

(1) **Recv()**

(2) {
 
(3)    ABE()

(4)   **if** ACK and CW = 0

(5)       SS () or CA ()

(6)  **end if**

(7)  **if** ACK and CW = 1

(8)       rate_control ()

(9)       SS()  or  CA ()

(10)   **end if**

(11) **if** nDUPACK and CW = 1

(12)     rate_control ()

(13)     explicit_retransmit ()

(14)     fast_recovery ()

(15)  **end if**

(16) **if** nDUPACK and CW = 0

(17)      explicit_retransmit ()

(18)      fast_recovery ()

(19)  **end if**

(20) }

***


TCP-Jersey adopts SS, CA, and fast recovery from Reno but replaces Reno’s fast retransmit with explicit retransmit and introduces the rate control procedure. The only difference between Reno’s fast retransmit procedure and Jersey’s explicit retransmit procedure is that unlike Reno’s retransmit procedure that halves the current congestion window before starting the retransmission, explicit retransmit keeps the current congestion window(cwnd). It leaves the adjustment of the congestion window to the rate control procedure. The operation of the rate control procedure is
to ssthresh to ownd,the optimum congestion window size computed using below equation and and sets the ssthresh to be the same as ownd if the connection is in the CA phase.

                                 ownd = RTT * ABE / seg_size
***


### **Congestion Warning(CW)**
The router shall mark all the packets when the average queue length exceeds a threshold (thresh).

