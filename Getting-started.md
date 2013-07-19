## Installing the deploy web server

- Install [node.js](http://nodejs.org/)
- Open a command prompt and create a directory where you want to install the deploy ui web server.  
- Install via npm (node.js package module tool)
 
```bash
npm install asimov-deploy-ui 
./node_modules/.bin/asimov-deploy-ui-init
```

- Start the deploy web server

```bash
node app.js
```

### Configuration
Open the config.json file in the root of the installation directory.
```json 
{
	"name": "Deploy UI",
	"port": 3333,
	"session-secret": "adssaer32t24f23423",
	"enable-demo": false,
	"auth-anonymous": false,
	"auth-local": {
		"users": [
			{ "username": "deploy", "password": "secret" }
		]
	},
	"auth-google": {
		"emails": [ "some_user_email_change_this@gmail.com" ]
	}
}
```
Here you can change port and authentication options. If you only want to use local users defined under "auth-local" remove the "auth-google" option. Likewise if you only want to use google accounts remove the "auth-local" property. Specify users or google account emails that should be allowed to use the deploy ui. 

### Run as service on Windows
- Download [NSSM](http://nssm.cc/)
- Open an administrator console in the installation directory. Run:
```
nssm install AsimovDeploy.UI 
```

[[images/nssm.png]]
* Application: locate node.exe
* Options: Full path to app.js in the root directory of the installation (screenshot says server.js which is wrong). 

### Run as a service on Linux
There  are many ways to run node as a service on Linux/unix systems, here are a few links:

- [Run node.js as background deamon using forever](http://labs.telasocial.com/nodejs-forever-daemon/)
- [init.d script for CentOS](https://gist.github.com/nariyu/1211413)
- [Node.js as a service on Ubuntu](http://kvz.io/blog/2009/12/15/run-nodejs-as-a-service-on-ubuntu-karmic/)

## Installing a Deploy Agent
The distribution zip file contains a zip file named Asimov.WinAgent-v*, extract this zip file to an installation folder on the machine where you wish to deploy applications. 

### Configuring the deploy agent
The installation directory where you unziped the agent should contain a ConfigFiles folder containing a single file named config.empty.json. Rename this file to config.json. 

Minimal config file: 
```json
{
   "WebPort":                 21233, 
   "DataFolder":              "Data",
   "HeartbeatIntervalSeconds": 10,
   "NodeFrontUrl":            "http://localhost:3333",
   "ConfigVersion":           1,

   "PackageSources":  {
      "Builds":  { "Type": "FileSystem", "Uri": "file://some-file-share/drops" }
    },

   "Units" : [
      {
         "Name": "MyApp",
         "Type": "WindowsService",

         "PackageInfo": { "Source": "Builds" }
      }
   ]

}
```


### Running the deploy agent
```
AsimovDeploy.WinAgent.exe install -username:Domain\username -password:somepassword
``` 
This command should install the deploy agent as a windows service, username/password parameters are optional, if they are not supplied the service will run under Local System. If you only wish to run the agent in a console then just execute AsimovDeploy.WinAgent.exe without any parameters. 
