A Security List is a fundamental cloud networking security feature—most prominently used in OCI—that acts as a virtual firewall for a Virtual Cloud Network (VCN). It controls packet-level traffic entering (ingress) and leaving (egress) instances connected to a subnet

There are terms

1.Source

2.Port

3.Destination

4.Protocol

1.Source:-From where traffic will come. Which source you are allowing to come from

2.Port:-Its like flt no. it means we are giving a specific destination specific where you want to go

eg:- http:-The port no. is 80
     https:- The port no. is 443 (it is not a secure website)

4.Protocol:-It means what are the rules you need to follow,what is the language you can understand.There are three protocol in cloud 

* TCP(Transmission Control Protocol):-It is two way communication means you are recirving the traffic and sending too

* UDP(User Datagram Protocol):- It is one way communication.you can only send the traffic e.g. Netflix

* ICMP(Internet Control Message Protocol):- It is only use to checking the connection.The server is connected or not.It is not reliable in industry

> There are two terms in security list

* Ingress rule :- It means you are allowing traffic from a particular source

* Egress rule :- It means where you want to send the traffic