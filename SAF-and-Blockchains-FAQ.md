Q1: Practically at the moment there are two competing technologies : 
Microservices (APIs)  with Google behind  and DLT - Distributed Ledger (blockchains) with Ethereum Foundation, and IBM  behind.
Parts of SAF relating to automation using  “engagement chains”, standard message definitions , integration with TOS, Customs Systems, etc can be implemented using both microservices  and blockchains?


A1:Correct

***

Q2: But SAF doesn't stop here. It suggests one unified standard communication protocol based on  “gRPC”, so applications in SAF can establish engagement chains any time, behave like a ‘plug and play” devices in PC or USB drives. Is it fine with Microservices technology and blockchains?


A2: Correct for Microservices, but not 100% correct for blockchains.


***

Q3: Now consider a blockchain. Can  blockchain  decentralized application DApp be a SAF Application?  


A3:Yes, DApp can perform as SAF application and DApp front end can communicate with other SAF applications using gRPC. In this case it  can breach barrier between two blockchains using SAF nicely  - no problem. 

***


Q4: What is the issue? Why not 100%?


A4: The issue is that blockchain DApps suppose to communicate with each other using blockchain internal communication by invoking methods in the “smart contracts”. They are not meant to communicate with each other using gRPC. Besides,  it looks like DApp backend, which is blockchain, doesn't bring any benefits to SAF.

***

Q5: Shall we forget about blockchains when we talk about SAF and concentrate on Microservices only? 


A5 :Not exactly. Firstly, SAF can benefit from the blockchains. Making SAF Applications DApps make sense.For example,when it comes to deposits or payments, they can be processed in the blockchain using crypto (provided that both SAF Applications are DApps in the same blockchain.Secondly, in case if trials to develop entire logistics chain in one particular blockchain (is it possible?) persist, the blockchain can  use SAF “engagement chains” ,  standard message definitions, etc without the gRPC part. The subject needs to be studied further.
