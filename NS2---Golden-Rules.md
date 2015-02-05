**Follow the template tcl like Bible**

 All communication between 2 agents.

 Upper layer to lower layer, we attach agents.
 Same layer in two nodes, we connect agents.
 Agents are tcp, udp, telnet, cbr…etc

**UDP communication**

In UDP communication, data is flows from UDP agent to Null agent.

![Udp Connection](http://csis.bits-pilani.ac.in/faculty/murali/resources/tutorials/images/home.h3.gif)

 #create a UDP agent and attach it to node n0

    set udp0 [new Agent/UDP]
    $ns attach-agent $n0 $udp0

 #create a null agent which act as traffic sink and attach it to node n1

    set null0 [new Agent/Null] 
    $ns attach-agent $n1 $null0

 #connect two agents with each other

    $ns connect $udp0 $null0

**TCP Communication**

In TCP communication, data is flows from TCP agent to TCPsink agent.

![TCP Connection](http://csis.bits-pilani.ac.in/faculty/murali/resources/tutorials/images/home.h4.gif)

 #create Tcp agent and attach it to node no 

    set tcp0 [new Agent/TCP]
    $ns attach-agent $n0 $tcp0

 #create a tcpsink  agent which act as traffic sink and attach it to node n1

    set tcpsink0 [new Agent/TCPSink]
    $ns attach-agent $n1 $tcpsink0

 #connect two agents with each other

    $ns connect $tcp0 $tcpsink0


**Traffic generator**

For actual data to flow, we need traffic generators.They simulate some application traffic.
Simple example using CBR

 #creating CBR agent

    set cbr0 [new Application/Traffic/CBR]

 #Attach the CBR agent to some udp/tcp agent

    $cbr0 attach-agent $udp0 

**Scheduling the events**

Here “at” plays major role.

    $ns at 1.0 “$cbr0 start”
    $ns at 5.0 “finish"

cbr0 will start at a time of 1.0 ms and whole process will stops at 5.0ms.we can also stop each and traffic generator. for example

    $ns at 4.0 ”$cbr0 stop”

Traffic generator cbr0 will stop at 4.0