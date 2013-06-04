===============================================================
DIRAC Project, the central project which VMDIRAC belongs to
===============================================================

The DIRAC (Distributed Infrastructure with Remote Agent Control) project is a complete Grid, Cloud, Host and Volunteer solution for a community of users such as the LHCb Collaboration. DIRAC forms a layer between a particular community and various compute resources to allow optimized, transparent and reliable usage.

`A high level overview <https://lhcbweb.pic.es/DIRAC/info/general/diracOverview>`_ gives a general idea
of the DIRAC functionality. A more detailed description of the DIRAC system can be found at this 
`location <https://twiki.cern.ch/twiki/pub/LHCb/DiracProjectPage/DIRAC_CHEP07_mod5.pdf>`_.

The DIRAC Workload Management system realizes the task scheduling paradigm with Generic Pilot Jobs ( or Agents ). 
This task scheduling method solves many problems of using unstable distributed computing resources which are 
available in computing distributed infrastructures. In particular, it helps the management of the user activities in large Virtual Organizations such as LHC experiments. In more details the DIRAC WMS with Pilot Jobs is described 
`here <https://twiki.cern.ch/twiki/pub/LHCb/DiracProjectPage/DIRAC_Pilots_Note.pdf>`_. 

=====================================
VMDIRAC Extension
=====================================

VMDIRAC is the DIRAC extension to integrate Federated Clouds in a transparent maner to the user.
Onces you have a DIRAC instance, you can install and configure a VMDIRAC extension using the DIRAC Configuration Server

-----------------------------------------
VMDIRAC installation instructions [here](https://github.com/ubeda/VMDIRAC/wiki/VMDIRAC-Installation)
-----------------------------------------

-----------------------------------------
VMDIRAC setup overview
-----------------------------------------
The main VMDIRAC setup is concerning to Image and Contextualization management
There are three major sections to setup at DIRAC Configuration Server: 

* Running Pods: 
VMDIRAC defines the Running Pod as a logical abstraction of a particular running conditions. A Running Pod is matching an Image with the corresponding cloud end-point list to run VMs of such Image. 

* Images:
VMDIRAC concept of an Image, is including a boot image and optionally the contextualization of such image. 

* End-points:
A cloud manager has at least one end-point in some API (f.e. OCCI, EC2 or native APIs). An End-point section has all the specific values for the use of a cloud manager end-point.

An Image can be contexteualized:

1) With specific software and setup for running a DIRAC Virtual Machine, including also the necesary software and tools for the specific scientific application.

2) With specific configuration of a particular end-point to submit, including the network configuration like http proxy, DIRAC Site to be aggregated, etc

There are three ways of preparing the context to run a DIRAC Virtual Machine

1) ad-hoc image: ready to run without dynamic contextualization, this image has to be prepared to run in a specific endpoint and a particular DIRAC configuration.

2) golden image and dynamic contextualization: VMDIRAC can manage context images that use a golden image and the necessary information for a particular contextualization method. The use of a golden image allows to simplify the image management, because all the specifics of the endpoint and scientific application environment is in the contextualization part, while the golden image can be distributed to the different IaaS providers without modification, and on the latter contextualization the VM would be deployed
for a particular scientific application environment. 

2.1) HEPiX contextualization: It is the High Energy Physics contextualization approach, using CernVM images and contextualization methods supported by OpenStack and OpenNebula. This CernVM approach can also be used with other scientific applications.
Currently VMDIRAC allows the following HEPiX methods:

2.1.1) HEPiX - OpenNebula: DIRAC image context is included in an ISO context image, which has to be previously upload to the IaaS provider to be mounted by the CernVM init process. The end-point context
is passed to the VM at submission time. VMDIRAC get the parameters from the corresponding end-point
section and set this environment using the OpenNebula context section, creating an on-the-fly ISO image, then
CernVM mounts it and loads the end-point context. 

2.1.2) HEPiX - OpenStack: DIRAC image context is provided by amiconfig tools, sending the scripts in nova
1.1 userdata. End-point context is provided through nova 1.1 metadata, which is specific for each Open-
Stack IaaS end-point and selected on submission time from the DIRAC Configuration Server.

2.2) ssh contextualization: Instead of a golden image depending on the CernVM platform, VMDIRAC also supports
a generic golden image, which can be configured using a ssh contextualization, if an in-bound connectivity is available in the VM for ssh and sftp operations. 

In this manner, a VM golden image is contextualized to deploy DIRAC on multiple IaaS providers, following methods of the industry and research image contextualization, and also considering a generic contextualization valid for any VM images with ssh connectivity.

------------------------------
VMDIRAC Release information:
------------------------------
   
[v0r7]
NEW: endpoint vmPolicy "static" -> slots driven, indicated by maxEndpointInstances, endpoint CS parameter
     endpoint vmPolicy "elastic" -> jobs driven, one by one

NEW: endpoint vmStopPolicy "never"
     endpoint vmStopPolicy "elastic" -> no more jobs + VM halting margin time
CHANGE: Both cases: VMs can be stoped from "Instances Overview" screen: VirtualMachineDB.py in function instanceIDHeartBeat:
Send empty dir just in case we want to send flags (such as stop vm)
TODO: The particular HEPiX method to ask VMs to shootdown from the IaaS site provider site (requirement to be specified by HEPiX)

[v0r6]

NEW: nova-1.1 driver and ssh contextualization method, ready to extend to amiconfig contextualization.

[v0r5]

Multi-endpoint OpenNebula and CloudStack in a fed way. Running-pads, DIRAC-Images and Endpoints scheme.

[v0r4]

FIX: Added missing occi and cloud director files

[v0r3]

NEW: Redesign of VMDirector to allow for more Cloud provider drivers without modifications to the VM core components.
NEW: An image is componed of a bootstrap image and context files. Optionally a context image can be included also.
CHANGE: A CS Cloud Endpoint has all the contextualization and configuration parameters for a specific endpoint
CHANGE: A running Pod contains a DIRAC image, a list of endpoings and the necessary parameters and requirements.

[v0r2]

Initial version of VMDIRAC. It includes support for Occi and Amazon clouds.
    
RFC:
----
The VMDIRAC RFCs are descriptions of proposals for new functionalities which are exposed by the authors to the VMDIRAC development team for comments. The RFC description is maintained and updated in the corresponding VMDIRAC Wiki page. Each new RFC must have a distinct number by which it can be referred to, the author and the date of the first submission. 

The current RFCs:
-------------------

[RFC #1](https://github.com/DIRACGrid/VMDIRAC/wiki/RFC-%231:-Renewal-proxy-for-the-VMs-instead-of-a-cert-%28pub,key%29): Renewal proxy for the VMs instead of a cert (pub,key)
