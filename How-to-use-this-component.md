This page describes the processes to create, get and remove a Network Slice Template (NST) and also to create/instantiate, get, terminate and delete a Network Slice Instance (NSI) based on the previous NST.

**AUTHOR'S NOTE**
*Pay attention to the uuids of the json_responses presented and the curls done right after to see the realtionship between all the objects created.

### **Step 0: Create a Network Slice Template**
You can write your Network Slice Template descriptor using either yaml or json. Fill in the NST information by adding the Network Services (NSs) information (**check the services are uploaded in your SP with the right name/vendor/version**) to be used and finally, define the Virtual Link Descriptors (VLDs) to link the previous NSs among them.

A the current NST structure developed for the 5GTango project is divided in **3 sections**:
1. Network Slice Template Information: name, version, author and ohter necessary information to manage these objects.
1. List of Network Services composing the NST: make sure that any NS within this list is available in the SONATA SP you are going to use. In this section you can define some characteristics; **"is-shared"** allows the NS to be [shared](https://github.com/sonata-nfv/tng-slice-mngr/wiki/Network-Service-Sharing) with other NSTs using that same NS , **"sla-name" / "sla-ref"** allow to assign an existing sla to each NS (please see the [SLA manager](https://github.com/sonata-nfv/tng-sla-mgmt/wiki) information for more information).
1. List of links to interconnect the previous NSs: you are free to interconnect them however you need and always based on the number of connections points that each NS has. Here you can define if the VL is a management linke ("mgmt-network"), the type to of network to create within the VIM ("type" = E-LAN, E-Line and E-TREE).

For a better understanding of all the rpesented information, there are two examples available in this wiki:
* **The most basic NST** (https://github.com/sonata-nfv/tng-slice-mngr/blob/master/NST_examples/1subnet.json): Composed by only one NS, there are no VLD and any other section to configure. The **result** will be the instantiation of the used service which has 3 VNFs linked among them.

* **A more complete NST** (https://github.com/sonata-nfv/tng-slice-mngr/blob/master/NST_examples/3subnets_nst.json): Composed with 3 NSs linked among them. In order to simplify the process to understand the slicing concepts, the 3 NSs are exactly the same. The **result** of instantiating this NST will be a set of 9 VNFs (3 per NS) linked among them.

From here on, you can either try the previous examples or try to reate new NSTs using your own Network Service Descriptors (remember to upload them before the NST).


### **Step 1: Create and ask for a Network Slice Template**
Once the NST is ready, let's create a NetSlice Template by simply using the following command:

      tng-cli

To check if the previous NST has been created, use one of the following commands:
* To GET ALL existing NSTs

      tng-cli

* To GET a SINGLE NST

      tng-cli

### **Step 2: Check the NST is created and create a NSI**
To create a NSI based on the previous NST, use the following command:

      tng-cli

For example, if the uuid of the created NST woudl be e7ccef1b-a4eb-4437-9aad-3170eeebf43f, the command to use would be:
      tng-cli

### **Step 3: Check if the NSI is deployed or not**
To check if the previous NSI has been created, use one of the following commands:
* To GET ALL existing NSIs

      tng-cli

* To GET a SINGLE NSI

      tng-cli

### **Step 4: Terminate a Network Slice Instantiation**
Similar to the command to instantiate, to terminate a NSI, simply look for its uuid value and use the following command:

      tng-cli

Use step 3 commands to check its status becomes "TERMINATED".

### **Step 5: Remove NSI object from the database**
In case a NSI has to be compeltely removed, use this command:

      tng-cli

### **Step 6: Remove a NST object from the database**
To fully remove a NST object, use the following command:

      tng-cli
