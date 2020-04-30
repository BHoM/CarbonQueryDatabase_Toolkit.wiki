### Introduction
Pulling elements from Carbon Query Database to BHoM means extracting them from the CQD Database combined with converting them to BHoM EnvironmentalProductDeclaration Objects. In order to perform that action, the Adapter needs to be set up to access the CQD Database with user credentials. A pull request can then be given to the Adapter to pull the desired EnvironmentalProductDeclaration types. An optional CQD ActionConfig can also be used to search for specific elements in the CQD Database by id, name, or other parameters. Each of these steps is explored in greater detail below.



### Initial Adapter Setup
In order to access the Carbon Query Database, user credentials for EC3 are required. These are the same credentials used to sign in to https://www.buildingtransparency.org/. Enter these credentials into the CQD Adapter component as shown below. If your credentials are not recognized you will see the error shown below. If you have enetered valid credentials the component will be gray, and you can proceed to the next step.

![image](https://user-images.githubusercontent.com/6752345/80746733-392be080-8ad7-11ea-9ca3-62be2912a933.png)


### Requests
The requests supported for the CarbonQueryDatabase_Toolkit are quite simple; they are type requests for either the EnvironmentalProductDeclaration type or the SectorEnvironmentalDeclaration type. These correspond with the Product EPD and Industry EPD sections shown in the EC3 tool, and determine whether you will be pulling Environmental Product Declarations for specific products or for an average of a collection of products gathered by an industry organization (ie AISC). The two requests examples are shown below.



### Action config
Pull action config is represented by `RevitPullConfig` and allows to specify the following settings:
- `Discipline` - discipline, in which the user works (_Physical_ - default, _Structural_, _Building Environments_, _Architecture_) - this determines types of BHoM objects, to which the requested Revit elements are converted - more on that subject can be found in [Revit BHoM conversion](Revit-BHoM-conversion)
- `IncludeClosedWorksets` - if true, Revit elements from closed worksets will be pulled (default is `false`)
- `PullEdges` - if true, edges of Revit elements will be pulled and placed in pulled BHoM object's `CustomData` under key _Revit_edges_ (default is `false`)
- `IncludeNonVisible` - if `PullEdges` is true and this is true, invisible edges of Revit elements will be pulled too (default is `false`)

If `RevitPullConfig` is left empty, default values will be used.



### The Pull
The pull component extracts the information from the database based on your request, and translates it to BHoM objects. An example pull is shown below for SectorEnvironmentalProductDeclarations. As no ActionConfig is specified, the Pull uses Carbon Query Database's default values, which means returning the first 100 Industry EPD's stored in the Carbon Query Database regardless of their name or other properties.