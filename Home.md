# Welcome to the FlexConfigNow wiki!

This wiki will outline the required steps and process to creating a build and deploy workflow in FlexDeploy using the configNOW plugin. The use of the configNOW plugin will allow a user to quickly and easily run configNOW commands through the FlexDeploy user interface.
***


## **Build Workflow**
The build workflow requires the user to have a copy of configNOW stored in source control. There are some requirements for the structure of configNOW properties files to be compatible with the plugin, these requirements are covered in the requirements section below.
The build FlexDeploy workflow is:
* Pull files from source control.
* Zip files into the artifacts directory.

This workflow creates an artifact which contains configNOW. Ready for it to be used in the deployment workflow.

## **Deployment Workflow:**
The deploy workflow simply requires the latest version of the configNOW plugin to be installed on the FlexDeploy instance.
The deployment workflow is:
* Add the configNOW command you wish to perform to the workflow.
* Type the name of the configNOW properties file you wish to use.

That's it! for example, a user who wishes to run the create_domain configNOW command would simply drag and drop the create_domain plugin operation into the workflow and then specify which properties file name to use.