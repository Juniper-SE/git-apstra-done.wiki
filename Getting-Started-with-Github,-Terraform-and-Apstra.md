# Introduction

The Terraform provider for Apstra [available here](https://registry.terraform.io/providers/Juniper/apstra/latest), enables terraform users to automate Apstra.

Integrating Terraform Cloud and Github allows users to incorporate CI/CD concepts into their network provisioning workflow, enabling a more cloud-like experience to managing their datacenter. 
This repo provides sample code that can be used to automate Apstra via github and terraform

#Apstra Instance

For this an internet-accessible Apstra will be needed. This could be via Apstra Cloud Labs (https://cloudlabs.apstra.com/) or your own Apstra installation. If you would like access to Apstra for this lab please contact your Juniper account team.

#Setting up Terraform Cloud

Login to Terraform Cloud. If you have a Github account, that can be used to login to Terraform Cloud as well.
After logging into Terraform Cloud.
## Create a Terraform Cloud Workspace. Choose API driven Workflow
<img width="1615" alt="APIDrivenWorkflow" src="https://github.com/Juniper-SE/git-apstra-done/assets/2322011/cc03661c-de5f-41fa-b456-85a6e5962c88">

## Create Environment Variables for the Apstra URL, Username and Password
<img width="2995" alt="SetupEnvVarsInTFCloud" src="https://github.com/Juniper-SE/git-apstra-done/assets/2322011/4755e594-0925-4a2b-9564-11ac56f1f9dc">
This step is for downstream connections from Terraform To Apstra

## Generate a TF Token
This step will permit Github to execute actions in Terraform Cloud as the user
<img width="2185" alt="GenerateTFToken" src="https://github.com/Juniper-SE/git-apstra-done/assets/2322011/0c717d11-9c65-4f94-916b-ea10f3ca72bd">

# Setting up Github

## Clone The Repo

<img width="1759" alt="CloneRepo" src="https://github.com/Juniper-SE/git-apstra-done/assets/2322011/353f7bfc-d313-4684-a99f-8f7d701ab5c6">

<img width="1762" alt="CloneRepo2" src="https://github.com/Juniper-SE/git-apstra-done/assets/2322011/aa1a4722-399e-49e0-93ff-74973722aaf5">

The repo can be private or public

