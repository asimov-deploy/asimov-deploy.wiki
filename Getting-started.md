Download latest distribution package: http://code.google.com/p/asimov-deploy/downloads/list  

Or clone git repository and build with powershell "./psake" in repository root. Requires that node.js & npm is installed and in PATH. Build output will be found in directory build_artifacts\drop. 

## Installing the Deploy UI
The distribution zip contains another zip file that starts with the name AsimovDeploy.NodeFront. This zip file contains the Node.js web application that powers the Deploy UI. Extract this zip file to a folder of your choice. 

### Download node.js
If you haven't yet, download and install [http://nodejs.org](Node.js)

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


 