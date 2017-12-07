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

## Requirements
A version of configNOW must be saved in source control. This configNOW version must have a specific folder structure for properties files. In the config>environments folder, there should be a folder for each deployment environment which is being deployed to by FlexDeploy. _**Eg:**_ If there is a FlexDeploy environment named DEV, TEST and PROD, the configNOW package should have a folder called DEV, TEST and PROD, each with the correct properties files for the corresponding environments.

***

## Example
An example for a use case is a user who wishes to run the create_domain command on a development environment with the name DEV in FlexDeploy using the simple12c.properties file.
The configNOW config folder should have a file structure like:

      -config
         -environments
            -external
            -local
            -DEV
               -simple12c.properties

This version of configNOW should be stored in source control with all properties in simple12c set properly.

A workflow would then be created in FlexDeploy to pull from the source control and save the contents from source control into the artifacts directory as configNOW.zip

The final step is to create a FlexDeploy workflow which runs the create_domain command from the configNOW plugin.

for this example, if the user wished to deploy the build also to a test and production server called TEST and PROD in FlexDeploy, the file structure for configNOW would be:


      -config
         -environments
            -external
            -local
            -DEV
               -simple12c.properties
            -TEST
               -simple12c.properties
            -PROD
               -simple12c.properties

_**Note:**_ Even if these properties files are identical in content, there must be one for each environment in the appropriately named folder. Although chances are different environments will have different properties and as a result, different properties files.