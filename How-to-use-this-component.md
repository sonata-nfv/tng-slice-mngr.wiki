This page shows the processes to create, get and remove a Network Slice Template (NST) and to instantiate, get, terminate and delete Network Slice Instance (NSI) based on the previous NST. The following guide uses the [tng-cli](https://github.com/sonata-nfv/tng-cli) component (commands) as it is less intuitive than the [tng-portal](https://github.com/sonata-nfv/tng-portal) component (the GUI created for the SONATA SP).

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

**AUTHOR'S NOTE**
*The following steps use the second example presented rpeviously.
*Another important point, in the following commands you must substitute <SP_URL> for you own url where the SP is located (i.e. http://localhost).
* The following steps use the tng-cli component, use "tng-cli -h" to learn about the possible options.

### **Step 1: Upload the NST to the SONATA Service Platform**
Once the NST is ready, let's create a NetSlice Template by simply using the following command:

      tng-cli -u <SP_URL> slice -c ./NST_examples/3subnets_nst.json

To check if the previous NST is uplaoded, use one of the following commands:
* To GET ALL existing NSTs

      tng-cli -u <SP_URL> slice --template

For more details of each NST, use this other command:
* To GET a SINGLE NST

      tng-cli -u <SP_URL> slice --template -g <nst_uuid>

### **Step 2: Instantiating a NST and creating a Network Slice Instance (NSI)**
To create a NSI based on the previous NST, use the following command:

      tng-cli -u <SP_URL> slice -i <nst_uuid> -n <nsi_name> -d <nsi_description>

### **Step 3: Check if the NSI is deployed or not**
To check if the previous NSI has been created, use one of the following commands:
* To GET ALL existing NSIs

      tng-cli -u <SP_URL> slice --instance

For more details of each NSI, use this other command:
* To GET a SINGLE NSI

      tng-cli -u <SP_URL> slice --instance -g <nsi_uuid>

### **Step 4: Terminate a Network Slice Instantiation**
Similar to the command to instantiate, to terminate a NSI, simply look for its uuid value and use the following command:

      tng-cli -u <SP_URL> slice -t <nsi_uuid>

Use step 3 commands to check its status becomes "TERMINATED".

### **Step 5: Remove a NST object from the database**
To fully remove a NST object, use the following command (make sure all its related NSIs are removed or this action will not be carreid on):

      tng-cli -u <SP_URL> slice -r <nst_uuid>
