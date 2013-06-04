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

RFC #1: `Renewal proxy for the VMs instead of a cert (pub,key) <https://github.com/DIRACGrid/VMDIRAC/wiki/RFC-%231:-Renewal-proxy-for-the-VMs-instead-of-a-cert-%28pub,key%29>`_

RFC #2: `System wide message about DIRAC outage <https://github.com/DIRACGrid/DIRAC/wiki/RFC-%231---System-wide-message-about-DIRAC-outage>`_
