SAF-API Guide
Current Version: 2018-05-19


# 1. Introduction

# 2. Customs Export Declaration Engagement (CE)

## Scope

Start Event: Exporter filled Customs Export Declaration for a shipment

End Event:   Exporter and Shipper received confirmation that the shipment has ben accepted by Customs


## Use Cases

### Use Case: UC.CE.1 - Customs Export Declaration in USA

**Sequence Diagram**

![](https://github.com/saf-project/wiki/blob/master/UML/ce-uc1.png)

**Legend**
* AES: Automated Export System (CBP US)
* EEI: Electronic Export Information. Information  required by AES to accept shipment.
Also, CE Engagement Data Object
* Transport. Data Object containing transportation details: Carrier Code, Vessel Name, Export Booking Number, etc
* CcObject : Data Object containing details of the Contract Of Carriage Engagement
* ITN : Internal Transaction Number. Confirmation number that proves a shipment has been
accepted by AES. This number is unique for every shipment and must be provided to the U.S. Customs
and Border Protection (CBP) at the port of export.


**Method Invocations**

<table>
  <tr>
   <td><strong>#</strong>
   </td>
   <td><strong>SAF Package</strong>
   </td>
   <td><strong>Interface</strong>
   </td>
   <td><strong>Method</strong>
   </td>
   <td><strong>Parameters</strong>
   </td>
   <td><strong>Output</strong>
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>saf.ce.us.v1a
   </td>
   <td>Manager
   </td>
   <td>CreateEEI
   </td>
   <td>CreateEEIRequest
   </td>
   <td>EEI
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>saf.ce.us.v1a
   </td>
   <td>Shipper
   </td>
   <td>GetTransport
   </td>
   <td>TransportRequest
   </td>
   <td>saf.Empty
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>saf.cc.v1a
   </td>
   <td>Manager
   </td>
   <td>GetCCObject
   </td>
   <td>CCObjectRequest
   </td>
   <td>saf.Empty
   </td>
  </tr>
  <tr>
   <td>4
   </td>
   <td>saf.cc.us.v1a
   </td>
   <td>Shipper
   </td>
   <td>ReturnCCObject
   </td>
   <td>CCObect
   </td>
   <td>saf.Empty
   </td>
  </tr>
  <tr>
   <td>5
   </td>
   <td>saf.cc.us.v1a
   </td>
   <td>Shipper
   </td>
   <td>ReturnTransport
   </td>
   <td>Transport
   </td>
   <td>saf.Empty
   </td>
  </tr>
  <tr>
   <td>6
   </td>
   <td>*
   </td>
   <td>
   </td>
   <td>ApplyEEI
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>7
   </td>
   <td>*
   </td>
   <td>
   </td>
   <td>Return ITN
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>8
   </td>
   <td>saf.ce.us.v1a
   </td>
   <td>Exporter
   </td>
   <td>UpdateEEI
   </td>
   <td>EEI
   </td>
   <td>saf.Empty
   </td>
  </tr>
  <tr>
   <td>9
   </td>
   <td>saf.ce.us.v1a
   </td>
   <td>Shipper
   </td>
   <td>UpdateEEI
   </td>
   <td>EEI
   </td>
   <td>saf.Empty
   </td>
  </tr>
  <tr>
   <td>10
   </td>
   <td>saf.cc.v1a
   </td>
   <td>Manager
   </td>
   <td>UpdateITN
   </td>
   <td>ITN
   </td>
   <td>saf.Empty
   </td>
  </tr>
</table>

> *  AES doesn't  support SAF interface yet 👎, therefore service exposing Manager (CE) interface
communicates with AES using CBP Proprietary or ANSI X.12 performing as a 'facade' for AES.


## Resources
* Google API Design Guide:  https://cloud.google.com/apis/design/
* AESDirect User Guide (US CBP) https://www.census.gov/foreign-trade/aes/aesdirect/AESDirect-User-Guide.pdf


# 3. Customs Import Declaration Engagement (CI)
## Scope

## Use Cases



## Resources
