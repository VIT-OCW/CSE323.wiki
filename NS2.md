
Here the templates are provided that can be used for all **tcl** scripts.

We will introduce basics of how to create event scheduler, create a simple pair of nodes and make communication between the two nodes. Then we will introduce a standard template for all **tcl** scripts with simple examples. 

In this page we are going to introduce the concepts of:

1. Part of introduction to TCP/IP model
2. Where can you write scripts?
3. Basic ns2 programming steps
4. Template
5. Golden rules
6. Simple examples
    1. CBR over UDP
    2. CBR over TCP
    3. FTP over TCP

##Introduction
|                   |                  |
|-------------------|------------------|
| Application Layer | CBR,FTP,telnet.. |
|  Transport layer  |     TCP,UDP      |
|    Network layer  |  	  rtproto      |
|   Data link Layer | Transmission mode:Simplex mode,Duplex mode|
|  Physical layer   |                  |

##TCP/IP Model

Application Layer
               	Applications agents are Telnet, FTP, Rlogin, CBR 

Transport Layer
               The transport uses two protocols, UDP and TCP. UDP which stands for User Datagram Protocol does not guarantee packet delivery and applications which use this must provide their own means of verifying delivery. 
TCP does guarantee delivery of packets to the applications which use it.

Network Layer
              	The network layer is concerned with packet routing and used low level protocols such as ICMP, IP, and IGMP. Here Network protocols are omitted for simple examples

Link Layer
            The link layer is concerned with the actual transmittal of packets as well as IP to Ethernet address translation. Data transfer in two modes i.e. simplex mode and in duplex mode.
All the links are created at data link layer. Network layer next is to data link layer. 


[NS2 tutorial](http://csis.bits-pilani.ac.in/faculty/murali/resources/tutorials/ns2.htm)

