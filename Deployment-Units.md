#Deployment Units

Asimov supports five different deployment types for the Windows Agent. These are called Deployment Units. These units are defined in the Asimov config file. See example config file at bottom or [[Deploy Agent Configuration]] for more details.

## WindowsService

This Deployment Units deploys a Window Service. The contents of the folder specified in the PackageInfo variable are copied to the location of a windows service which is specified with the ServiceName variable. Asimov fetches the filepath itself. The PackageInfo Source is a path to all the builds (zip files) and the InternalPath variable points out which internal folder in the zip file should be deployed. The InternalPath variable can be skipped if the whole zip file should be copied. 

```json
{
	"Name":			"UserRegistration.ApplicantFinalization",
	"Type":			"WindowsService",
	"PackageInfo":	{ "Source": "ProcessServiceProd", "InternalPath":  "_PublishedApplications/UserRegistration/ApplicantFinalization"  },
	"ServiceName":	"UserRegistration.ApplicantFinalization"
}
```

The steps taken by the WindowsService Deployment Unit are:
- locates the Windows service specified in the config file 
- stops the service
- removes the previous contents
- copies in the contents of the zip file
- starts the service again

## WebSite

This deploys an IIS website by copying the contents of a build (zip file) to the filepath of the website. The SiteUrl parameter is used to ask IIS for the actual filepath. 

```json
{
	"Name":				"AWebSite",
	"Type":				"WebSite",

	"PackageInfo":		{ "Source": "Website.Drops" },

	"SiteName":			"AWebSite",
	"SiteUrl":			"http://localhost:8181",
}
```

The steps taken by the Website Deploy Unit are:

- locates the website
- stops the application pool
- removes all the files in the website folder
- copies the contents of the zip file to the website folder
- starts the application pool again

An extra step can be chained to the website deployment. An example would be running smoke tests automatically after deployment.

```json
{
	"Name":				"AWeb",
	"Type":				"WebSite",

	"PackageInfo":		{ "Source": "AWebProd", "InternalPath":  "_PublishedWebsites/AWeb"  },

	"SiteName":			"AWeb",
	"SiteUrl":			"http://localhost:6060",

	"Actions": {
		"Verify": {
			"Type": "VerifyCommand",
			"ZipPath": "VerifyPackage.verify",
			"Command": "run-local.bat --baseUrl=%SITE_URL% --prod"
		}
	}
}
```

There is also a CleanDeploy variable that defaults to true. If you do now want to do a clean deploy (a deployment which first deletes the files from the website folder) then set this variable to false.


```json
{
	"Name":				"AWebSite",
	"Type":				"WebSite",

	"PackageInfo":		{ "Source": "Website.Drops" },

	"SiteName":			"AWebSite",
	"SiteUrl":			"http://localhost:8181",
	"CleanDeploy":	    false
}
```

## IIS6WebSite
Same as the Website Deploy Unit except this is a legacy unit for IIS 6.

```json
{
	"Name": "Old Admin",
	"Type": "IIS6WebSite",

	"PackageInfo":	{ "Source": "A.Serverl.Drops", "InternalPath":  "_PublishedWebsites/Admin"  },

	"SiteName":		"Old Admin",
	"SiteUrl":		"http://localhost",
	"CleanDeploy":	false,
	"VerifyUrls":	[ "/" ]
},
```

## PowerShell

This executes a PowerShell script.

```json
{
	"Name": "A.Service",
	"Type":  "PowerShell",

	"PackageInfo": { "Source": "A.Service" },

	"Script":
	"
	  ./install.ps1 -Environment prod
	"
}
```

## FileCopy

A basic Deployment Unit that just copies files to a target.

### An example config file for a Deploy Agent

```json
{
	"NodeFrontUrl": "http://asimov.intranet.com",
	"AgentGroup": "Web fronts",

	"HeartbeatIntervalSeconds": 60,
	"LoadBalancerAgentUrl": "http://loadbalancer:9450",

	"PackageSources":  {
		"WebProd": {
			"Type": "FileSystem",
			"Uri": "file://a.file.server/releases/dropfolder/aweb"
		}
	},

	"Units": [
		{
			"Name":				"AWeb",
			"Type":				"WebSite",

			"PackageInfo":		{ "Source": "WebProd", "InternalPath":  "_PublishedWebsites/AWeb"  },

			"SiteName":			"AWeb",
			"SiteUrl":			"http://localhost:3060",

			"Actions": {
				"Verify": {
					"Type": "VerifyCommand",
					"ZipPath": "VerifyPackage.verify",
					"Command": "node.exe node_modules\\mocha\\bin\\mocha .\\test\\ --env=prod"
				}
			}
		},

		{
			"Name": "Puppet Agent",
			"Type": "WindowsService",
			"ServiceName":	"Puppet",
			"PackageInfo": { "Source": "Builds" },
			"Actions": {
				"Apply": {
					"Type": "Command",
					"Command": "puppet agent -t"
				}
			}
	     }
	]
}
```