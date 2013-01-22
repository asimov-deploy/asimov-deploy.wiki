Download latest distribution package: http://code.google.com/p/asimov-deploy/downloads/list  

Or clone git repository and build with powershell "./psake" in repository root. Requires that node.js & npm is installed and in PATH. Build output will be found in directory build_artifacts\drop. 

## Installing the Deploy UI
The distribution zip contains another zip file that starts with the name AsimovDeploy.NodeFront. This zip file contains the Node.js web application that powers the Deploy UI. Extract this zip file to a folder of your choice. 

### Download node.js
If you haven't yet, download and install node.js from [http://nodejs.org]

### Configuration 
Rename config.example.json to config.json. 
```json
{
   "username": "deploy",
   "password": "secret",
   "port": 3333
}
```

Here you can change the default port, and the basic security settings. There is currently no other authentication than basic authentication. 

### Installing on Linux/Unix 
The distribution contains a node_modules directly that is only usable on windows machines. If you are installing on linux, remove the node_modules directory and run *npm install*. 

### Start the node.js server
Open a console prompt in the installation directory. Run:
```
node server.js
```
Open a browser and navigate to the configured port (default 3333). The Deploy UI dashboard should be displayed with an empty table.

### Run it as windows service
Open an administrator console in the installation directory. Run:
```
nssm install AsimovDeploy.UI 
```

[[images/nssm.png]]
* Application: locate node.exe
* Options: Full path to server.js (should be in the root directory of the extracted NodeFront zip file). 

### Run as a deamon on Linux
[[Linux Setup]]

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
