## Installing the deploy web server

- Install [node.js](http://nodejs.org/)
- Open a command prompt and create a directory where you want to install the deploy ui web server.  
- Install via npm (node.js package module tool)
 
```bash
npm install asimov-deploy-ui 
```

- Install the deploy ui web server by running the following command:

```bash
./node_modules/.bin/asimov-deploy-ui-init
```


### Configuration
Before you start the web server open the config.json file in the root of the installation directory.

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
		"emails": [ "some_user_email_change_this@gmail.com" ],
		"clientID": "clientID from https://console.developers.google.com",
		"clientSecret": "clientSecret from https://console.developers.google.com",
		"callbackURL": "callbackURL entered in https://console.developers.google.com, example http://your-host.com/auth/google/callback"
	}
}
```

Here you can change port and authentication options. If you only want to use local users defined under "auth-local" remove the "auth-google" option. Likewise if you only want to use google accounts remove the "auth-local" property. Specify users or google account emails that should be allowed to use the deploy ui. 

As of version 0.7.0 of Asimov deploy, google authentication can use OAuth2. It needs to be configured as follows:

1. Go to https://console.developers.google.com, select a project or create a new one
2. Enable the Google+ API under "APIs & auth/APIs"
3. Create a new client id under "APIs & auth/Credentials"
4. Enter the credentials in the auth-google section of your asimov config file

### Start the  Web Server

- Start the deploy web server

```bash
node app.js
```

Open the website (localhost:3333 if you are running locally and have not changed the port in the config file) and  login with the local account or with your Google account. The Asimov Deploy UI will not have any agents in the list as we have not installed any agents yet. How to install a Deploy Agent is described further down. 

Note: If you change the config file then you will have to restart the node web server to see the changes. Ctrl-C and then run the ```node app.js``` command again.

#### Run as service on Windows
- Download [NSSM](http://nssm.cc/)
- Open an administrator console in the installation directory. Run:
```
nssm install AsimovDeploy.UI 
```

[[images/nssm.png]]
* Application: locate node.exe
* Options: Full path to app.js in the root directory of the installation (screenshot says server.js which is wrong). 

#### Run as a service on Linux
There  are many ways to run node as a service on Linux/unix systems, here are a few links:

- [Run node.js as background deamon using forever](http://labs.telasocial.com/nodejs-forever-daemon/)
- [init.d script for CentOS](https://gist.github.com/nariyu/1211413)
- [Node.js as a service on Ubuntu](http://kvz.io/blog/2009/12/15/run-nodejs-as-a-service-on-ubuntu-karmic/)

## Installing a Deploy Agent

On each machine/server that you plan to deploy to you will need to install a Deploy Agent. The Deploy UI will show a list of available Deploy Agents and allow you to push installs out to each agent.

The Deploy Agent is located in a separate repository, asimov-deploy-winagent, under the asimov-deploy Github organization. The latest release of the Deploy agent is [available as a zip file in the releases list](https://github.com/asimov-deploy/asimov-deploy-winagent/releases).

The distribution zip file contains a zip file named Asimov.WinAgent-v*, extract this zip file to an installation folder on the machine where you wish to deploy applications. 

### Configuring the deploy agent
The installation directory where you unzipped the agent should contain a ConfigFiles folder containing a single file named config.empty.json. Rename this file to config.json. 

Minimal config file: 

```json
{
   "WebPort":                 21233, 
   "DataFolder":              "Data",
   "HeartbeatIntervalSeconds": 10,
   "NodeFrontUrl":            "http://localhost:3333",
   "ConfigVersion":           1,

   "PackageSources":  {
      "MyApp.Builds":  { "Type": "FileSystem", "Uri": "file://some-file-share/drops" }
    },

   "Units" : [
      {
         "Name": "MyApp",
         "Type": "WindowsService",

         "PackageInfo": { "Source": "MyApp.Builds" }
      }
   ]

}
```

Do not forget to change the PackageSources->Builds variable to where the builds you want to deploy are located (a drop is package of files that you want to deploy to a deploy agent).

### Running the deploy agent
Go back to the root directory for the deploy agent and run the following command:

```
AsimovDeploy.WinAgent.exe install -username:Domain\username -password:somepassword
```

This command should install the deploy agent as a windows service, username/password parameters are optional, if they are not supplied the service will run under Local System. If you only wish to run the agent in a console then just execute AsimovDeploy.WinAgent.exe without any parameters. 

If you have problems with UAC on Windows then use the sudo switch:

```bash
AsimovDeploy.WinAgent.exe install --sudo
```


If it fails to start automatically due to permission problems then run:

```bash
AsimovDeploy.WinAgent.exe start --sudo
```

Now go back to Deploy UI website (localhost:3333) and you should see the Deploy Agent on the Dashboard tab.

Note: If you make changes to the config file after starting the service then you will have to restart the service. It can be found in the Services.msc management console.

## Deploying

In the Asimov Deploy check the deploy agent that you want to deploy to and some options should appear. If you press the Deploy button the Asimov Deploy agent fetches a list of builds from the folder specified in the config file.You can then choose which build to deploy from this list.

Note: If the folder is empty then you will get an IO exception in the console in the Asimov UI.

A build is a normal zip file with a defined filename. Here's an example:

    NameOfApp-v13.121.0.1-[my_branch_name]-[b6e2d61].CI.zip

Asimov will parse out the version number (-v and then version number), branch name and commit number (the git commit hash, b6e2d61, in this example).

If you place a zip with this filename format in your drop folder/package source folder then the Asimov UI should make it available in the build list.

There are a few different type of deployments that Asimov can carry out. We'll start with a simple Windows Service.

### Deploying a Windows Service

In the config file above we have defined a unit that we want to deploy to. 

```json
"Type": "WindowsService"
```

It is of the type Windows Service and has the name MyApp. When one of the builds is chosen to be deployed via the Asimov Deploy UI, the Deploy Agent will then try to:

- locate a windows service named MyApp
- stop the service
- remove the previous contents
- copy in the contents of the zip file
- start the service again

### Deploying a Web Site

Another unit type is WebSite. This deploys a zip file to an IIS website. The config for the unit might look like this:

```json
{
	"Name":				"AWebSite",
	"Type":				"WebSite",

	"PackageInfo":		{ "Source": "Website.Drops" },

	"SiteName":			"AWebSite",
	"SiteUrl":			"http://localhost:8181",
}
```

The steps taken are:

- locates the website
- stops the application pool
- removes all the files in the website folder
- copies the contents of the zip file to the website folder
- starts the application pool

There are two more types of deploys, PowerShell and FileCopy which are described in detail in [[Deployment Units]].