# What is Asimov Deploy?
Asimov Deploy is a deploy tool that tries to make it easy to update applications and web sites on multiple servers through a simple web UI. Lets say you have a production environment with about 5-30 (or more) servers, each running one or more web sites or backend services and applications. Asimov will provides a dashboard that lists all applications, their version and status for each machine. Through this dashboard you will able to update individual applications, control the load balancer and execute application warm up & verify scripts. 

# Getting Started
See the page for quick start [[Getting Started]]

# Architecture
Asimov Deploy consists of a centralized Deploy UI that aggregate information from all the [[Deploy Agents]]. Deploy UI actions are always delegated to a specific deploy agent that perform the actual deployment locally on the machine where the deploy agent is installed.   

[[images/architecture-diagram1.png]] 
  

  