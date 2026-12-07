# Graduate-Researcher-Master-Thesis

**Emulation of a Spot Market for Interdomain Connectivity Using Kathará.**


Emulated a distributed network topology comprising multiple Autonomous Systems (ASes), representing ISPs and transit providers, interconnected through Internet Exchange Points (IXPs) and cloud environments, using [Kathará](https://github.com/KatharaFramework/Kathara), a container-based network emulation platform.

Designed and configured OSPF for intra-domain routing and BGP for inter-domain routing to enable communication across multiple autonomous networks.

Investigated and emulated the proposed Economic Software-Defined Exchange (ESDX) architecture, exploring its role as a trusted intermediary connecting network packet forwarding services with monetary payment flows.

Explored the technical feasibility of a spot market for interdomain connectivity, allowing transit providers to offer excess network capacity on a best-effort basis.

Analyzed technical and economic requirements, evaluated network behaviour, and investigated potential failure scenarios, including cascading route failures, market imbalances, and unfair competition among transit providers.


**Advertisement Propagation Topology**

This topology represents a network designed with nine autonomous systems (AS), from AS10 to AS90. AS10 and AS70 indicate access networks A and B. AS20, AS40, AS60 and AS90 are internet exchange points (IXPs) marked with the letters W, X, Y and Z, respectively. AS30, AS50 and AS80 are transit networks tagged with the letters ‘α’, ‘β’, and ‘γ’.

![Advertisement Propagation Topology](https://github.com/user-attachments/assets/fec06f55-818e-4607-b122-422fc3059424)

**Implementation**

The implementation was carried out using the commands and instructions included in the documentation:

[Kubernetes](https://kubernetes.io/)

[Docker Hub](https://hub.docker.com/u/kathara)

[kathara Commands](https://www.kathara.org/man-pages/kathara.1.html)

[Quagga](https://www.nongnu.org/quagga/docs/quagga.html)

[IP Subnet Calculator](https://www.calculator.net/ip-subnet-calculator.html)



**Evaluation**

**Scenario 5 - Emulation using BGP MED Attribute with ISP Failure on AS80**

This figure shows the broken of primary and backup links between AS80 and AS90. In addition to the best paths between A and B according to the choice of BGP. The red path indicates the best path from A to B. In contrast, both green and blue are available paths from B to A, where red indicates the best path.

![scenario 5](https://github.com/user-attachments/assets/7a83e52e-8ee8-4bff-ad2c-5d9e603e1150)


<img width="987" height="386" alt="ccc" src="https://github.com/user-attachments/assets/482fce65-9708-4b5d-a915-498d6aa393da" />




