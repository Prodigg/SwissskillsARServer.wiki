# Purpose

The purpose of this document is to Document reusable components in the AR-Scene and how to integrate it into other codebases. 

# general

Both the Sensor Info Plane and the Error Info Plane have a parent node that is used to position and scale the Info Planes. 

# Sensor Info Plane 

The Sensor Info Plane Displays useful information about the sensors. 
>[!NOTE]
>The picture below is a example image for demonstration Purposes.
>It isn't a real sensor on the Machine. 

![SensorInfoPlane](https://github.com/user-attachments/assets/b3171c3b-c018-4e0a-a788-16d843ac8c2a)

- ❶: This is the name of the sensor. 
- ❷: This shows if the sensor is active or not (from the standpoint of the PLC)
- ❸: This is a link to the datasheet of the sensor if provided. 
- ❹: This is the description of the sensor. 

## implementation in the AR-Scene

>[!IMPORTANT]
>The implementation bellow is **NOT** the same Sensor Info Plane

```xml
<!-- diplaying a sensor info plain -->
    <NODE tx="20" ty="5" tz="0" rx="0" sxyz="5" view="sensorInfo,all" show="true">
      <!-- backround -->
      <NODE tx="2" ty="-0.01" tz="-2" rx="0" sxyz="4" view="sensorInfo,all" show="true">
        <MODEL file="planexy" texture="images/backround_color.png"/>
      </NODE>

      <!-- sensor PLC value (off)-->
      <NODE tx="0.5" ty="0" tz="-0.5" rx="0" sxyz="1" view="sensorInfo,all" collapse="@anim:PneumaticOkB20_sensorStatus">
        <MODEL file="planexy" texture="images/signal_off.png"/>
      </NODE>

      <!-- sensor PLC value (on)-->
      <NODE tx="0.5" ty="0" tz="-0.5" rx="0" sxyz="1" view="sensorInfo,all" show="@anim:PneumaticOkB20_sensorStatus">
        <MODEL file="planexy" texture="images/signal_on.png"/>
      </NODE>

      <!-- sensor documnetation-->
      <NODE tx="0.5" ty="0" tz="-1.5" rx="0" sxyz="1" view="sensorInfo,all" show="false"> <!-- no documentation avalable -->
        <MODEL file="planexy" texture="images/book_squared_colored.png">
          <LINK refer="http://192.168.1.77:8000/documentation/defaultDocumentation.pdf"/>
        </MODEL>
      </NODE>

      <!-- sensor name -->
      <NODE tx="1.3" ty="0" tz="0" rx="90.0" sxyz="0.05" view="sensorInfo,all" show="true">
        <TEXT rgba="#000000ff" width="50" backrgba="#ffffff00" label="Pneumatic ok B20"/>
      </NODE>

      <!-- optional description -->
      <NODE tx="0.1" ty="0" tz="-2.2" rx="90.0" sxyz="0.02" view="sensorInfo,all" show="true">
        <TEXT rgba="#000000ff" width="190" backrgba="#ffffff00" label="This sensor operates within a range of 0.4 to 1 MPa and can be configured to switch at a specific threshold. Operating voltage: 15–30V DC. Pressure range: 0.4–1 MPa. Festo part number: 8025360."/>
      </NODE>
    </NODE>
```

First is the background of the Sensor Info Plane.
```xml
<!-- sensor PLC value (off)-->
<NODE tx="0.5" ty="0" tz="-0.5" rx="0" sxyz="1" view="sensorInfo,all" collapse="@anim:PneumaticOkB20_sensorStatus">
  <MODEL file="planexy" texture="images/signal_off.png"/>
</NODE>

<!-- sensor PLC value (on)-->
<NODE tx="0.5" ty="0" tz="-0.5" rx="0" sxyz="1" view="sensorInfo,all" show="@anim:PneumaticOkB20_sensorStatus">
  <MODEL file="planexy" texture="images/signal_on.png"/>
</NODE>
```

When implementing a new Sensor Info Plane change on both the `on` and `off` node the variable behind the `@anim:` tag to the correct sensor status from the PLC. 


Next comes the link to the documentation. 
```xml 
<!-- sensor documnetation-->
<NODE tx="0.5" ty="0" tz="-1.5" rx="0" sxyz="1" view="sensorInfo,all" show="false"> <!-- no documentation avalable -->
  <MODEL file="planexy" texture="images/book_squared_colored.png">
    <LINK refer="http://192.168.1.77:8000/documentation/defaultDocumentation.pdf"/>
  </MODEL>
</NODE>
```

When changing the documentation, change the link and set `show` to `"true"` (also remove the "no documentation avalable" comment).

The datasheets are provided through the same Web server that hosts the files for the AR-Server.

 
Next comes the name of the sensor and the description. 

```xml 
<!-- sensor name -->
<NODE tx="1.3" ty="0" tz="0" rx="90.0" sxyz="0.05" view="sensorInfo,all" show="true">
  <TEXT rgba="#000000ff" width="50" backrgba="#ffffff00" label="Pneumatic ok B20"/>
</NODE>

<!-- optional description -->
<NODE tx="0.1" ty="0" tz="-2.2" rx="90.0" sxyz="0.02" view="sensorInfo,all" show="true">
  <TEXT rgba="#000000ff" width="190" backrgba="#ffffff00" label="This sensor operates within a range of 0.4 to 1 MPa and can be configured to switch at a specific threshold. Operating voltage: 15–30V DC. Pressure range: 0.4–1 MPa. Festo part number: 8025360."/>
</NODE>
```

These are strate forward to change. To change the name or description, change in the `TEXT` node the `lable` value. 

# Error Info Plane 

The Error Info Plane displays useful information about a particular error that is **active**. 

>[!IMPORTANT]
>The Error Info Plane is only shown, when a particular error is active. It doesn't show inactive errors. 

![Screenshot_20250408_191505_Festo Didactic AR](https://github.com/user-attachments/assets/03c42314-bff3-4901-8a8b-9e46eb0ea73f)

- ❶: This is the name of the Error. 
- ❷: This is the description of the error.
- ❸: This describes potential causes or additional information.

The implementation of the Error Info Plane is this:
```xml 
<!-- diplaying error info plain (ERR-PNEU-LOW-PR-402) -->
<NODE tx="20 " ty="5" tz="30.3" rx="0" sxyz="5" view="errors,all" show="true" collapse="@anim:ERR_PNEU_LOW_PR_402">
  <!-- backround -->
  <NODE tx="2" ty="-0.01" tz="-2" rx="0" sxyz="4" view="errors,all" show="true">
    <MODEL file="planexy" texture="images/backround_color_error.png"/>
  </NODE>

  <!-- error name -->
  <NODE tx="0.1" ty="0" tz="0" rx="90.0" sxyz="0.05" view="errors,all" show="true">
    <TEXT rgba="#ffffffff" width="77" backrgba="#ffffff00" label="ERR-PNEU-LOW-PR-402"/>
  </NODE>

  <!-- optional error description -->
  <NODE tx="0.1" ty="0" tz="-1.2" rx="90.0" sxyz="0.02" view="errors,all" show="true">
    <TEXT rgba="#ffffffff" width="190" backrgba="#ffffff00" label="Low Pneumatic Pressure | The pneumatic system is operating below the required pressure."/>
  </NODE>

  <!-- optional potential causes or additional information -->
  <NODE tx="0.1" ty="0" tz="-2.7" rx="90.0" sxyz="0.02" view="errors,all" show="true">
    <TEXT rgba="#ffffffff" width="190" backrgba="#ffffff00" label="Recommended actions: This could be due to a leak, insufficient air supply, malfunctioning compressor, or pressure regulator issues. Check for leaks, verify air supply and compressor operation, and ensure that pressure regulators are correctly set."/>
  </NODE>
</NODE>
``

The Error Info Plane is simpler as the Sensor Info Plane, because it has no interactive element. 

First comes the parent node, if the error isn't active, all components of the Error Info Plane are hidden by the parent Node. 

```xml 
<NODE tx="20 " ty="5" tz="30.3" rx="0" sxyz="5" view="errors,all" show="true" collapse="@anim:ERR_PNEU_LOW_PR_402">
```

If the error is changed, change the variable for the `collapse` parameter. 
Also change the comment infront of the parent Node to match the error.

after that comes the backround for the Error Info Plane. 

```xml 
<!-- backround -->
<NODE tx="2" ty="-0.01" tz="-2" rx="0" sxyz="4" view="errors,all" show="true">
  <MODEL file="planexy" texture="images/backround_color_error.png"/>
</NODE>
```

The rest is text for displaying information about the error. 

```xml 
<!-- error name -->
<NODE tx="0.1" ty="0" tz="0" rx="90.0" sxyz="0.05" view="errors,all" show="true">
  <TEXT rgba="#ffffffff" width="77" backrgba="#ffffff00" label="ERR-PNEU-LOW-PR-402"/>
</NODE>

<!-- optional error description -->
<NODE tx="0.1" ty="0" tz="-1.2" rx="90.0" sxyz="0.02" view="errors,all" show="true">
  <TEXT rgba="#ffffffff" width="190" backrgba="#ffffff00" label="Low Pneumatic Pressure | The pneumatic system is operating below the required pressure."/>
</NODE>

<!-- optional potential causes or additional information -->
<NODE tx="0.1" ty="0" tz="-2.7" rx="90.0" sxyz="0.02" view="errors,all" show="true">
  <TEXT rgba="#ffffffff" width="190" backrgba="#ffffff00" label="Recommended actions: This could be due to a leak, insufficient air supply, malfunctioning compressor, or pressure regulator issues. Check for leaks, verify air supply and compressor operation, and ensure that pressure regulators are correctly set."/>
</NODE>
```

for changing these texts change in the `TEXT` node the `label` parameter to the desired text. 

# Image Marker Template

The Image Marker Template is not a component itself, but a template that is used for all the markers in the AR scene. 
This Template includes: 

- a visual indicator that the marker was detected. 
- a debug label to find out what the name of the marker is. 
- a standardized representation and implantation of a maker in code. 

![Screenshot_20250408_192016_Festo Didactic AR](https://github.com/user-attachments/assets/d8436ca0-573b-4ba7-addb-28baa2b245a1)

- ❶: This is the "marker was found" indecator.
- ❷: This is the debug text.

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

The `[...]` represents additional XML where the nodes are defined. Like an Sensor Info Plane or an Error Info Plane.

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
