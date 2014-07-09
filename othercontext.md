##### 1 ad-hoc image 
Ready to run without dynamic contextualization, this image has to be prepared to run in a specific Endpoint and a particular DIRAC configuration. More of [ad-hoc in FAQs.](https://github.com/DIRACGrid/VMDIRAC/wiki/FAQs#in-order-to-install-my-software-stack-i-have-to-do-wget-first-and-then-run-a-python-script-that-install-it-on-the-machine-and-finally-launch-the-command-to-run-my-simulations-is-this-possible-with-vmdirac-cloud-scheme)

##### 2 golden image and dynamic contextualization
Image and Endpoint context is automatically configured by VMDIRAC. Therefore, a single "golden" image can be distributed to all the Endpoints.

##### 2.1 HEPiX contextualization 
It is the High Energy Physics contextualization approach, using CernVM images and contextualization methods supported by OpenStack and OpenNebula. This CernVM approach can also be used with other scientific applications.
Currently VMDIRAC allows the following HEPiX methods:

###### 2.1.1 HEPiX - OpenNebula
DIRAC image context is included in an ISO context image, which has to be previously upload to the IaaS provider to be mounted by the CernVM init process. The end-point context
is passed to the VM at submission time. VMDIRAC get the parameters from the corresponding end-point
section and set this environment using the OpenNebula context section, creating an on-the-fly ISO image, then
CernVM mounts it and loads the end-point context. 

###### 2.1.2 HEPiX - OpenStack
DIRAC image context is provided by amiconfig tools, sending the scripts in nova
1.1 userdata. End-point context is provided through nova 1.1 metadata, which is specific for each Open-
Stack IaaS end-point and selected on submission time from the DIRAC Configuration Server.

##### 2.2 ssh contextualization
Instead of a golden image depending on the CernVM platform, VMDIRAC also supports
a generic golden image, which can be configured using a ssh contextualization, if an in-bound connectivity is available in the VM for ssh and sftp operations. 
