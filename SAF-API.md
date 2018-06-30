

# SAF API

Current Version: June 26, 2018


# 1. Introduction

The Document contains SAF API developer guide  and documentation for the main SAF API packages.

# 2.Developer Guide


SAF API is written using Proto 3. Proto 3 is the latest version of the Protocol Buffers.  It  is a simple language-neutral and platform-neutral Interface Definition Language (IDL) for defining data structure schemas and programming interfaces. It supports both binary and text wire formats, and works with many different wire protocols on different platforms. Code written using Proto 3 is kept in file with the .proto extension.

The following UML Entity-Relationship Diagram (Fig.1)  presents relationships between SAF entities described in the guides. UML notations used in the diagram are described [here](https://www.visual-paradigm.com/guide/uml-unified-modeling-language/uml-aggregation-vs-composition/).

![](https://github.com/saf-project/wiki/blob/master/UML/saf_er.png)
Fig.1. Entity-Relationship (ER) Diagram.

## Actor and Manager Services

SAF defines two types of services: Actor and Manager services.

***Actor Service*** - semi-automated application (some user tasks). Actor Service  supports human machine interface and automate execution of an engagement processes on behalf of an actor. 

An Actor suppose to use one Actor Service for all engagements. For example, ShipperSvc - an application , which automates engagements on behalf of a Shipper,  ExporterSvc - a service , which automate engagements on behalf of a Exporter, etc

***Manager Service*** - fully automated application (no user tasks) which tracks and controls execution of the engagement processes. One manager service controls   engagements of a certain type. For instance, one ManagerCESvc controls engagements of type CE, ManagerCCSvc controls engagements of type CC, etc. It also allowed for one manager application to control multiple types of engagements,

Figure 1. contains list of engagements and services registered in SAF. The table also features relationship between engagement and services: a dot is an indication the the service participates in the engagement by exposing an interface, whch is utilized by other services in the engagement.

![](https://github.com/saf-project/wiki/blob/master/UML/DNA.PNG)
Fig.2. SAF Services.


## Service Interfaces  and Methods

SAF services are using Remote Procedure Call (RPC)  Services . SAF defines the RPC service interfaces in a .proto file and the protocol buffer  compiler will generate service interface code and stabs in a chosen programming language.

For example, the following .proto files defines a service  interface ManagerCE  with a method CreateEngagement  that takes EEI message and returns saf.Empty message. The interface belongs to saf.ce.eu.v1a package. Please, note that - Proto 3 uses term ***service*** for definition  of a service interface.


```
syntax = "proto3";
package saf.ce.usa.v1a;
import "saf/util/empty.proto";
option go_package = "github.com/gosaf/ce/usa/v1a";
service ManagerCE { 
  	rpc CreateEngagement(EEI) returns (saf.util.Empty);
	rpc GetTransport(Shipment) returns (saf.util.Empty);
	rpc ReturnTransport(Transport) returns (saf.util.Empty);
}
```

 
 
  

A SAF service can expose multiple interfaces, however for an engagement each service exposes single interface. 


**Naming:**	
- The terms "Service Interface",  "Interface" and SI are used   interchangeably in the document.*    
-  Name Of the Service contains Name Of Actor and Engagement e.g. ManagerCE, ShipperCE, ShipperCC, etc

## Packages 

Package - group of service interfaces (SI) , required  for a particular engagement.  Since governing rules for engagements in different countries and regions of the world might not match, SAF defines one or more package for engagement. SAF package corresponds to package specifier defined in the [Proto 3 Spec](https://developers.google.com/protocol-buffers/docs/reference/proto3-spec).

SAF package ID contains the following segments separated by dots:



*   Prefix 'saf'
*   Engagement Type
*   Code for geographical area where the services shall be used e.g. us - USA, eu- European Union, gl- Global, etc. 
*   Version Number

For example, saf.ce.eu.v1a package.

## Messages

 
TBD

# 3. CE - Customs Export Declaration Engagement

## 3.1 Architecture

![](https://github.com/saf-project/wiki/blob/master/UML/CE_ARC.png)

## 3.2 Package saf.ce.usa.v1a


<span style="text-decoration:underline;">Package Details</span>
<table>
  <tr>
   <td>Description
   </td>
   <td>Customs Export Declaration Process in USA
   </td>
  </tr>
 <tr>
  <td>Mode Of Transportation
  </td>
  <td>Sea-freight, Containerized, Full Container Load (FCL)
  </td>
 </tr>
 
  <tr>
   <td>Region
   </td>
   <td>USA
   </td>
  </tr>
  <tr>
   <td>Version
   </td>
   <td>v1a
   </td>
  </tr>
  <tr>
   <td>Engagement
   </td>
   <td>CE
   </td>
  </tr>
  <tr>
   <td>Actors
   </td>
   <td>Exporter, Shipper, USA Customs
   </td>
  </tr>
  <tr>
   <td>Start Event
   </td>
   <td>Exporter filled EEI (Customs Export Declaration)  for a shipment
   </td>
  </tr>
  <tr>
   <td>End Event
   </td>
   <td>Exporter and Shipper received confirmation that the shipment has been accepted by Customs
   </td>
  </tr>
  <tr>
   <td>Data Object
   </td>
   <td>ED - Export Declaration
   </td>
  </tr>
  
</table>

<span style="text-decoration:underline;">Sequence Diagram</span>

![](https://github.com/saf-project/wiki/blob/master/UML/UseCases-CE.USA.png)

<span style="text-decoration:underline;">Primary Path</span>
<table>
  <tr>
   <td><strong>Step#</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>Exporter enters EEI Shipment details into ExporterApp and ExporterApp sends request to ManagerCEApp to create CE engagement
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>ManagerCE sends SLOI - Shipper's Letter Of Instruction message to ShipperApp.
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>ShipperApp requests Carriage Rate from ManagerCCApp
   </td>
  </tr>
  
<tr>
   <td>4
   </td>
   <td>ManagerCCApp returns  Carriage Rate
   </td>
  </tr>

<tr>
   <td>5
   </td>
   <td>ShipperApp requests Export Booking  from ManagerCCApp
   </td>
  </tr>


<tr>
   <td>5
   </td>
   <td>ShipperApp requests Export Booking  from ManagerCCApp
   </td>
  </tr>

<tr>
   <td>6
   </td>
   <td>ManagerCCApp sends Export Booking to ShipperApp
   </td>
  </tr>
  


<tr>
   <td>7
   </td>
   <td>ShipperApp sends Transport Message to ManagerCCApp
   </td>
  </tr>
  <tr>
   <td>8
   </td>
   <td>ManagerCCApp sends EEI message to CustomsApp
   </td>
  </tr>
  <tr>
   <td>9
   </td>
   <td>CustomsApp  sends  EEI object to AES.
   Note: AES doesn't support SAF interface yet 👎, therefore CustomsApp communicates with AES using CBP Proprietary or ANSI X.12 performing as a 'facade' for AES.
   </td>
  </tr>
  <tr>
   <td>10
   </td>
   <td>AES accepts EEI and returns ITN number
   </td>
  </tr>
  <tr>
   <td>11
   </td>
   <td>CustomsAPP sends ITN message to ManagerCEApp.
   </td>
  </tr>
  <tr>
   <td>12
   </td>
   <td>ManagerCEApp sends ITN Message to ExporterApp.
   </td>
  </tr>
  <tr>
   <td>13
   </td>
   <td>ManagerCEApp sends ED Message to ShipperApp.
   </td>
  </tr>
 <tr>
   <td>13
   </td>
   <td>ShipperApp sends ED Message to ManagerCCApp.
   </td>
  </tr>
</table>
<span style="text-decoration:underline;">Glossary</span>
<table>
  <tr>
   <td><strong>Term</strong>
   </td>
   <td><strong>Definition</strong>
   </td>
  </tr>
  <tr>
   <td>EEI
   </td>
   <td>Electronic Export Information. Information required by AES to accept shipment.
   </td>
  </tr>
  <tr>
   <td>Transport Data Object
   </td>
   <td>Data Object containing transportation details such as  Carrier Code, Vessel Name, Export Booking Number, etc
   </td>
  </tr>
  <tr>
   <td>ITN
   </td>
   <td>Internal Transaction Number. Confirmation number that proves a shipment has been accepted by AES. This number is unique for every shipment and must be provided to the U.S. Customs and Border Protection (CBP) at the port of export.
   </td>
  </tr>
</table>
<span style="text-decoration:underline;">Interfaces</span>



_ManagerCE_


<table>
  <tr>
   <td><strong>Method</strong>
   </td>
   <td><strong>Client App</strong>
   </td>
   <td><strong>Server App</strong>
   </td>
   <td><strong>Parameter
Message</strong>
   </td>
   <td><strong>Return
Message</strong>
   </td>
  </tr>
  <tr>
   <td>CreateCE
   </td>
   <td>ExporterApp
   </td>
   <td>ManagerCEApp
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>SetTransport
   </td>
   <td>ShipperApp
   </td>
   <td>ManagerCEApp
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>SetITN
   </td>
   <td>CustomsApp
   </td>
   <td>ManagerCEApp
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>


_ExporterCE_


<table>
  <tr>
   <td><strong>Method</strong>
   </td>
   <td><strong>Client App</strong>
   </td>
   <td><strong>Server App</strong>
   </td>
   <td><strong>Parameter
Message</strong>
   </td>
   <td><strong>Return
Message</strong>
   </td>
  </tr>
  <tr>
   <td>SetITN
   </td>
   <td>ManagerCEApp
   </td>
   <td>ExporterApp
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>


_CustomsCE_


<table>
  <tr>
   <td><strong>Method</strong>
   </td>
   <td><strong>Client App</strong>
   </td>
   <td><strong>Server App</strong>
   </td>
   <td><strong>Parameter
Message</strong>
   </td>
   <td><strong>Return
Message</strong>
   </td>
  </tr>
  <tr>
   <td>SetITN
   </td>
   <td>SetEEI
   </td>
   <td>CustomsApp
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>ReturnITN
   </td>
   <td>AES
   </td>
   <td>CustomsApp
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>


ShipperCE


<table>
  <tr>
   <td><strong>Method</strong>
   </td>
   <td><strong>Client App</strong>
   </td>
   <td><strong>Server App</strong>
   </td>
   <td><strong>Parameter
Message</strong>
   </td>
   <td><strong>Return
Message</strong>
   </td>
  </tr>
  <tr>
   <td>SetSLOI
   </td>
   <td>ManagerCEApp
   </td>
   <td>ShipperApp
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>SetID
   </td>
   <td>ManagerCEApp
   </td>
   <td>ShipperApp
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>

<span style="text-decoration:underline;">Resources</span>

*   Google API Design Guide: [https://cloud.google.com/apis/design/](https://cloud.google.com/apis/design/)
*   AESDirect User Guide (US CBP) [https://www.census.gov/foreign-trade/aes/aesdirect/AESDirect-User-Guide.pdf](https://www.census.gov/foreign-trade/aes/aesdirect/AESDirect-User-Guide.pdf)

## 3.3 Package saf.ce.eu.v1a

TBD

# 4. CI - Customs Import Declaration Engagement

TBD

# 5. CC - Container Carriage Engagement

## 5.1 Architecture



## **_5.2 Package saf.cc.ptp.v1a_**

<span style="text-decoration:underline;">Package Details</span>


<table>
  <tr>
   <td>Description
   </td>
   <td>Port-To-Port Transport (CC_PTP)
   </td>
  </tr>
  <tr>
   <td>Mode Of Transportation
   </td>
   <td>Sea-freight, Containerized, Full Container Load (FCL)
   </td>
  </tr>
  <tr>
   <td>Region
   </td>
   <td>All
   </td>
  </tr>
  <tr>
   <td>Version
   </td>
   <td>v1a
   </td>
  </tr>
  <tr>
   <td>Engagement
   </td>
   <td>CC
   </td>
  </tr>
  <tr>
   <td>Actors
   </td>
   <td>Exporter, Shipper, USA Customs
   </td>
  </tr>
  <tr>
   <td>Start Event
   </td>
   <td>Shipper requests quotation for carriage
   </td>
  </tr>
  <tr>
   <td>End Event
   </td>
   <td>Shipping Line delivers container to consignee at the port of discharge
   </td>
  </tr>
  <tr>
   <td>Regulations
   </td>
   <td>UCP 600:Article 20
   </td>
  </tr>
  <tr>
   <td>Documents
   </td>
   <td>Ocean Transport Bill Of Lading
   </td>
  </tr>
  <tr>
   <td>Typical Terms Of Carriage
   </td>
   <td>Where the Carriage is Ocean Transport, the Shipping Line(Carrier) undertakes to perform and/or in his own name to procure performance of the Carriage from the Port of Loading to the Port of Discharge. If the Carrier is requested by the Merchant to procure Carriage by an inland carrier and the inland carrier in his discretion agrees to do so, such Carriage shall be procured by the Carrier as agent only to the Merchant.
   </td>
  </tr>
  <tr>
   <td>Data Object
   </td>
   <td>PTP
   </td>
  </tr>
</table>


<span style="text-decoration:underline;">Sequence Diagram</span>

![](https://github.com/saf-project/wiki/blob/master/UML/UseCases-CC.PTP.png)

<span style="text-decoration:underline;">Actors & Responsibilities </span>

**_As Per Bill Of Lading_**


<table>
  <tr>
   <td><em>Actor</em>
   </td>
   <td><em>Responsibility</em>
   </td>
  </tr>
  <tr>
   <td><em>Shipping Line</em>
   </td>
   <td><em>Indicate terms and conditions of carriage or make reference to another source containing the terms and conditions of carriage</em>
   </td>
  </tr>
  <tr>
   <td><em>Shipping Line</em>
   </td>
   <td><em>Sign BOL and indicate that the goods have been shipped on board a named vessel at the port of loading</em>
   </td>
  </tr>
  <tr>
   <td><em>Master</em>
   </td>
   <td><em>Sign BOL</em>
   </td>
  </tr>
</table>


**_Others_**


<table>
  <tr>
   <td><em>Actor</em>
   </td>
   <td><em>Responsibility</em>
   </td>
  </tr>
  <tr>
   <td><em>Shipping Line</em>
   </td>
   <td><em>Carriage of Container</em>
   </td>
  </tr>
  <tr>
   <td><em>Shipping Line</em>
   </td>
   <td><em>Release Empty Container</em>
   </td>
  </tr>
  <tr>
   <td><em>Shipper</em>
   </td>
   <td><em>Pay Freight</em>
   </td>
  </tr>
  <tr>
   <td><em>Shipper</em>
   </td>
   <td><em>Provide Container VGM</em>
   </td>
  </tr>
  <tr>
   <td><em>Shipper</em>
   </td>
   <td><em>Forward Container to Port (Terminal) Of Loading</em>
   </td>
  </tr>
  <tr>
   <td><em>Consignee</em>
   </td>
   <td><em>Pickup from Port (Terminal) of Discharge</em>
   </td>
  </tr>
  <tr>
   <td><em>Consignee</em>
   </td>
   <td><em>Return empty container to the designated Depot</em>
   </td>
  </tr>
</table>


_Primary Path_


<table>
  <tr>
   <td><strong><em>Step#</em></strong>
   </td>
   <td><strong><em>Description</em></strong>
   </td>
  </tr>
  <tr>
   <td><em>12</em>
   </td>
   <td>
   </td>
  </tr>
</table>


_Glossary_


<table>
  <tr>
   <td><strong><em>Term</em></strong>
   </td>
   <td><strong><em>Definition</em></strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>


_Interfaces_

_ManagerCE_


<table>
  <tr>
   <td><strong><em>Method</em></strong>
   </td>
   <td><strong><em>Client App</em></strong>
   </td>
   <td><strong><em>Server App</em></strong>
   </td>
   <td><strong><em>Parameter Message</em></strong>
   </td>
   <td><strong><em>Return Message</em></strong>
   </td>
  </tr>
  <tr>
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
</table>


_ExporterCE_


<table>
  <tr>
   <td><strong><em>Method</em></strong>
   </td>
   <td><strong><em>Client App</em></strong>
   </td>
   <td><strong><em>Server App</em></strong>
   </td>
   <td><strong><em>Parameter Message</em></strong>
   </td>
   <td><strong><em>Return Message</em></strong>
   </td>
  </tr>
  <tr>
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
</table>


_CustomsCE_


<table>
  <tr>
   <td><strong><em>Method</em></strong>
   </td>
   <td><strong><em>Client App</em></strong>
   </td>
   <td><strong><em>Server App</em></strong>
   </td>
   <td><strong><em>Parameter Message</em></strong>
   </td>
   <td><strong><em>Return Message</em></strong>
   </td>
  </tr>
  <tr>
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
</table>


_ShipperCE_


<table>
  <tr>
   <td><strong><em>Method</em></strong>
   </td>
   <td><strong><em>Client App</em></strong>
   </td>
   <td><strong><em>Server App</em></strong>
   </td>
   <td><strong><em>Parameter Message</em></strong>
   </td>
   <td><strong><em>Return Message</em></strong>
   </td>
  </tr>
  <tr>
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
</table>


_Resources_
