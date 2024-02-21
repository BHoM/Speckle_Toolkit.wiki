# Features and current design
During design, the main desired features that we outlined for a BHoM-Speckle integration were:

1. The visualisation of the objects _with some geometry_ (not just any BHoM Objects -- some are conceptual and do not have a hosting geometry) in the SpeckleViewer
1. Navigation, filtering and grouping of BHoMObjects properties within the Speckle Viewer.
1. The deserialisation of BHoM data on the received end with all the information.

Not all of these features were completely or efficiently implemented; please read on.

## Workflow example
If a user wants to upload a BHoMObject to Speckle, the current workflow is:
1. Create the BHoMObject. Typically only BHoMObject that have some kind of geometry attached to them can be Pushed (for example, `BH.oM.Structure.Bar`s, but not structural results -- more on this later).
2. Place a BHoM_Adapter component on the canvas, and select SpeckleAdapter. Provide the URL and key to connect to the Speckle Server. If authentication is required, drop a speckle connect component in the canvas and autheticate to the server with that; the session should be retained when using the Speckle_Adapter.
3. Create a Push component, connect to it the Speckle_Adapter and the BHoM_Object(s) that you want to push. 
4. Connect a boolean toggle to the Push and turn it to true. The object(s) will be pushed to the Speckle server and become visible in the Speckle Viewer, with all their BHoM data also visible in JSON format.

![image](https://user-images.githubusercontent.com/6352844/70826100-014d2680-1dde-11ea-9b7f-aa07e6605b42.png)

![image](https://github.com/BHoM/Speckle_Toolkit/assets/6352844/8d21f892-b84a-4aa0-9137-3ef2277d7e4a)


## How the Speckle Toolkit works 

When Pushing a BHoMObject to Speckle, what happens in the background is a sort of "workaround" that creates a parent Speckle geometry that becomes the host for the BHoM data.

1. The geometry of the BHoMObject is extracted from the BHoMObject. For example, if the object is a Bar, either its centreline or its outline (extruded view of the cross section along the centreline) are extracted, depending on an option that can be set in the SpeckleAdapter configuration.
1. Mesh the obtained geometry. The current approach is to leverage the [TriangleNet_Toolkit](https://github.com/BHoM/TriangleNet_Toolkit) to perform the meshing 
1. Create a SpeckleMesh with the obtained mesh (i.e. convert the BHoM Mesh to a SpeckleMesh).
1. Serialise the content of the BHoMObject and obtain a JSON; attach the JSON to the SpeckleMesh, so it hosts all the data of the parent BHomObject.
This is done more or less using the SpeckleCore serialiser to serialise bhom data and append it to the SpeckleMesh:
    ```cs
    // Add the BHoMObject to the SpeckleObject Properties Dictionary via the Speckle Serialisation
    speckleObject.Properties.Add("BHoM", SpeckleCore.Converter.Serialise(bhomObject));
    ```
1. Upload the SpeckleMesh to speckle. The SpeckleMesh will be the parent object in the SpeckleViewer that hosts all the BHoM data of the actual BHoMObject that it represents.

# Limitations and possible future work

## Restriction: not all BHoM Objects have geometry

The mechanism explained above (the "workaround" that uses a Speckle geometry as a host for the BHoM data) is required because Speckle reasons first of all in terms of geometry. During this Toolkit first development, there was no way for speckle to host non-geometrical data. Therefore, anything uploaded to Speckle needs to have a geometrical representation. This is a big constraint for BHoM, because BHoM doesn't assume that everything can be binded to geometry. 

However, for most objects it's possible to call the extension method `BH.Engine.Geometry.Query.Geometry()` and/or `BH.Engine.Geometry.Query.Geometry3D()` to get a _geometrical representation_ of the object. Despite this, it's not possible to assume that all BHoMObjects will have a geometrical representation, and this edge case needs to be dealt with in the Speckle_Adapter, as a minimum by alerting the user if no geometry was found, or returning an error/blocking the workflow.

## Usage of SpeckleMesh

The mechanism explained above mentions the usage of a SpeckleMesh for any BHoM object. However, if the geometrical representation of the object is a simple geometry like a Point, or Line, etc., then a direct conversion to their speckle equivalent (SpecklePoint, SpeckleLine, etc.) is attempted instead of relying always on a Mesh. Not all BHoM geometrical types are supported at the moment (in fact, only a few) and in most cases this Toolkit relies on meshes.


## Deserialisation/downloading a BHoMObject from Speckle. Possible ideas for the future
The current approach poses a problem on the receiving end (i.e. when downloading a BHoM Object that was pushed to Speckle). When pulling the object, you effectively pull a Speckle geometry (SpeckleMesh in most cases) with some JSON representation of the BHoM object. This means that the Speckle_Adapter needs to understand that what was received is a _special_ kind of SpeckleMesh that hosts BHoM data, and needs to deserialise it back to the original BHoM object rather than returning a Speckle geometry. 

The Speckle_Adapter currently does this successfully. However, Speckle relies on many connectors in different user interfaces. In order to make them compatible with this workflows, those connectors would need modifying in order to support the same deserialisation approach (extracting the JSON BHoM data and deserialising just that). 

This is mandatory in scenarios like: user pushes BHoM structural Bars to Speckle via Grasshopper; another user wants to receive the Bars in Robot and analyse them. The Speckle Receiver in Robot is currently not designed to understand the required deserialisation, and only the SpeckleMesh of the Bars will be received, which is not useful in Robot. What would be required in this scenario is 1) to add a deserialiser in the Robot Speckle connector so it deserialises the BHoM data correctly, and 2) to add a reference to the Robot_Toolkit in the Robot Speckle connector, and use that to perform a Push to Robot within the speckle connector so the BHoM bars can be created in the Robot environment.

## Geometries as Meshes
We're exporting any BHoM geometry as Speckle Mesh. This requires to extract the geometry from the BHoM Object, and whatever the geometry is, we need to mesh it and convert it to a Speckle Mesh. The meshing can be heavy and it is not optimal. We use the [TriangleNet_Toolkit](https://github.com/BHoM/TriangleNet_Toolkit) to perform the meshing, which is neither fast nor optimal nor well maintained, but it's currently the only mesher of BHoM.

However, at the time of writing the code, Speckle (1.0) offered limited alternatives to Geometrical classes that we could convert BHoM Geometries to. An attempt was made to convert BHoM Extrusion to Speckle Extrusion, but it wasn't successful (see details below). Surely this approach can be improved with newer Speckle versions. BHoM Points and Lines get successfully converted to Speckle Point and Line.

> **_Questions on SpeckleExtrusion during development_**
> How does SpeckleExtrusion work?
> 
> ```cs 
> public SpeckleExtrusion(SpeckleObject profile, double length, bool capped, string applicationId = null, Dictionary<string, object> properties = null);
> ```
> how should the `SpeckleObject` be created? As `SpeckleCurve`? How can I define the extrusion direction?



## Speed limitations of the SpeckleCore serialiser with BHoMObjects

The SpeckleCore serialiser, required when serialising the BHoM object data to append to the host Speckle geometry object, is not fast for BHoM objects.

For example, see below some figures for the portal frame example: 5 bars 2 nodes, where it took about 8 seconds to export:

![image](https://user-images.githubusercontent.com/6352844/71079250-d61e5a80-2182-11ea-8014-f98a4aa9cd0f.png)

This doesn't allow to append "speckleSerialised" BHoM data to the objects when we have many of them. 

The following objects have bhom data serialised as JSON only and appended to the `SpeckleObject.Properties` dictionary:

![image](https://user-images.githubusercontent.com/6352844/70826100-014d2680-1dde-11ea-9b7f-aa07e6605b42.png)
![image](https://user-images.githubusercontent.com/6352844/70826136-0f02ac00-1dde-11ea-91ca-ad343cc35b9d.png)
![image](https://user-images.githubusercontent.com/6352844/70826140-145ff680-1dde-11ea-92e1-c2da61bf0e0d.png)