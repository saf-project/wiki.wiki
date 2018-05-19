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

![](https://github.com/saf-project/wiki/blob/master/UML/ce_uc1.png)

**LegendSequence**
* AES: Automated Export System (CBP US)
* EEI: Electronic Export Information. Information  required by AES to accept shipment.
Also, 
* Transport. Data Object containing transportation details: Carrier Code, Vessel Name, Export Booking Number, etc
* CC : Data Object containing details of the Contract Of Carriage Engagaement
* ITN : Internal Transaction Number. Confirmation number that proves a shipment has been
accepted by AES. This number is unique for every shipment and must be provided to the U.S. Customs
and Border Protection (CBP) at the port of export.


**Method Invocations**



* dfdgege

## saf.ce.mgr

## saf.ce.exp

## saf.ce.shp




## Resources
* Google API Design Guide:  https://cloud.google.com/apis/design/
* AESDirect User Guide (US CBP) https://www.census.gov/foreign-trade/aes/aesdirect/AESDirect-User-Guide.pdf


# 3. Customs Import Declaration Engagement (CI)
## Scope

## Use Cases




![Use Case 1. USA ESA](dddgg)



## saf.si.mgr

## saf.si.cus

## saf.ci.con

## Resources
