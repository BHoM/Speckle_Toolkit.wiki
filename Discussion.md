# Export of BHoMObjects with Visualisation in SpeckleViewer

![image](https://user-images.githubusercontent.com/6352844/71076715-162f0e80-217e-11ea-8b49-33454fffa3a8.png)

![image](https://user-images.githubusercontent.com/6352844/71076816-41196280-217e-11ea-88ef-2d2f9c850162.png)

![image](https://user-images.githubusercontent.com/6352844/71019221-e3d7cf80-20f1-11ea-81df-2710100bd110.png)

![image](https://user-images.githubusercontent.com/6352844/71078213-cf8ee380-2180-11ea-94c1-877dac0dd22d.png)


# Improvements
## How does it work
We want 3 things:

1. The visualisation of the objects with some geometry in the SpeckleViewer
1. the navigation of the serialised properties of the BHoMObjects within speckleViewer
1. The deserialisation of BHoM data on the received end with all the information.

Current approach:
1. Create a SpeckleMesh (or speckleLine, etc) with the geometry representation of the BHoMObject (e.g. for a Bar, the extrusion mesh)
1. Use the SpeckleCore serialiser to serialise bhom data and append it to the SpeckleMesh
    ```cs
    // Add the BHoMObject to the SpeckleObject Properties Dictionary via the Speckle Serialisation
    speckleObject.Properties.Add("BHoM", SpeckleCore.Converter.Serialise(bhomObject));
    ```
This poses a problem on the receiving end, because receiving the object and deserialising with
`SpeckleCore.Converter.Serialise` creates:


## Meshes/extrusions
We're exporting the geometry as meshes. Heavy.

- How does SpeckleExtrusion work?
```cs 
public SpeckleExtrusion(SpeckleObject profile, double length, bool capped, string applicationId = null, Dictionary<string, object> properties = null);
```
how should the `SpeckleObject` be created? As `SpeckleCurve`? How can I define the extrusion direction?

## How does it work
In order to allow the navigation of the properties in the BHoMObjects, we 

### SpeckleCore serialiser is slow with BHoMObjects.

This is for the portal frame example: 5 bars 2 nodes, where it took about 8 seconds to export:

![image](https://user-images.githubusercontent.com/6352844/71079250-d61e5a80-2182-11ea-8014-f98a4aa9cd0f.png)




This doesn't allow to append "speckleSerialised" BHoM data to the objects when we have many of them. 

The following objects have bhom data serialised as JSON only and appended to the `SpeckleObject.Properties` dictionary:

![image](https://user-images.githubusercontent.com/6352844/70826100-014d2680-1dde-11ea-9b7f-aa07e6605b42.png)
![image](https://user-images.githubusercontent.com/6352844/70826136-0f02ac00-1dde-11ea-91ca-ad343cc35b9d.png)
![image](https://user-images.githubusercontent.com/6352844/70826140-145ff680-1dde-11ea-92e1-c2da61bf0e0d.png)