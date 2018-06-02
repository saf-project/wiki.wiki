

# SAF API

Current Version: June 2, 2018


# 1. Introduction

The Document contains SAF API developer guide  and documentation for the main SAF API packages.

# 2.Developer Guide


SAF API is the set of Services,  Methods and Messages written using Proto 3. Proto 3 is the latest version of the Protocol Buffers.  It  is a simple language-neutral and platform-neutral Interface Definition Language (IDL) for defining data structure schemas and programming interfaces. It supports both binary and text wire formats, and works with many different wire protocols on different platforms. Code written using Proto 3 is kept in file with the .proto extension.


## 2.1 Actor and Manager Applications

SAF defines two types of Applications: Actor and Manager Applications.

***Actor Application*** - semi-automated application (some user tasks). Actor Application  supports human machine interface and automate execution of an engagement processes on behalf of an actor. 

An Actor suppose to use one Actor App for all engagements. For example, ShipperApp - an app , which automate engagements on behalf of a Shipper,  ExporterApp - a service , which automate engagements on behalf of a Exporter, etc

***Manager Application*** - fully automated application (no user tasks) which tracks and controls execution of the engagement processes. One manager application controls   engagements of a certain type. For instance, one ManagerCEApp controls engagements of type CE, ManagerCCApp controls engagements of type CC, etc. It also allowed for one manager application to control multiple types of engagements,

The following UML Entity-Relationship Diagram (Fig.1)  presents relationships between SAF entities described in the guides. UML notations used in the diagram are described [here](https://www.visual-paradigm.com/guide/uml-unified-modeling-language/uml-aggregation-vs-composition/).



![](https://github.com/saf-project/wiki/blob/master/UML/saf_er.png)

Fig.1. Entity-Relationship (ER) Diagram.

## 2.2 Packages 

Package - group of services, required  for a particular engagement.  Since governing rules for engagements in different countries and regions of the world might not match, SAF defines one or more package for engagement.SAF package corresponds to package specifier defined in the [Proto 3 Spec](https://developers.google.com/protocol-buffers/docs/reference/proto3-spec).

SAF package ID contains the following segments separated by dots:



*   Prefix 'saf'
*   Engagement Type
*   Code for geographical area where the services shall be used e.g. us - USA, eu- European Union, gl- Global, etc. 
*   Version Number

For example, saf.ce.eu.v1a package.

## 2.3 Services and Methods

SAF Applications are using Remote Procedure Call (RPC)  Services . SAF defines the RPC service interfaces in a .proto file and the protocol buffer  compiler will generate service interface code and stabs in a chosen programming language.

For example, the following .proto files defines a service ManagerCE  with a method CreateEngagement  that takes EEI message and returns saf.Empty message. The service belongs to saf.ce.eu.v1a package:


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


SAF Application can expose multiple services, however for an engagement each application exposes single service. 

<span style="text-decoration:underline;">Naming</span>: Name Of the Service contains Name Of Actor and Engagement e.g. ManagerCE, ShipperCE, ShipperCC, etc

## 2.4 Messages

 
TBD

# 3. Customs Export Declaration Engagement (CE)

## 3.1 Package saf.ce.usa.v1a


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
   <td>Exporter enters EEI details into ExporterApp.  The following data objects are  entered : Shipment, Parties and Commodities. Transportation object is not entered.
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>ExporterApp	 sends EEI  to ManagerApp. ManagerApp creates CE engagement.
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>ManagerApp requests Transport Object from ShipperApp. 
   </td>
  </tr>
  <tr>
   <td>4
   </td>
   <td>ShipperApp requests Transport Object from ManagerApp (CC)
   </td>
  </tr>
  <tr>
   <td>5
   </td>
   <td>ManagerApp(CC) creates CC engagement,  obtains Transportation Object and sends Transportation Object to ShipperApp.
   </td>
  </tr>
  <tr>
   <td>6
   </td>
   <td>ShipperApp sends Transportation Object to ManagerApp
   </td>
  </tr>
  <tr>
   <td>7
   </td>
   <td>ManagerApp transfers EEI object to AES \
Note: AES doesn't support SAF interface yet 👎, therefore ManagerApp communicates with AES using CBP Proprietary or ANSI X.12 performing as a 'facade' for AES.
   </td>
  </tr>
  <tr>
   <td>8
   </td>
   <td>AES evaluates the EEI, accepts it and sends ITN number to ManagerApp.
   </td>
  </tr>
  <tr>
   <td>9
   </td>
   <td>ManagerApp sends EEI object to ExporterApp.
   </td>
  </tr>
  <tr>
   <td>10
   </td>
   <td>ManagerApp sends EEI Object to ShipperApp
   </td>
  </tr>
  <tr>
   <td>11
   </td>
   <td>ManagerApp sends EEI Object to ShipperApp.
   </td>
  </tr>
  <tr>
   <td>12
   </td>
   <td>ShipperApp sends ITN to ManagerApp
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




<span style="text-decoration:underline;">Methods</span>


<table>
  <tr>
   <td><strong><span style="text-decoration:underline;">Service</span></strong>
   </td>
   <td><strong><span style="text-decoration:underline;">Method</span></strong>
   </td>
   <td><strong><span style="text-decoration:underline;">Client App</span></strong>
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
   <td>ReturnITN (*)
   </td>
   <td>AES
   </td>
   <td>ManagerCEApp
   </td>
  </tr>
  <tr>
   <td>ExporterCE
   </td>
   <td>UpdateEEI
   </td>
   <td>ManagerApp
   </td>
   <td>ExporterApp
   </td>
  </tr>
  <tr>
   <td>AES
   </td>
   <td>ApplyEEI (*)
   </td>
   <td>ManagerApp
   </td>
   <td>AES
   </td>
  </tr>
  <tr>
   <td>ShipperCE
   </td>
   <td>GetTransport
   </td>
   <td>ManagerApp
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


(*) Not SAF Method  

<span style="text-decoration:underline;">Resources</span>



*   Google API Design Guide: [https://cloud.google.com/apis/design/](https://cloud.google.com/apis/design/)
*   AESDirect User Guide (US CBP) [https://www.census.gov/foreign-trade/aes/aesdirect/AESDirect-User-Guide.pdf](https://www.census.gov/foreign-trade/aes/aesdirect/AESDirect-User-Guide.pdf)

## 3.2  Package saf.ce.eu.v1a


TBD

# 4. Customs Import Declaration Engagement (CI)

TBD



