

# SAF API

Current Version: June 26, 2018


# 1. Introduction

The Document contains SAF API developer guide  and documentation for the main SAF API packages.

# 2.Developer Guide


SAF API is written using Proto 3. Proto 3 is the latest version of the Protocol Buffers.  It  is a simple language-neutral and platform-neutral Interface Definition Language (IDL) for defining data structure schemas and programming interfaces. It supports both binary and text wire formats, and works with many different wire protocols on different platforms. Code written using Proto 3 is kept in file with the .proto extension.

The following UML Entity-Relationship Diagram (Fig.1)  presents relationships between SAF entities described in the guides. UML notations used in the diagram are described [here](https://www.visual-paradigm.com/guide/uml-unified-modeling-language/uml-aggregation-vs-composition/).

![](https://github.com/saf-project/wiki/blob/master/UML/saf_er.png)
Fig.1. Entity-Relationship (ER) Diagram.

## 2.1 Actor and Manager Services

SAF defines two types of services: Actor and Manager services.

***Actor Service*** - semi-automated application (some user tasks). Actor Service  supports human machine interface and automate execution of an engagement processes on behalf of an actor. 

An Actor suppose to use one Actor Service for all engagements. For example, ShipperSvc - an application , which automates engagements on behalf of a Shipper,  ExporterSvc - a service , which automate engagements on behalf of a Exporter, etc

***Manager Service*** - fully automated application (no user tasks) which tracks and controls execution of the engagement processes. One manager service controls   engagements of a certain type. For instance, one ManagerCESvc controls engagements of type CE, ManagerCCSvc controls engagements of type CC, etc. It also allowed for one manager application to control multiple types of engagements,

Figure 1. contains list of engagements and services registered in SAF. The table also features relationship between engagement and services: a dot is an indication the the service participates in the engagement by exposing an interface, whch is utilized by other services in the engagement.

![](https://github.com/saf-project/wiki/blob/master/UML/DNA.PNG)
Fig.2. SAF Services.


## 2.2 Service Interfaces  and Methods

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

## 2.3 Packages 

Package - group of service interfaces (SI) , required  for a particular engagement.  Since governing rules for engagements in different countries and regions of the world might not match, SAF defines one or more package for engagement. SAF package corresponds to package specifier defined in the [Proto 3 Spec](https://developers.google.com/protocol-buffers/docs/reference/proto3-spec).

SAF package ID contains the following segments separated by dots:



*   Prefix 'saf'
*   Engagement Type
*   Code for geographical area where the services shall be used e.g. us - USA, eu- European Union, gl- Global, etc. 
*   Version Number

For example, saf.ce.eu.v1a package.

## 2.4 Messages

 
TBD

# 3. Customs Export Declaration Engagement (CE)

## 3.1 Engagement Architecture

![](https://github.com/saf-project/wiki/blob/master/UML/CE_ARC.png)

## 3.2 Use Case: USA Customs Export Declaration (CE_USA)

### Description

*Start Event*
Exporter fills Export Declaration
*End Event*
Exporter obtains customs clearance
*Mode Of Transportation*
Sea-freight, Containerized, Full Container Load (FCL)
*Regulations*
TBD
*Documents*
TBD
*Actors & Responsibilities*
TBD
*Data Object*
TBD

### Package:  saf.ce.usa.v1a

<span style="text-decoration:underline;">Package Details</span>
<table>
  <tr>
   <td>Description
   </td>
   <td>Customs Export Declaration Process in USA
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
   <td>Exporter, Shipper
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
</table>

<span style="text-decoration:underline;">Sequence Diagram</span>

![](https://github.com/saf-project/wiki/blob/master/UML/ce_uc1.png)

<span style="text-decoration:underline;">Primary Path</span>
<table>
  <tr>
   <td><strong>Step #</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>Exporter enters EEI details into ExporterSvc.  The following data objects are  entered : Shipment, Parties and Commodities. Transportation object is not entered.
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>ExporterSvc	 sends EEI  to ManagerSvc. ManagerSvc creates CE engagement.
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>ManagerSvc requests Transport Object from ShipperSvc. 
   </td>
  </tr>
  <tr>
   <td>4
   </td>
   <td>ShipperSvc requests Transport Object from ManagerSvc (CC)
   </td>
  </tr>
  <tr>
   <td>5
   </td>
   <td>ManagerCCSvc creates CC engagement,  obtains Transportation Object and sends Transportation Object to ShipperSvc.
   </td>
  </tr>
  <tr>
   <td>6
   </td>
   <td>ShipperSvc sends Transportation Object to ManagerSvc
   </td>
  </tr>
<tr>
   <td>7
   </td>
   <td>ManagerCEApp  sends  EEI object to CustomsApp.
   Note: AES doesn't support SAF interface yet 👎, therefore CustomsApp communicates with AES using CBP Proprietary or ANSI X.12 performing as a 'facade' for AES.
   </td>
  </tr>
  <tr>
   <td>8
   </td>
   <td>CustomsApp sends confirmation of the Export Declaration
   </td>
  </tr>
  <tr>
   <td>9
   </td>
   <td>ManagerCEApp sends EEI object to ExporterApp.
   </td>
  </tr>
  <tr>
   <td>10
   </td>
   <td>ManagerCEApp sends EEI Object to ShipperApp.
   </td>
  </tr>
  <tr>
   <td>11
   </td>
   <td>ShipperApp sends ITN to ManagerCEApp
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


<table>
  <tr>
   <td><strong><span style="text-decoration:underline;">Interface</span></strong>
   </td>
   <td><strong><span style="text-decoration:underline;">Method</span></strong>
   </td>
   <td><strong><span style="text-decoration:underline;">Client  App</span></strong>
   </td>
   <td><strong><span style="text-decoration:underline;">Server App</span></strong>
   </td>
  </tr>
  <tr>
   <td>ManagerCE
   </td>
   <td>CreateEngagemnt
   </td>
   <td>ExporterApp
   </td>
   <td>ManagerCEApp
   </td>
  </tr>
  <tr>
   <td>ManagerCE
   </td>
   <td>ReturnTransport
   </td>
   <td>ShipperApp
   </td>
   <td>ManagerCEApp
   </td>
  </tr>
  <tr>
   <td>ManagerCE
   </td>
   <td>Confirm
   </td>
   <td>CustomsApp
   </td>
   <td>ManagerCEApp
   </td>
  </tr>
  <tr>
   <td>ExporterCE
   </td>
   <td>UpdateEEI
   </td>
   <td>ManagerCEApp
   </td>
   <td>ExporterApp
   </td>
  </tr>
  <tr>
   <td>CustomsCE
   </td>
   <td>ApplyEEI
   </td>
   <td>ManagerCEApp
   </td>
   <td>CustomsApp
   </td>
  </tr>
  <tr>
   <td>ShipperCE
   </td>
   <td>GetTransport
   </td>
   <td>ManagerCEApp
   </td>
   <td>ShipperApp
   </td>
  </tr>
  <tr>
   <td>ShipperCE
   </td>
   <td>UpdateEEI
   </td>
   <td>ManagerCEApp
   </td>
   <td>ShipperApp
   </td>
  </tr>
  <tr>
   <td>ShipperCC
   </td>
   <td>ReturnTransport
   </td>
   <td>ManagerCCApp
   </td>
   <td>ShipperApp
   </td>
  </tr>
  <tr>
   <td>ManagerCC
   </td>
   <td>GetTransport
   </td>
   <td>ShipperApp
   </td>
   <td>ManagerCCApp
   </td>
  </tr>
  <tr>
   <td>ManagerCC
   </td>
   <td>UpdateITN
   </td>
   <td>ShipperApp
   </td>
   <td>ManagerCCApp
   </td>
  </tr>
</table>

<span style="text-decoration:underline;">Resources</span>

*   Google API Design Guide: [https://cloud.google.com/apis/design/](https://cloud.google.com/apis/design/)
*   AESDirect User Guide (US CBP) [https://www.census.gov/foreign-trade/aes/aesdirect/AESDirect-User-Guide.pdf](https://www.census.gov/foreign-trade/aes/aesdirect/AESDirect-User-Guide.pdf)

## 3.3 Use Case: Customs Export Declaration in European Union (CE_EU)

### Description

*Start Event*
Exporter fills Export Declaration
*End Event*
Exporter obtains customs clearance
*Mode Of Transportation*
Sea-freight, Containerized, Full Container Load (FCL)
*Regulations*
TBD
*Documents*
TBD
*Actors & Responsibilities*
TBD
*Data Object*
TBD



### Package:  saf.ce.eu.v1a



TBD

# 4. Customs Import Declaration Engagement (CI)

TBD

# 5. Container Carriage Engagement (CC)

## 5.1 Engagement Architecture



## 5.2 Use Case: Port-To-Port Transport (CC_PTP)
---
**Description**

Contract Of Carriage Engagement for Full Container Load (FCL) Ocean Transport

**Start Event**

Shipper requests quotation for carriage

**End Event**

Shipping Line delivers container to consignee at the port of discharge

**Mode Of Transportation**

Sea-freight, Containerized, Full Container Load (FCL)

**Regulations**

UCP 600:Article 20

**Typical Terms Of Carriage**

Where the Carriage is Ocean Transport, the Shipping Line(Carrier) undertakes to perform and/or in his own name to procure performance of the Carriage from the Port of Loading to the Port of Discharge. If the Carrier is requested by the Merchant to procure Carriage by an inland carrier and the inland carrier in his discretion agrees to do so, such Carriage shall be procured by the Carrier as agent only to the Merchant.

**Documents**

Ocean Transport Bill Of Lading

**Actors & Responsibilities As Per Bill Of Lading**

<table>
  <tr>
   <td>Actor
   </td>
   <td>Responsibility
   </td>
  </tr>
  <tr>
  <td>Shipping Line
   </td>
   <td>Indicate terms and conditions of carriage or make reference to another source containing the terms and conditions of carriage
   </td>
  </tr>
  <tr>
   <td>Shipping Line
   </td>
   <td>Sign BOL and indicate that the goods have been shipped on board a named vessel at the port of loading
   </td>
  </tr>
  <tr>
   <td>Master
   </td>
   <td>Sign BOL
   </td>
  </tr>
</table>
**Actors & Responsibilities (Others)**
<table>
  <tr>
   <td>Actor
   </td>
   <td>Responsibility
   </td>
  </tr>
  <tr>
   <td>Shipping Line
   </td>
   <td>Carriage of Container
   </td>
  </tr>
  <tr>
   <td>Shipping Line
   </td>
   <td>Release Empty Container
   </td>
  </tr>
  <tr>
   <td>Shipper
   </td>
   <td>Pay Freight
   </td>
  </tr>
  <tr>
   <td>Shipper
   </td>
   <td>Provide Container VGM
   </td>
  </tr>
  <tr>
   <td>Shipper
   </td>
   <td>Forward Container to Port (Terminal) Of Loading
   </td>
  </tr>
  <tr>
   <td>Consignee
   </td>
   <td>Pickup from Port (Terminal) of Discharge
   </td>
  </tr>
  <tr>
   <td>Consignee
   </td>
   <td>Return empty container to the designated Depot
   </td>
  </tr>
</table>


**Typical Terms Of Carriage**

Where the Carriage is Ocean Transport, the Shipping Line(Carrier) undertakes to perform and/or in his own name to procure performance of the Carriage from the Port of Loading to the Port of Discharge.

**Data Object**

TBD
## 5.3 Use Case:  Multimodal Transport (CC_MMT)
---
**Description**

Contract Of Carriage Engagement for Full Container Load (FCL) Multimodal Transport

**Start Event**

Shipper requests quotation for carriage

**End Event**

Shipping Line delivers container to consignee at the Port of Discharge or Place Of Delivery

**Mode Of Transportation**

Sea-freight, Containerized, Full Container Load (FCL)

**Regulations**

UCP 600:Article 21

**Typical Terms Of Carriage**

Where the Shipping Line(Carrier) is Multimodal Transport, the Carrier undertakes to perform and/or in his own name to procure performance of the Carriage from the Place of Receipt or the Port of Loading, whichever is applicable, to the Port of Discharge or the Place of Delivery, whichever is applicable.

**Documents**

Multimodal Transport Bill Of Lading

**Data Object**

TBD

## 5.4 Use Case:  Non-Negotiable Sea Waybill Transport (CC_NSW)
---
**Description**

Contract Of Carriage Engagement for Full Container Load (FCL) Non-Negotiable Sea Waybill Transport

**Start Event**

Shipper requests quotation for carriage

**End Event**

Shipping Line delivers container to consignee at the Port of Discharge or Place Of Delivery

**Mode Of Transportation**

Sea-freight, Containerized, Full Container Load (FCL)

**Regulations**

UCP 600:Article 19

**Typical Terms Of Carriage**

TBD

**Documents**

Non-Negotiable Sea Waybill

**Data Object**

TBD



