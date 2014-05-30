##Overview

1. Get a grid certificate
1. Register with the EGI Federated Cloud testbed VO
1. Prepare your workspace
1. Create a VM
1. Log in to your VM
1. Destroy your VM

##Detailed instructions

###Get a grid certificate
For UK users, instructions are available on the UK **National Grid Service** (NGS) Certification Authority (CA) Website: https://ca.grid-support.ac.uk/ There are also more detailed instructions on the [GridPP wiki](https://www.gridpp.ac.uk/wiki/Grid_user_crash_course#Getting_a_grid_certificate).

**Note**: you will need to install your certificate in your web browser. We recommend Mozilla Firefox.

###Register with the EGI Federated Cloud testbed VO
In order to use the EGI Federated Cloud, you need to be a member of a Virtual Organisation (VO) that has access to Federated Cloud resources. VOs can be registered with the FedCloud, but for now we'll use the "testbed" VO `fedcloud.egi.eu` which gives you six months to experiment with what's on offer.

To join the `fedcloud.egi.eu` VO, submit a request [here](https://perun.metacentrum.cz/perun-registrar-cert/?vo=fedcloud.egi.eu).

**Note**: the SHA public key you can provide on this form can be used to log in to Virtual Machines (VMs) you create in the steps below. However, it is also possible to ship a public key when you create a VM.

###Prepare your workspace
For now, the FedCloud lets you manage Virtual Machines (VMs) via a command line interface. Your workspace/environment will need to be able to do two things:

* Generate VOMS proxies;
* Submit OCCI commands via the `occi` command line tool.

##Useful links

* [The EGI Federated Cloud FAQ](https://wiki.egi.eu/wiki/Fedcloud-tf:Users:FAQ).