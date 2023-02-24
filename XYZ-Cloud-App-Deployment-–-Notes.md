
# XYZ Cloud App Deployment

## Overview
XYZ is an on-prem shop that exhibits many of the problems we’ve all faced running on prem infrastructure. This document serves as a reference for the solution Liatrio will build and deploy for them.

## Requirements
* REST endpoint that returns a JSON payload of current timestamp and a message
* App must be deployed into a Kubernetes cluster in a public cloud
* Provisioning of the cluster and app deployment are defined in code
* All code to a public repo
* README w/how to run, what is running and cleanup
* Single command to launch the environment and deploy app
* App is portable to other public cloud environments
* Automated tests to validate the environment

## Considerations
I will need to build an app to serve this response. I am going to err on the side of keeping this project as simple as possible so I will likely utilize Python/Nodejs for the actual app itself... Since the task specifies that the app must be deployed to k8s, I won't just use an API Gateway or just have a [web server return the payload as a response](https://gist.github.com/simlegate/75b18359316cc33d8e20).  I will use AWS and Terraform to provision the infrastructure itself. I will need a way to check the state of the infra to know when the cluster is ready and available to deploy the app to. I will then need a process to deploy and test it. 

### Questions
Is the single command requirement intended to be a sort of wrapper script for the infra provisioning + code deployment?

What is the best tool to orchestrate the deployment process? GitHub Actions? ArgoCD _in_ a GH Action 🤔

### Stretch Goals
* Create a feature that can be deployed at the time of demo, then rolled back
* No use of 3rd party tf modules
* No local environment at all?
* PR commenter

### Steps
1. Create AWS Account, add keys as GH secret
1. Create a simple hello world app
1. Provision encrypted s3 bucket for state file
1. Store bucket credentials as GH secret
1. Wire up GH Action to TF init/plan
1. Define cluster in TF
1. Create cluster on merge (note duration)
1. Comment out cluster, test destroy (note duration) and recreate
1. Add GH action for deployment into cluster
1. Deploy the app
1. Add linting and testing (tfsec/sonar?)
1. Document secrets etc for environment replication
1. Test documentation by forking repo and testing

### Timeline
Feb 20 - AM – No code, plan out and pseudocode env (this doc)

         PM – Get accounts set up, start writing app

Feb 21 – AM – Build out Environment, Actions Pipelines

         PM – Testing, Documentation, Presentation

Feb 22 – AM – GitHub Actions Pipelines

         PM – Deployment conceptualization, documentation

Feb 23 – AM – Evaluate and implement deployment

         PM – Finalize deployment, Documentation and Presentation

Feb 24 10 AM PT – Present project! Link to [Slide Deck](https://docs.google.com/presentation/d/1W6peR1nmccTJSiWKmPXNyLrmiApSNjXsRaBaLljjNhE/edit?usp=sharing)