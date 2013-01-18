# What is Asimov Deploy?
Asimov Deploy is a deploy tool that tries to make it easy to update applications and web sites on multiple servers through a simple web UI. Lets say you have a production environment with about 5-30 (or more) servers, each running one or more web sites or backend services and applications. Asimov will provides a dashboard that lists all applications, their version and status for each machine. Through this dashboard you will able to update individual applications, control the load balancer and execute application warm up & verify scripts. 

# Getting Started
See the page for quick start [[Getting Started]].

# Architecture
Asimov Deploy consists of a centralized Deploy UI that aggregate information from all the [[Deploy Agents]]. Deploy UI actions are always delegated to a specific deploy agent that perform the actual deployment locally on the machine where the deploy agent is installed.   

[[images/architecture-diagram1.png]] 

## Deploy UI
The Deploy UI is simple node web server that hosts a singe page HTML UI. The Deploy UI require minimal config and setup to install as all id does is aggregate and delegate to agents that have reported in. It does not use any persisted storage. When the Deploy UI starts it does not know any agents yet, it will register agents in memory when agent heartbeats are received. 

## Deploy Agent
Deploy Agents have a HTTP API that is used by the Deploy UI. The Deploy Agent also makes outgoing calls to the Deploy UI to notify state changes and other events of interest. When a user loads the deploy dashboard the Deploy UI web server will request a list of [[Deploy units]] from all agents. Similarly when a user opens the select version dialog on a deploy unit a request is made to the specific agent requesting available versions for the specific deploy unit. Most of the functionality is thereby delegated to the deploy agent. To determine what can be deployed, what versions can deployed, how to deploy, the status of the deploy units, the deploy history, etc. is all controlled by the deploy agent. 

### Deploy Agent Configuration
Deploy agents require one or more json configuration files that define what applications or web sites it can deploy, where new versions can be found, and how to deploy the specific deploy unit. 

Example: 
    

  