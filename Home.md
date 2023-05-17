
# WebMap 5 for Dummy's

This a little documentation and guide to find information related to webmap 5

Download the follow repositories:

 - [WFNetDCP](https://collaboration.artinsoft.com/tfs/Product/Product/_git/WFNetDCP)
   
 - [WFNetJanus](https://collaboration.artinsoft.com/tfs/Product/Product/_git/WFNetJanus)
  
 - [WFNetConversionTool](https://collaboration.artinsoft.com/tfs/Product/Product/_git/WFNetConversionTool)

**WFNet DCP Configuration** 

Please run the follow command in any console for configuration.

> In case that you have some problems, please do a git clean up, please check that you are connected to the vpn, becasuse many of packages come from mobilize nutget repositories.

 - cmd -> .\build init 	
 - cmd -> .\RestorePackages.cmd 	
 - cmd -> .\build

## WFNetConversionTool Configuration

### Folder to download build of WebMap Conversion Tool

	\\BUILDARTIFACTORY\WebMAPWinforms\Product\Mobilize.WFNetConversionTool
	
Please run the following commands in any console. In case that you want to run locally the migration tool.

    Please open Powershell as adminstrator

 - cmd -> .\build.cmd init 	
 - cmd -> .\RestorePackages.cmd 	
 - cmd -> .\build.cmd
 - cmd -> cd .  "return folder"
 - cmd -> .\deploy.bat 

> Note: In case of any problems with running **build.cmd init** build.core issue, please open the folder ***\\\ais-build-w7\BuildScriptUpdate*** and save login the credentials, cause some people is not inside the **mobilize network** just connected with the vpn, we need to store our credentials inside credetials manager.  Buiild core is store in this folder. Please run again the command.

## Deploy or Build Folder

\\\BUILDARTIFACTORY\WebMAPWinforms\Product\Mobilize.WFNetConversionTool

## Running Migration Tool

	cmd=> bin\CmdRunner\Debug\net462\wfnetct.exe  -i "C:\ws\LGC\Code\IC\CustomCellUserControl\CustomCellUserControl.sln" -o "C:\ws\LGC\Code\IC\CustomCellUserControl\out26"  -c "C:\ws\WebMap\WFNetJanus\tests\Config\webmap.config"    --TargetFrx=Net4x
	
	-i = Solution to migrate
	-o = Output folder
	-l = License
	-c = WebMap Config file


## Introduction Videos Backend and  Frontend

[Backend Part 1](https://1drv.ms/v/s!AjbyneS6s2dlgaV_l8gG1n0tOw8Lzg?e=Sy8PXY) This video talk about WebMap 5 and some generals things.

[Backend Part 2](https://1drv.ms/v/s!AjbyneS6s2dlgaYAGq77sq5dbRLdNg?e=cJHVf1) In this video, we are talking about DTO, Data Transfer Object, also Models and Mapers the mains important objects in the server side.

[Frontend](https://1drv.ms/v/s!AjbyneS6s2dlgaYCs3dtoViEjHP_ng?e=zZCLot) This video talk about Frontend.

[SDK and tailwind](https://1drv.ms/v/s!AjbyneS6s2dlgaYDj4vdcOQgW7dPxg?e=0mvuHB) This video talk about SDK and tailwind.

## Checking Builds
	In order to check if the build was successfulll, please go here and  look up for you  build.

[Builds](https://collaboration.artinsoft.com/tfs/Product/Product/_build?definitionId=1199) All builds of all components are created for alphas and stantards builds.

> Note: If you need a alpha, your branch need to be created like with inside feature/**BranchName**. 

![Feature](https://github.com/lvegat1979/WorkHelp/blob/master/Feature.PNG)

## FrontEnd Tips.

Global commands, you can run it in any folder (just one time, not anymore)

- cmd -> npm install @angular/cli -g 
- cmd -> npm install yarn  -g
- cmd -> npm install gulp -g



### Janus Component.

If you are on Janus Component. Please go to Angular Folder run the following commands where the json file are.

 
 - cmd -> .\yarn.cmd install
 - cmd -> .\gulp

> Note: In case that you need  install yarn please run.  npm install yarn -g and  npm install gulp -g

### Any Migrated App (FrontEnd)

	If you are on Janus Component. Please go to Angular Folder run the following commands where the json file are.

	
	 - cmd -> .\yarn.cmd install
	 - cmd -> ng build
	 - cmd -> ng serve -o

### After migration, components are not rendering 

	In case that the components are not rendering please go to this files. In the migrated app and add the following modules. Please see the image below.
	
![Not render](https://github.com/lvegat1979/WorkHelp/blob/master/AddComponent.PNG)
	 
> Tip: There are a nice command to remove files easy and faster in order to delete node_modules and yarn lock is a rimraf. To install it please execute the next following npm install rimraf -g

	 - cmd -> rimraf.cmd .\node_modules\
	 - cmd -> rimraf.cmd .\yarn.lock
	 
### Make a component template (FrontEnd)

	In order to create a component please run the following command. In the path where the components are. **frontend\JanusComponents\projects\janus\src\lib\components**
	
> cmd -> ng g c ui-radio-button

![Create a Componet](https://github.com/lvegat1979/WorkHelp/blob/master/createcomponent.PNG)

## How to packages a nutget in the client side.

In order to test Janus component changes, please packing Janus Component, paste it to migrated the app.

Please open a command line and go to follow folder WFNetJanus\frontend\JanusComponents

> cmd : cd WFNetJanus\frontend\JanusComponents>

> cmd: npm pack

A tgz file should be created.

![Feature](https://github.com/lvegat1979/WorkHelp/blob/master/tz.PNG)

After that please unzip and copy it in your migrated app nutget folder, then content should be copied in jns-winforms-commponents. Please keep node_modules folder.

![Feature](https://github.com/lvegat1979/WorkHelp/blob/master/mobilizenutget.PNG)


### How to get a Model in running

	ng.probe($0).componentInstance.model

# Rules to send a PR DCP
[Rules to send a PR DCP](https://collaboration.artinsoft.com/tfs/Product/Product/_wiki/wikis/WebMAP.wiki?wikiVersion=GBwikiMaster&pagePath=%2FAgile%20Mindset%2FDefinition%20of%20Done%20(DoD)%2FWFNet&pageId=46)

** please go to the following url in order to download the demos. ** https://collaboration.artinsoft.com/tfs/Product/Product/_git/WebMAPDemos



## References Documentation
[WebMap Documentation](https://artinsoft.sharepoint.com/sites/LGC-Dev/Documentos%20compartidos/General/Phase%201%20-%20Compilation%20Delivery/LGC-NextGen-Accounting-Compilation-ReleaseNote-20200117.pdf?CT=1587158918683&OR=ItemsView) This is a documentation releated to the some tips, some commands, nutgets. Was created by Esteban.

# How to migrate SKS

**Download WEPMAP Demos from here GIT Repo**
 [WebMap Demos](https://collaboration.artinsoft.com/tfs/Product/Product/_git/WebMAPDemos)

**Download from here the lastest version of Migration Tool**
 [Migration Tool build] \\\BUILDARTIFACTORY\WebMAPWinforms\Product\Mobilize.WFNetConversionTool

Open the file where you downloaded, the repo of demo **Open with Windows PowerShell** administration mode, ..\WebMAPDemos\conv.ps1

**Change the following lines in yellow color**

![Paths](https://github.com/lvegat1979/WorkHelp/blob/master/roothMigration.PNG)


**Running SKS** and sending the output path as parameter

![Feature](https://github.com/lvegat1979/WorkHelp/blob/master/runningSks.PNG). 


_**Please open a cmd **_ and go to ouput folder. And please do like the following path. 

![Feature](https://github.com/lvegat1979/WorkHelp/blob/master/runexe.PNG). 

and go to chrome and open http://localhost:5000


**In case of the problems** 

[WFNetConversionTool Please go the next link.] \\\buildartifactory\tempartifacts

### Running TC's
Open the next solution with visual studio ..WebMAPDemos\test\ui\DemoWFNet\SKS

And configure TCP.Settings(Run it just one time) and running (Remember has it running http://localhost:5000 )

***
### VBNET.MIGRATION TOOL

  
`bin\CmdRunner\Debug\net462\wfnetct.exe  -i "C:\ws\LGC\Code\IC\CustomCellUserControl\CustomCellUserControl.sln" -o "C:\ws\LGC\Code\IC\CustomCellUserControl\out26"  -c "C:\ws\WebMap\WFNetJanus\tests\Config\webmap.config"    --TargetFrx=Net4x



## Commands 

`Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`

`Set-ExecutionPolicy -Scope:process Unrestricted`

`nuget.exe locals all -clear`

`npm set registry http://ais-build-w7:81/npm/Frontend/`

`npm install -g @angular/cli`

`taskkill /F /IM MSBuild.exe`

`mstsc.exe /v:xps-ldulate /f /multimon`

`gci -r -filter "*.ts" | select-string "^import.*from" | % { $_.Line -replace '^.* from (.*)$', '$1'} | sort | unique > borreme.txt`

`start borreme.txt`

`npm config get registry list`


***
git config --system core.longpaths true

First, turn off compression:

`git config --global core.compression 0`

Next, let's do a partial clone to truncate the amount of info coming down:git clone --depth 1 <repo_URI>When that works, go into the new directory and retrieve the rest of the clone:

`git fetch --unshallow `

or, alternately,

`git fetch --depth=2147483647`

Now, do a regular 

`pull:git pull --all`



Update the npm configuration's registry key. This is required to resolve Mobilize's packages.
`npm config set registry https://www.myget.org/F/mobilizewebmap/auth/cfeb4e18-2fa8-40ee-b
c72-875a45a66c86/npm/`

## Just in case you have problems getting mobilize version.
`Delete temp => 
 `    Window Button
  `   run %temp%
   `  Delete all content

`Find file *.npmrc
 `   delete file

  `yarn cache clean

[Angular for heroes](
https://angular.io/tutorial) This manual is basic information how angular works.
