# BHoM-speckle integration description

## Desired features
The main desired features out of a BHoM-Speckle integration are:

1. The visualisation of the objects _with some geometry_ (not just any BHoM Objects -- some are conceptual and do not have a hosting geometry) in the SpeckleViewer
1. Navigation, filtering and grouping of BHoMObjects properties within the Speckle Viewer.
1. The deserialisation of BHoM data on the received end with all the information.

## Current approach
When wanting to upload a BHoMObject to Speckle, the current approach is:
1. Create a SpeckleMesh (or speckleLine, etc) with the geometry representation of the BHoMObject (e.g. for a Bar, the extrusion mesh)
2. Get the Geometry of the BHoMObject and convert that to a SpeckleMesh.
3. Use the SpeckleCore serialiser to serialise bhom data and append it to a SpeckleMesh:
    ```cs
    // Add the BHoMObject to the SpeckleObject Properties Dictionary via the Speckle Serialisation
    speckleObject.Properties.Add("BHoM", SpeckleCore.Converter.Serialise(bhomObject));
    ```
4. Uploade the SpeckleMesh to speckle.


![image](https://user-images.githubusercontent.com/6352844/70826100-014d2680-1dde-11ea-9b7f-aa07e6605b42.png)


## Limitations

### Deserialisation/downloading a BHoMObject from Speckle
The current approach poses a problem on the receiving end, because we receive a SpeckleMesh with BHoM data attached that needs to be detached from it and deserialised to a BHoMObject.


### Geometries as Meshes
We're exporting any BHoM geometry as Speckle Mesh. This requires to extract the geometry from the BHoM Object, and whatever the geometry is, we need to mesh it and convert it to a Speckle Mesh. The meshing can be heavy and it is not optimal. However, at the time of writing the code, Speckle (1.0) offered limited alternatives to Geometrical classes that we could convert BHoM Geometries to. An attempt was made to convert BHoM Extrusion to Speckle Extrusion, but it wasn't successful (see details below). Surely this approach can be improved with newer Speckle versions.

<detais>

How does SpeckleExtrusion work?

```cs 
public SpeckleExtrusion(SpeckleObject profile, double length, bool capped, string applicationId = null, Dictionary<string, object> properties = null);
```
how should the `SpeckleObject` be created? As `SpeckleCurve`? How can I define the extrusion direction?

</details>


### Speed limitations of the SpeckleCore serialiser with BHoMObjects

This is for the portal frame example: 5 bars 2 nodes, where it took about 8 seconds to export:

![image](https://user-images.githubusercontent.com/6352844/71079250-d61e5a80-2182-11ea-8014-f98a4aa9cd0f.png)

This doesn't allow to append "speckleSerialised" BHoM data to the objects when we have many of them. 

The following objects have bhom data serialised as JSON only and appended to the `SpeckleObject.Properties` dictionary:

![image](https://user-images.githubusercontent.com/6352844/70826100-014d2680-1dde-11ea-9b7f-aa07e6605b42.png)
![image](https://user-images.githubusercontent.com/6352844/70826136-0f02ac00-1dde-11ea-91ca-ad343cc35b9d.png)
![image](https://user-images.githubusercontent.com/6352844/70826140-145ff680-1dde-11ea-92e1-c2da61bf0e0d.png)