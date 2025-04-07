# Purpose

The purpose of this document is to Document reusable components in the AR-Scene and how to integrate it into other codebases. 

# Sensor Info Plane 

The Sensor Info Plane Displays useful information about the sensors. 
>[!NOTE]
>The picture below is a example image for demonstration Purposes.
>It isn't a real sensor on the Machine. 

![SensorInfoPlane](https://github.com/user-attachments/assets/b3171c3b-c018-4e0a-a788-16d843ac8c2a)



# Error Info Plane 

The Error Info Plane displays usefull information about a particular error that is **active**. 

>[!IMPORTANT]
>The Error Info Plane is only shown, when a particular error is active. It doesn't show inactive errors. 



# Image Marker Template

The Image Marker Template is not a comeponent itself, but a template that is used for all the markers in the AR scene. 
This Template includes: 

- a visual indicator that the marker was detected. 
- a debug lable to find out what the name of the marker is. 
- a standadised representation and implentation of a maker in code. 

The Template looks like this:

```xml 
  <!-- pressure sensor marker (848f5c0a-1fdf-43dd-b8e2-858b4c98bfa0) -->
  <IMGTARGET file="markers/848f5c0a-1fdf-43dd-b8e2-858b4c98bfa0.jpg" width="10" extended="false"> 
    <!-- For displaying marker found img -->
    <NODE tx="0" ty="0" tz="0" rx="0" sxyz="17" show="true">
      <MODEL file="planexy" texture="images/marker_found_white.png"/>
    </NODE>

    <!-- For displaying debug text -->
    <NODE tx="0" ty="0" tz="0" rx="90.0" sxyz="0.1" show="true" view="debug">
      <TEXT rgba="#000000ff" width="140" backrgba="#ffffff88" label="Marker 848f5c0a-1fdf-43dd-b8e2-858b4c98bfa0.jpg"/>
    </NODE>

    [...]

  </IMGTARGET>
```

The `[...]` represents additional xml where the nodes are defined. Like an Sensor Info Plane or an Error Info Plane.

First is the marker description and marker name written. 
```xml
<!-- pressure sensor marker (848f5c0a-1fdf-43dd-b8e2-858b4c98bfa0) -->
```
The text in the `()` is the name of the maker. Before that is the description of the marker. 

>[!NOTE]
>The name of the maker is weird because it is a version 4 UUID. 
>More information about markers and how to generate them may be found [here](https://github.com/Prodigg/SwissskillsARServer/wiki/Markes-and-how-to-generate-them).

The next section displays the square around the marker to indecate, that the marker was found. 
```xml
<!-- For displaying marker found img -->
<NODE tx="0" ty="0" tz="0" rx="0" sxyz="17" show="true">
  <MODEL file="planexy" texture="images/marker_found_white.png"/>
</NODE>
```

The debug text is defined in the code bellow:
```xml
<!-- For displaying debug text -->
<NODE tx="0" ty="0" tz="0" rx="90.0" sxyz="0.1" show="true" view="debug">
  <TEXT rgba="#000000ff" width="140" backrgba="#ffffff88" label="Marker 848f5c0a-1fdf-43dd-b8e2-858b4c98bfa0.jpg"/>
</NODE>
```

## change Markers
1. Write a new name with a new UUID in the first comment. 
2. Set the Marker image to the Maker image with the same UUID as the UUID in the first comment. 
3. change the debug lable to the UUID. 

Now the change is complete.

## Why UUID?

A UUID is used because with a UUID the markers don't have a name collision. 
The UUID is encoded in the marker itself (More info [here](https://github.com/Prodigg/SwissskillsARServer/wiki/Markes-and-how-to-generate-them)). Also it is used for the name of the marker image and is used in code to identify the marker.
With a UUID the marker name is the same across all refferences of the marker.
