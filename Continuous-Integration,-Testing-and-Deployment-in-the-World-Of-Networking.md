# Introduction

Apstra's intent-based networking permits network admins to bring the cloud-like experience to Datacenter Administration. The terraform provider for Apstra permits the Infrastructure as Code approach. Integrating git with a terraform cloud instance that talks to Apstra permits the users to have an automated deployment process, very similar to how software gets tested and deployed today.

# Rationale - What does Apstra, Terraform and Github working in tandem enable?


## What Apstra enables
Apstra Intent-Based Networking liberates network admins from concerning themselves with the details of the configs in switches, instead focusing on the outcome they would like to see on the network. It is also API driven, which makes it possible to build integrations on top of it.


## What Terraform for Apstra enables

The Terraform Provider for Apstra builds on the Apstra API. With the terraform provider in place, now the network outcomes that are sought can be expressed as a yaml file. Expressing infrastructure changes as code opens the door to a whole new way of managing the datacenter networks.
* Changes can be expressed as [HCL (Hashicorp Config Language)](https://github.com/hashicorp/hcl) files as opposed to a series of screenshots 
* Changes can be recorded and tracked on standard code repositories such as github
* Standard software engineering practices such as Pull Requests and Merges can be used to review changes before they are made
* Network deployments can be integrated into application deployments seamlessly
  * Application deployments already use Terraform. 
  * The networking components needed for the application deployments can roll forwards alongside the application deployments seamlessly
* Operators can easily duplicate work
  * "Make me a vnet that looks like vnet_prod_1 but with a different vlan" is a matter of duplicating the relevant section of Infrastructure config and making changes, as opposed to going through the UI steps again.

There is a subtle condition that all operators would need to share a common terraform state. This problem is handily solved by sharing a common backend in TF and/or using a solution such as Terraform Cloud or Atlantis.

## What Github + Terraform + Apstra enables

Continuous Integration and Deployment.

The big difference between how software gets deployed these days and how networking changes are made is the speed of change.
Software changes, assuming that the change passes the automated tests, are near-instantaneous. A fix can be pushed out to a branch, a Pull Request created, reviewed and when the merge is made, automatically deployed.

Between Github, Terraform and Apstra, matching automation can be created to deliver Continuous Integration, Testing and Deployment to the networking world

![newgitapstra-GitTFAPstra drawio (3)](https://github.com/Juniper-SE/git-apstra-done/assets/2322011/b9d17ba7-0e91-40cc-9a84-956c9c3420ea)

- The green network admin wishes to make a change to the network. They express this change as a Terraform config, and create a Pull Request, requesting a review from the blue network admin.

- The github actions are programmed to run "terraform plan" on the proposed change. This runs in a Terraform Cloud instance.

- The blue network admin, in addition to the the proposed config can also see the terraform plan, and then approve (or reject it)

- Upon approval and a successful merge, the github actions deploy the change into Apstra

Note that this is only the very basic case. 

Just as easily, as shown below, one could have a situation where upon a Pull Request, the Github Actions deploy into a testing environment, automatically execute tests and update the  results to the PR. This would afford an extra level of comfort. 


![newgitapstra-GitTFApstraTestEnv drawio (1)](https://github.com/Juniper-SE/git-apstra-done/assets/2322011/cc331d09-a346-487f-8cff-e34281150520)



