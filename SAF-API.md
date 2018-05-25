SAF-API Guide
Current Version: 2018-05-19


# 1. Introduction


What is SAF API


![](https://github.com/saf-project/wiki/blob/master/UML/saf_er.png)


![](https://github.com/saf-project/wiki/blob/master/images/interfaces_1.png)



![](https://github.com/saf-project/wiki/blob/master/images/interfaces_2.png)
# 2. Customs Export Declaration Engagement (CE)

## Scope

Start Event: Exporter filled Customs Export Declaration for a shipment

End Event:   Exporter and Shipper received confirmation that the shipment has ben accepted by Customs


## Use Cases

### Use Case: UC.CE.1 - Customs Export Declaration in USA

**Sequence Diagram**

![](https://github.com/saf-project/wiki/blob/master/UML/ce_uc1.png)

**Legend**
* AES: Automated Export System (CBP US)
* EEI: Electronic Export Information. Information  required by AES to accept shipment.
Also, CE Engagement Data Object
* Transport. Data Object containing transportation details: Carrier Code, Vessel Name, Export Booking Number, etc
* CcObject : Data Object containing details of the Contract Of Carriage Engagement
* ITN : Internal Transaction Number. Confirmation number that proves a shipment has been
accepted by AES. This number is unique for every shipment and must be provided to the U.S. Customs
and Border Protection (CBP) at the port of export.


**Methods**


<table>
  <tr>
   <td><strong>Step #</strong>
   </td>
   <td>2
   </td>
   <td>3
   </td>
   <td>4
   </td>
  </tr>
  <tr>
   <td><strong>Method Name</strong>
   </td>
   <td>CreateEngagaement
   </td>
   <td>GetTransport
   </td>
   <td>GetTransport
   </td>
  </tr>
  <tr>
   <td><strong>Client Application</strong>
   </td>
   <td>ExporterApp
   </td>
   <td>ManagerCEApp
   </td>
   <td>ShipperApp
   </td>
  </tr>
  <tr>
   <td><strong>Server Application</strong>
   </td>
   <td>ManagerCEApp
   </td>
   <td>ShipperApp
   </td>
   <td>ManagerCCApp
   </td>
  </tr>
  <tr>
   <td><strong>Parameter</strong>
   </td>
   <td>EEI
   </td>
   <td>Shipment
   </td>
   <td>Shipment
   </td>
  </tr>
  <tr>
   <td><strong>Return</strong>
   </td>
   <td>saf.Empty
   </td>
   <td>saf.Empty
   </td>
   <td>saf.Empty
   </td>
  </tr>
  <tr>
   <td><strong>Service Package</strong>
   </td>
   <td>saf.ce.us.v1a
   </td>
   <td>saf.ce.us.v1a
   </td>
   <td>saf.cc.v1a
   </td>
  </tr>
  <tr>
   <td><strong>Service Name</strong>
   </td>
   <td>ManagerCE
   </td>
   <td>ShipperCE
   </td>
   <td>ManagerCC
   </td>
  </tr>
  <tr>
   <td><strong>Engagement</strong>
   </td>
   <td>CE
   </td>
   <td>CE
   </td>
   <td>CC
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Step #</strong>
   </td>
   <td>5
   </td>
   <td>6
   </td>
   <td>7
   </td>
  </tr>
  <tr>
   <td><strong>Method Name</strong>
   </td>
   <td>ReturnTransport
   </td>
   <td>ReturnTransport
   </td>
   <td>ApplyEEI
   </td>
  </tr>
  <tr>
   <td><strong>Client Application</strong>
   </td>
   <td>ManagerCCApp
   </td>
   <td>ShipperApp
   </td>
   <td>ManagerCEApp
   </td>
  </tr>
  <tr>
   <td><strong>Server Application</strong>
   </td>
   <td>ShipperApp
   </td>
   <td>ManagerCEApp
   </td>
   <td>AES
   </td>
  </tr>
  <tr>
   <td><strong>Parameter</strong>
   </td>
   <td>Transport
   </td>
   <td>Transport
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td><strong>Return</strong>
   </td>
   <td>saf.Empty
   </td>
   <td>saf.Empty
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td><strong>Service Package </strong>
   </td>
   <td>saf.cc.v1a
   </td>
   <td>saf.ce.us.v1a
   </td>
   <td>N/A (*)
   </td>
  </tr>
  <tr>
   <td><strong>Service</strong>
   </td>
   <td>ShipperCC
   </td>
   <td>ManagerCE
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td><strong>Engagement</strong>
   </td>
   <td>CC
   </td>
   <td>CE
   </td>
   <td>CE
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Step #</strong>
   </td>
   <td>8
   </td>
   <td>9
   </td>
   <td>10
   </td>
   <td>11
   </td>
  </tr>
  <tr>
   <td><strong>Method Name</strong>
   </td>
   <td>ReturnITN
   </td>
   <td>UpdateEEI
   </td>
   <td>UpdateEEI
   </td>
   <td>UpdateITN
   </td>
  </tr>
  <tr>
   <td><strong>Client Application</strong>
   </td>
   <td>AES
   </td>
   <td>ManagerCEApp
   </td>
   <td>ManagerCEApp
   </td>
   <td>ShipperApp
   </td>
  </tr>
  <tr>
   <td><strong>Server Application</strong>
   </td>
   <td>ManagerCEApp
   </td>
   <td>ExporterApp
   </td>
   <td>ShipperApp
   </td>
   <td>ManagerCCApp
   </td>
  </tr>
  <tr>
   <td><strong>Parameter</strong>
   </td>
   <td>N/A
   </td>
   <td>EEI
   </td>
   <td>EEI
   </td>
   <td>ITN
   </td>
  </tr>
  <tr>
   <td><strong>Return</strong>
   </td>
   <td>N.A
   </td>
   <td>saf.Empty
   </td>
   <td>saf.Empty
   </td>
   <td>saf.Empty
   </td>
  </tr>
  <tr>
   <td><strong>Service Package</strong>
   </td>
   <td>N/A
   </td>
   <td>saf.ce.us.v1a
   </td>
   <td>saf.ce.us.v1a
   </td>
   <td>saf.cc.v1a
   </td>
  </tr>
  <tr>
   <td><strong>Service Name</strong>
   </td>
   <td>N/A
   </td>
   <td>ExporterCA
   </td>
   <td>ShipperCA
   </td>
   <td>ManagerCC
   </td>
  </tr>
  <tr>
   <td><strong>Engagement</strong>
   </td>
   <td>CE
   </td>
   <td>CE
   </td>
   <td>CE
   </td>
   <td>CC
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
