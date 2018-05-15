
# Sea-freight Automation Framework (SAF)


Table of Contents
=================

   * [Sea-freight Automation Framework (SAF)](#sea-freight-automation-framework-saf)
   * [Table of Contents](#table-of-contents)
      * [1. Introduction](#1-introduction)
      * [2.  Concept of Engagement](#2--concept-of-engagement)
         * [Definition of Engagement](#definition-of-engagement)
         * [Engagement Types](#engagement-types)
         * [Catalog Of Engagements](#catalog-of-engagements)
      * [3.Engagement Chain Pattern](#3engagement-chain-pattern)
         * [Engagement  Chain](#engagement--chain)
         * [Manager and Actor Services Responsibilities](#manager-and-actor-services-responsibilities)
            * [Service Discovery](#service-discovery)
            * [Creation of the Engagement Process](#creation-of-the-engagement-process)
            * [Performing Tasks on Behalf of the Actors](#performing-tasks-on-behalf-of-the-actors)
            * [Engagement Data Objects](#engagement-data-objects)
            * [Engagement Process Ledger](#engagement-process-ledger)
            * [Facade Pattern](#facade-pattern)
            * [Controlling Message Queue](#controlling-message-queue)
            * [Handling Delays](#handling-delays)
            * [Inter-Chain Communication](#inter-chain-communication)
            * [Payment Processing](#payment-processing)
      * [4. SAF APIs](#4-saf-apis)
         * [Service API](#service-api)
         * [Message  Definition](#message--definition)
         * [gRPC Protocol](#grpc-protocol)
      * [5. Implementation](#5-implementation)
         * [Scenario 1. Microservices](#scenario-1-microservices)
         * [Scenario 2. Blockchains](#scenario-2-blockchains)
         * [Scenario 3. Hybrid of Microservices &amp; Blockchains](#scenario-3-hybrid-of-microservices--blockchains)
      * [6. Conclusions](#6-conclusions)
      * [7.Further Reading](#7further-reading)

	  
## 1. Introduction

The current supply chain operations and information technology paradigm can be characterized as follows:


*   _Human Control Supply Chain Processes and Manual User Tasks_

Processes automation used in an individual Operating System does not span outside of the operating systems to  automate processes with multiple supply chain participants._ _Existing supply chain business processes require execution of manual repetitive user tasks related to commencing, execution and closure of various shipping contracts and agreements. It includes phone calls, emails, entering data in various WEB forms, filing documents, recording execution of the contracts, tracking cargo, etc


*   _Large Monolithic Platforms_

Most IT platforms that are used in the industry are large, hard-to-change monolithic systems, which limit the ability for dynamic adaptation to new technologies and business conditions. 

This assessment is applicable to Operating Systems, which support an internal operation of the organizations taking part in the supply chain and provide web access to clients: Exporter Shipping Platforms, Customs Single Window Systems, Shipping Line Operating Platforms, Rail Operating Platforms, Marine Terminal Operating System (TOS), Trucking Company Platforms, Port Management Information System, etc.

It also applies to Integration Platforms, which support integration amongst operating systems and individual web clients: Commercial Cloudbase Integration Platforms [1][2], Port Community Systems (PCS), e-Payment Gateway Platforms, etc


*   _Process "Silos"_

Business processes are executed in "process silos".  For instances, Customs Declaration Process is executed in the  "silo" of  Exporter Shipping Platform and Customs Single Window, export booking process is executed in the "silo" of Shipping Line or Commercial Export Booking Platform,  Vessel Booking process  is executed in silo of PCS, vehicle booking and delivery order processes  are  executed in silo of TOS,  etc.

 As a result,  processes are not sharing data, there is no clear data visibility for the entire supply chain and  participants often are obliged to re-enter data.


*   _Incommensurable  User Interfaces_

During a typical work day,  a user performing repetitive tasks will often use multiple dissimilar online services, provided by various  operating and integration platforms. For instance, the user interface  for "export cargo booking by shipping line" is often different for each TOS.



*   _No Industry-Wide APIs and Communication Protocols_

There exist no standard APIs in the industry. Operating and Integration systems of  the same type often don't have the same integration capabilities. Various formats of messages such as: EDI, XML, comma-separated values files, Excel, etc. require specialized parsing software.

In addition, further complexity is that multiple application level communication protocols are used in the industry: FTP, Email, WEB Services, etc.

These factors combined  result in: 



*   A  low Level of automation
*   High software initial and maintenance cost
*   Additional cost for small  volume  exporters and importers forced to procure services of  intermediaries: customs brokers,  freight forwarders, etc. 
*   Additional cost for stakeholders for usage  of  commercial integration platforms

Sea-freight Automation Framework (SAF)  is an "open source" initiative to introduce  "automation framework" - a set of APIs for  supply chain operation and communications. Its objective is to unify and further automate business  processes (see Table.1).:


<table>
  <tr>
   <td><strong>Current Paradigm</strong>
   </td>
   <td><strong>SAF</strong>
   </td>
  </tr>
  <tr>
   <td>Human Control Supply Chain Processes and Manual User Tasks
   </td>
   <td>Machine Control Supply Chain with process flow automation spanning over all  supply chain participants with less dependency on human availability and efficiency. 
   </td>
  </tr>
  <tr>
   <td>Large  Monolithic Platforms
   </td>
   <td>Individual  well defined granular services, integrated, when required,  with traditional Operating Systems.
   </td>
  </tr>
  <tr>
   <td><em>Process "Silos"</em>
   </td>
   <td>Full integration between processes
   </td>
  </tr>
  <tr>
   <td>
Incommensurable User Interfaces for online services
   </td>
   <td>Unified  user interfaces for all online services
   </td>
  </tr>
  <tr>
   <td>No Industry-Wide Standard APIs 
   </td>
   <td>Standard engagement services APIs: message data structures and services definitions written using Interface Description Language (IDL).
   </td>
  </tr>
  <tr>
   <td>No Industry-Wide Standard Communication Protocol 
   </td>
   <td>gRPC Protocol - modern, cross-platform, open source remote procedure call  protocol (initially developed at <a href="https://en.wikipedia.org/wiki/Google">Google</a> )
   </td>
  </tr>
  <tr>
   <td colspan="2" >
   </td>
  </tr>
</table>


**Table 1. Paradigm Shift**


## 2.  Concept of Engagement


### Definition of Engagement

SAF engagement concept derives from the concept of "smart contracts" used in 'blockchains". As defined by Nick Szabo [3] : "Smart contract: A set of promises, including protocols within  which the parties perform on the other promises. The protocols are usually implemented with programs on a computer network, or in other forms of digital electronics, thus these contracts are "smarter" than their paper-based ancestors. No use of artificial intelligence is implied."

Engagement is simply a set of promises  by actors in shipping  processes  to handle a particular asset: a shipping container, conventional (general cargo) consignment, export declaration, marine vessel.  Realization  of the promises leads to achieving  a certain target milestone event such as "export declaration is accepted", "container arrived"  (at  marine container terminal) , "vessel departed". In this content the term "engagement" will also be used to describe process of fulfilling the promises and achieving the target milestone.

Actor is a person, company or government agency , which performs a particular "business role" in shipping processes e.g.:  "Shipper", "Shipping Line", "Consignee", "Marine Terminal Operator",  "Empty Depot Operator", "Weighing Station Operator", "Customs", "Trucking Company", etc. The definition extends to companies performing  as an agent on behalf of  its clients: customs brokers, freight forwarders, etc

SAF  presumes that all physical shipping tasks such as: container stuffing, road transportation, and vessel discharge as well as all non-physical tasks such as preparation of the contracts and documents, data input, data exchange, payment processing are performed to fulfill a certain promise (or commitment) pledged by an actor.

Promises are identified in the formal contracts such as "contract of carriage" , "terminal services contract" or in less formal contracts such as "vehicle  booking", an appointment provided to a trucking company by a marine terminal. Most contracts in the container shipping are backed up by Governing Regulations: country laws, directives by International Maritime Organizations, etc.  


### Engagement Types

SAF identifies types of repetitive sea freight engagements requiring communication between actors: Customs Export Declaration (CE) , Container Carriage (CC),  Trucking Transport (TT), Customs Import Declaration (CI), etc. 

**Example: Customs Export Declaration  (CE)**

Target milestone for the engagement :  "export declaration approved by Customs". Actors are Exporter, country Customs service and Shipper. Promises of the actors in this engagement types must be in compliance with country customs regulations and should follow rules for particular cargo type and country of destination. In general terms, exporters provides export declaration and additional documents required, customs evaluate the declaration then accept or refuse the export. If declaration is accepted, it gets communicated to shipper.

**Example: Container Carriage (CC)**

*Target Milestone*

The engagement is applicable to Full container load (FCL) shipping, which is  a "door to door" sea-freight concept. Containers are sealed at the origin and opened at the destination. Therefore the target milestone for this engagement  is a  "full container arrived at the destination". 

*Actors*

Main actors in the engagement are shipper, shipping line, trucking company, rail (if applicable) and consignee. 

*Promises*

The actor promises are stated in the terms of conditions of the "contract of carriage" governed by Bill Of Lading (BOL).

There exist a  number of types of BOLs: Port-To-Port Transport  (PTP),  Multimodal Transport (MMT), etc.  For "Port-To-Port" BOL Shipping Line(Carrier) undertakes carriage from the Terminal of Loading to the Terminal of Discharge. 

For this BOL type, standard shipper's promises are as follows:

*   Transport empty container from empty depot to exporter premises
*   Load cargo inside container
*   Provide verified gross container weight to shipping line and export marine terminal
*   Transport container to export marine terminal
*   Send shipping instruction to shipping line

However to achieve the engagement target milestone additional actors are required: Empty Depot Operator, Weighing Station Operator and Marine Terminal Operator. The following table contains some of their promises:


<table>
  <tr>
   <td><strong>Actor</strong>
   </td>
   <td><strong>Promise</strong>
   </td>
   <td><strong>Contract</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="2" >Empty Depot Operator
   </td>
   <td>Release Empty Container
   </td>
   <td>Empty Depot Service Contract with Shipping Line
   </td>
  </tr>
  <tr>
   <td>Send Empty Container Release Notification to Shipping Line
   </td>
   <td>Empty Depot Service Contract with Shipping Line
   </td>
  </tr>
  <tr>
   <td rowspan="2" >Terminal of Loading
   </td>
   <td>Accept Export Container
   </td>
   <td>Stevedoring and Terminal Services Agreement
   </td>
  </tr>
  <tr>
   <td>Send  "Container Received" Notification to Shipping Line and Shipper
   </td>
   <td>Stevedoring and Terminal Services Agreement
   </td>
  </tr>
  
  <tr>
   <td rowspan="2" >Terminal of Unloading
   </td>
   <td>Discharge of containers from vessel to dock
   </td>
   <td>Stevedoring and Terminal Services Agreement
   </td>
  </tr>
  <tr>
   <td>Send Discharge Confirmation Messages to Shipping Line
   </td>
   <td>Stevedoring and Terminal Services Agreement
   </td>
  </tr>
 
</table>

**Table 2. CC Engagement Promises**

### Catalog Of Engagements

SAF identifies  catalog of  the  engagements required for  the sea-freight operations. Each item in the catalog is attributed by code, engagement type and participating actors  (see Table 3.)


<table>
  <tr>
   <td>
   </td>
   <td><strong>Exporter</strong>
   </td>
   <td><strong>Shipper</strong>
   </td>
   <td><strong>Customs</strong>
   </td>
   <td><strong>Shipping <br> Line</strong>
   </td>
   <td><strong>Consignee</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Customs Export <br> Declaration
   </td>
   <td>CE-EXP
   </td>
   <td>CE-SHP
   </td>
   <td>CE-CUS
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><strong>Customs Import <br> Declaration</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>CI-CUS
   </td>
   <td>
   </td>
   <td>CI-CON
   </td>
  </tr>
  <tr>
   <td><strong>Customs<br>Vessel Declaration
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>CV-SLN
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><strong>Container<br> Carriage</strong>
   </td>
   <td>
   </td>
   <td>CC-SHP
   </td>
   <td>
   </td>
   <td>CC-SLN
   </td>
   <td>CC-CON
   </td>
  </tr>
  <tr>
   <td><strong>Road <br>Transport</strong>
   </td>
   <td>
   </td>
   <td>RD-SHP
   </td>
   <td>
   </td>
   <td>RD-SLN
   </td>
   <td>RD-CON
   </td>
  </tr>
  <tr>
   <td><strong>Rail <br>Transport</strong>
   </td>
   <td>
   </td>
   <td>RL-SHP
   </td>
   <td>
   </td>
   <td>RL-SLN
   </td>
   <td>RL-CON
   </td>
  </tr>
  <tr>
   <td><strong>Gross Mass <br>Verification</strong>
   </td>
   <td>
   </td>
   <td>VM-SHP
   </td>
   <td>
   </td>
   <td>VM-SLN
   </td>
   <td>
   </td>
  </tr>
  <tr></strong>
   <td><strong>Vessel <br>Call</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>VC-CUS
   </td>
   <td>VC-SLN
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><strong>Stevedoring <br>Services</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>ST-CUS
   </td>
   <td>ST-SLN
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><strong>Terminal <br>Services</strong>
   </td>
   <td>
   </td>
   <td>TS-SHP
   </td>
   <td>TS-CUS
   </td>
   <td>TS-SLN
   </td>
   <td>TS-CON
   </td>
  </tr>
</table>

&nbsp;&nbsp;&nbsp;

<table>
  <tr>
   <td>
   </td>
   <td><strong>Weighing<br>Station</strong>
   </td>
   <td><strong>Empty <br>Depot</strong>
   </td>
   <td><strong>Trucking <br>Company</strong>
   </td>
   <td><strong>Rail<br>Carrier</strong>
   </td>
   <td><strong>Port</strong>
   </td>
   <td><strong>Terminal</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Customs Export<br> Declaration</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><strong>Customs Import<br> Declaration</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><strong>Customs
Vessel <br>Declaration</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>CV-POR
   </td>
   <td>CV-TRL
   </td>
  </tr>
  <tr>
   <td><strong>Container<br> Carriage</strong>
   </td>
   <td>
   </td>
   <td>CC-EMD
   </td>
   <td>CC-TRC
   </td>
   <td>CC-RLC
   </td>
   <td>
   </td>
   <td>CC-TRL
   </td>
  </tr>
  <tr>
   <td><strong>Road<br> Transport</strong>
   </td>
   <td>
   </td>
   <td>RD-EMD
   </td>
   <td>RD-TRC
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>RD-TRL
   </td>
  </tr>
  <tr>
   <td><strong>Rail <br>Transport</strong>
   </td>
   <td>
   </td>
   <td>RL-EMD
   </td>
   <td>
   </td>
   <td>RL-RLC
   </td>
   <td>
   </td>
   <td>RL-TRL
   </td>
  </tr>
  <tr>
   <td><strong>Gross Mass<br> Verification</strong>
   </td>
   <td>VM-WST
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>VM-TRL
   </td>
  </tr>
  <tr>
   <td><strong>Vessel <br>Call</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>VC-POR
   </td>
   <td>VC-TRL
   </td>
  </tr>
  <tr>
   <td><strong>Stevedoring <br>Services</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>ST-TRL
   </td>
  </tr>
  <tr>
   <td><strong>Terminal <br>Services</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>TS-TRL
   </td>
  </tr>
</table>

**Table 3. SAF Engagement Catalog**


![](https://github.com/saf-project/wiki/blob/master/images/catalog.png)

**Table 3. SAF Engagement Catalog**

## 3.Engagement Chain Pattern

### Engagement  Chain

Service is autonomous application, which performs one well defined function and is available on the Internet.

Manager service - fully automated application (no user tasks) which tracks and controls execution of the engagement processes. For example,  CC Manager-an application controlling Container Carriage (CC)  engagement. 

Actor service- semi-automated application (some user tasks). The application support human machine interface and automate execution of an engagement processes on behalf of an actor. For example, CC-SHP - an application participating in CC engagement on behalf of a shipper. Table 3 contains all actor services defined by SAF.

Engagement  chain is a temporary group of  services participating in an engagement process. It consists of one manager service and multiple actor services (one per actor).  Chain is established dynamically every time new engagement process is created. The chain  becomes depreciated whenever the engagement process terminates.


![](https://github.com/saf-project/wiki/blob/master/images/wp_1.png)


**Example. Customs Export Declaration  Chain (CE).**

CE Chain consist of  an  CE Manager  and three actor services: CE Exporter (CE-EXP), CE Shipper (CE-SHP) and CE Customs (CE-CUS) services.

**Example. Contract of Carriage Chain (CC)**

The chain consist of  a manager service CC Manager and  services for the actors  in the engagement: CC Shipper (CC-SHP),CC Shipping Line (CC-SLN), CC Consignee (CC-CON), CC Empty Depot (CC-EMD), etc

### Manager and Actor Services Responsibilities

#### Service Discovery

SAF network of  independent services should  be in constant evolution: services will startup and shutdown, and the service network location (IP address and port) will be  changing due to  upgrades.  However SAF services  will be able to find each other and form engagement chains.

To accomplish this, SAF needs a centralized service registry (SAF SR) - a database containing the network location of active services. A service instance will register its network location and refresh its registration periodically.  Registration is removed by either delete request or by instance registration timing out.

#### Creation of the Engagement Process

Manager service records the creation of the engagement process and assigns a unique process  identifier. This  ID is used in all further communications between actors and manager services. The process is created when parties agree to cooperate to execute the engagement. For instance, COC Manager creates COC engagement process after receiving booking  confirmation message from COC Shopping Line.

#### Performing Tasks on Behalf of the Actors

The engagement manager and actor services perform automatic tasks on behalf of the participating actors. It replaces 'user' tasks, performed by human users.

For instance , COC Manager performs  automatic lookup of  the applicable shipping rate on behalf of a Shipping Line and responds to CCC Shipper service by sending Quotation message.

#### Engagement Data Objects

Execution of engagement process is governed by the terms and conditions of the contract (or contracts) between participating actors. SAF Manager services maintain data objects containing parameters of the contracts.

The engagement data objects are communicated between services when required. For instance, CC Manager receives data object containing parameters of the CC contract from Shipping Line, stores it in the local database and sends it to the Shipper Service for approval.

Upon request SAF services produce a document containing text of the Contract. For Example, CC Consignee  produce "Bill Of Lading" in pdf format.  

#### Engagement Process Ledger

Manager service database maintains a record of the current state of the engagement process as well as a Ledger:  immutable records of all messages received and sent by the services during process execution.

#### Facade Pattern

Actor services perform as facade for traditional operating systems such as customs single window, shipping line platform, terminal operating system (TOS), etc. For example, EXPD Customs service performs as a facade for customs single window system. It receives SAF defined messages from EXPD Manager converts and sends it to Customs Single Window platform in a format  required by the Customs Authority. Similarly CC Terminal  service perform as facades for Terminal Operating System.

#### Controlling Message Queue

If for any reason message cannot be delivered to the destination  service , the service must be able to store the message and resend it when the destination becomes available.

#### Handling Delays

Manager services keep track of communications related to the engagement process and intervene if there are delays. For example: CC Manager sends a Booking Request Message to the CC Shipper. If the response from the CC Shipping Line has not arrived within 24 hrs, CC Manager sends an email notification to the Shipping Line contact. After two email notifications, if no response, Manager closes the CC process.

#### Inter-Chain Communication

Processes  exchange data amongst themselves. This is done by communication  between services representing  the same actor. For example, Shipper Application contains two SAF services: EXPD Shipper and CC Shipper (see Fig. 1).  Shipper enters Customs Export Declaration Number in CC Shipper. The service communicates  with  EXPD Shipper, receives complete description of the goods , gross weight, etc,  forms a message  and sends the message  to CC Manager to obtain quotation from Shipping Line.  CC Shipper uses the declaration data also at the later stage to make  container booking.

#### Payment Processing

Upon receiving certain milestones in the Engagement process, Manager service automatically generates and sends invoice to the 'payer' actor service. It follows predefined control process if notification of payment has not received after the due time. If  Engagement services are  implemented  using blockchain Manager service facilitates cryptocurrency exchanges between actor service. 

The following table summarizes responsibilities of Engagement actor and manager services:


<table>
  <tr>
   <td><strong>Responsibility</strong>
   </td>
   <td><strong>Actor Service</strong>
   </td>
   <td><strong>Manager Service</strong>
   </td>
  </tr>
  <tr>
   <td>Service Discovery
   </td>
   <td><strong>√</strong>
   </td>
   <td><strong>√</strong>
   </td>
  </tr>
  <tr>
   <td>Creation of the Engagement Process
   </td>
   <td>
   </td>
   <td><strong>√</strong>
   </td>
  </tr>
  <tr>
   <td>Performing Tasks on Behalf of the Actors
   </td>
   <td><strong>√</strong>
   </td>
   <td><strong>√</strong>
   </td>
  </tr>
  <tr>
   <td>Contract Data Objects
   </td>
   <td>
   </td>
   <td><strong>√</strong>
   </td>
  </tr>
  <tr>
   <td>Engagement Process Ledger
   </td>
   <td>
   </td>
   <td><strong>√</strong>
   </td>
  </tr>
  <tr>
   <td>Facade
   </td>
   <td><strong>√</strong>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Controlling Message Queue
   </td>
   <td>
   </td>
   <td><strong>√</strong>
   </td>
  </tr>
  <tr>
   <td>Handling Delays
   </td>
   <td>
   </td>
   <td><strong>√</strong>
   </td>
  </tr>
  <tr>
   <td>Inter-Chain Communication
   </td>
   <td><strong>√</strong>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Payment Processing
   </td>
   <td>
   </td>
   <td><strong>√</strong>
   </td>
  </tr>
</table>


**Table 4. Service Responsibilities**


## 4. SAF APIs


### Service API

Application programming interface (API) is an agreement between the  service and its clients.  It defines requests the service will receive and expected responses.

 SAF defines one  API for each service. SAF services play both client and server role. For instance,   CE Customs Service  uses CE Manager API to call CE Manager Services and visa versa  (See Fig.2 ).


![](https://github.com/saf-project/wiki/blob/master/images/wp_service_api.png)

SAF  APIs use Protocol  (Google's open source data interchange format) version 3  (Proto 3) as their Interface Definition Language (IDL) to define the API interface and the structure of the payload messages. The APIs precisely define methods that clients can call , as well as parameter and return messages for the methods. 

For example, Fig,3 contains fragment of  the Service Definition for the CC Manager written in Proto 3.


![](https://github.com/saf-project/wiki/blob/master/images/wp_service_def.png)

**Fig 3. Service Definition**


### Message  Definition

Proto 3  is used to describe complex multilayer and extendable data structures of messages. In the message definition, each field has a name, type, and unique numbered tag. The tag should not be changed during the use of the message, however, new fields can be added if required. 

Fig.4 contains definitions for the following  messages used by  services: RateRequest, RateResponse, Quote and INCOTERM. The RateResonse message definition specifies three fields, one for each piece of data included in this type of message.  

Proto 3 supports scalar, composite and enumeration field types.  ProcessId  is a[ scalar type](https://developers.google.com/protocol-buffers/docs/proto3%23scalar), Quote is composite type while INCOTERM is enumeration.

![](https://github.com/saf-project/wiki/blob/master/images/wp_message_def.png)

**Fig. 4.  Message Definition (Proto 3)**

### gRPC Protocol

SAF uses gRPC, an open source  protocol. The  protocol and software library were initially developed at[ Google](https://en.wikipedia.org/wiki/Google) as its communication protocol [5]. gRPC supports  load balancing, tracing, health checking and authentication. It is cross-platform and multilingual. At present it is supported in all modern programming languages: Go, Java, Node.js, C++, Ruby, etc. It will  connect SAF  services in and across data centers and connect devices, mobile applications and browsers to SAF remote services.

The gRPC protocol can  also be used to communicate with blockchain networks nodes including Ethereum [7,8]  and Hyperledger Fabric [9].

Most importantly,  gRPC generates idiomatic client and server stubs for services using Proto 3 API  as a source. Thus, SAF API will be automatically converted to fully functional Go, Java, etc programs simplifying the network programming and eliminating the need for parsing the messages defined in SAF API.

Synchronous, Remote Call/Response Mechanism

Communication between client and server using gRPC is synchronous: client calls server and  waits for the return. Server processes request and responds with return or null message. Despite synchronous nature of the communication, SAF doesn't allow blocking of the client: server shall response on-line in short time. If processing requires longer time, service returns null message, process request offline and call service API of the client.


## 5. Implementation

SAF doesn't prescribe how engagement services are implemented. The SAF framework can accommodate services created by various technologies. Any 'on-cloud' or 'on- premises' application which supports SAF API is a legitimate SAF Service.  The following scenarios describe typical implementation of a SAF Service:

### Scenario 1. Microservices

Both actor and manager services can be implemented as a "microservice".  "Microservices" are an approach to distributed systems that promote the use of finely  grained services with their own life cycles, which collaborate together." [6] . Microservices with their own communication layer,  business logic and databases match very well the requirements of SAF.

There are many models for the deployment of SAF microservices:  "on premise",  "public  cloud",  "private cloud", "software  as a service", etc

Fig,1 presents a model, where all SAF services are  deployed  "on premise":
*   Exporter runs services that form CE Chain:  CE Manager, CE Customs and CE Exporter in its own PC.  
*   CE Shipper and CC Shipper services are deployed at the Shipper PC.
*   CC Manager and CC Shipping Line are deployed at the Shipping Line Data Centre

### Scenario 2. Blockchains

Both actor and  manager services can be implemented as a Blockchain Decentralized Application (Dapp) , which consists of 'smart contracts" : special programs which run on top of a blockchain database [7,8,9] and "frontend": a  channel that connects blockchain with the outside world.

If  services are implemented in the same blockchain,  their 'smart contracts"  will communicate directly by  calling each other.  For example, CC Manager smart contract will calls  methods  on CC Shipping Line smart contract  and visa versa (see Fig.5).  Semantics of the Messages exchanged between the smart contracts  shall adheres to SAF API.

Actor services  will perform as a "facade" for the Operating Systems using Dapp  "front end" as a communication channel. For example,  CC Terminal service will perform as "facade" for TOS. The service will use "front end' as a channel for communication with the TOS (see Fig.5).,


![](https://github.com/saf-project/wiki/blob/master/images/wp_impl.png)

Fig. 5.. SAF Services Implemented as Blockchain Dapp

  


### Scenario 3. Hybrid of Microservices & Blockchains

SAF API framework can be used  to integrate  multiple blockchain networks and microservices utilizing advantages of both technologies. For example, SAF microservices can utilize  centralized Service Registry and Payment Processing blockchain applications.


## 6. Conclusions

SAF is an initiative to create an automation framework and shift from current human control to machine control operation. IIf adopted by industry, it should drastically increase level of automation and reduce  IT cost.


## 7.Further Reading

1. GT NEXUS, INC: http://www.gtnexus.com/
2. INTTRA INC: https://www.inttra.com/
3. Nick Szabo, Smart Contracts: Building Blocks for Digital Markets: 
http://www.fon.hum.uva.nl/rob/Courses/InformationInSpeech/CDROM/Literature/LOTwinterschool2006/szabo.best.vwh.net/smart_contracts_2.html
4. Proto 3 Interface Definition Language: https://developers.google.com/protocol-buffers/docs/proto3
5. gRPC Protocol: https://grpc.io
6. Microservices:  http://microservices.io/patterns/microservices.html
7. Ethereum Blockchain:  https://www.ethereum.org](https://www.ethereum.org
8. gRpc in Dapp: https://medium.com/getamis/grpc-in-dapp-architecture-8c34125356c7
9. Hyperledger Fabric Blockchain: https://jira.hyperledger.org/browse/FAB-754