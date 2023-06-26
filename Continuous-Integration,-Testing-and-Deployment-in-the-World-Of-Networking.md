#Introduction

Apstra's intent-based networking permits network admins to bring the cloud-like experience to Datacenter Administration. The terraform provider for Apstra permits the Infrastructure as Code approach. Integrating git with a terraform cloud instance that talks to Apstra permits the users to have an automated deployment process, very similar to how software gets tested and deployed today.

#Rationale 

Apstra Intent-Based Networking allows network admins to concern themselves with the details of the configs in switches, instead focusing on the outcome they would like to see on the network. 

## What Infrastructure As Code buys you
The Terraform Provider for Apstra builds on the Apstra API. With the terraform provider in place, now the network outcomes that are sought can be expressed as a yaml file. Expressing infrastructure changes as code opens the door to a whole new way of managing the datacenter networks.
- Changes can be expressed as yaml files as opposed to a series of screenshots 
- Changes can be recorded and tracked on standard code repositories such as github
- Standard software engineering practices such as Pull Requests and Merges can be used to review changes before they are made

## What Github + Terraform Cloud + Apstra buys you

In a word, Continuous Integration and Deployment.

The big difference between how software gets deployed these days and how networking changes are made is the speed of change.
Software changes, assuming that the change passes the automated tests, are near-instantaneous. A fix can be pushed out to a branch, a Pull Request created, reviewed and when the merge is made automatically deployed.

Network changes on the other hand tend to be less smooth 


