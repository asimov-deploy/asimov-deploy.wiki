
The agents communicates with the central deploy server through a HTTP API. 

1. First the agents needs to register with the deploy server, this is done through the heartbeat that 
agents send to the central deploy server. 

The agents do this by regularly sending a heartbeat to **http://url.to.deploy.web.server/agent/heartbeat** 
```json
{
  "name": "agentName", // required
  "url": "http://my.agent.url:21233", // required
  "apiKey": "secret key needed to perform operations on this agent", // required
  "version": "agent version string", // optional
  "configVersion": 123  // optional 
  "loadBalancerState": {   // loadBalancerState is optional
     "enabled": true,  // enabled == true means agent server is active & available
     "connectionCount": 1213,
     "serverId": "some string" // optional, id of server in loadbalancer
  } 
}
```