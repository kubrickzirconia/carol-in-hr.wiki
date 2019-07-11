# step-by-step

The following details the steps taken to create and set up this OData service, from starting a new project to activating the service.

## Creating a new OData Service
Using the SAP Gateway Service Builder (tcode SEGW), start a new project:

![](https://github.com/kubrickzirconia/carol-in-hr/blob/master/images/creating%20a%20new%20HR%20odata%20service.JPG)

Import a DDIC structure to use for the Data Model. For this OData service, the imported DDIC structure is PA0006.

![](https://github.com/kubrickzirconia/carol-in-hr/blob/master/images/importing%20data%20model.jpg)

For the OData service to run, Runtime Objects must be generated, which can be done by clicking this button on the service builder toolbar:

![](https://github.com/kubrickzirconia/carol-in-hr/blob/master/images/generate%20runtime%20objects.JPG)

## Redefining Methods

From the SAP Gateway Builder, expand the Service Implementation folder and right click on any of the methods. Click 'Go to ABAP Workbench' to navigate to the class builder for the methods, where you can redefine and write custom code for each method:

![](https://github.com/kubrickzirconia/carol-in-hr/blob/master/images/class%20builder%20redefining%20methods.JPG)

## Activating and Maintaining the Service

/iwfnd/maint_service

![](https://github.com/kubrickzirconia/carol-in-hr/blob/master/images/activate%20service.JPG)

![](https://github.com/kubrickzirconia/carol-in-hr/blob/master/images/sap%20gateway%20client%20button.JPG)

![](https://github.com/kubrickzirconia/carol-in-hr/blob/master/images/sap%20gateway%20client.JPG)

![](https://github.com/kubrickzirconia/carol-in-hr/blob/master/images/system%20aliases.JPG)