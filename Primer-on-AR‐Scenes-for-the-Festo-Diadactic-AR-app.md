# purpose

This section is a short introduction for writing configuration files for AR-Scenes in the Festo Diadactic AR App. 

>[!NOTE]
>This outlines only the minimum information required to interact with the AR configuration of this project. It is neither comprehensive documentation nor a comprehensive beginner's guide.

These are points that are used in the AR-Scene and are only brefly documented in the [official documentation](https://ip.festo-didactic.com/InfoPortal/AR/doc/fdar_en_latest.html).

# File Structure

When writing configurations, there isn't really a fixed file structure. 
This is more a recomendationa and how it is done in this project. 

The first configuration is named `index.xml` inspired from `index.html` witch is the landing page for a website. 

From this configuration, the other scenes can be accsessed. In the `index.xml` all other AR-Scenes are specified. 

When using other recorces it is recomendet that directories are used for oranisation purposes. 

# NODES

`NODES` are used all over the place to group components or to transform them. The `NODES` are used to define position, oriantation and size of a component. `NODES` may also be used to hide a group of components. 

A `NODE` may look like this:

```xml 
<NODE tx="0" ty="0" tz="0" rx="0" sxyz="17" show="true">
  
</NODE>
```

# TEXT

The `TEXT`component is used to display text in the AR-Scene. 

A `TEXt` component may look like this:

```xml
<TEXT rgba="#000000ff" width="140" backrgba="#ffffff88" label="Marker Controlpannel_Marker.jpg"/>
```

The `width` specifies, when a line brake should occure. 

# MODEL 

The `MODEL` component is used to display models in the AR-Scene. `MODEL` may also be used to display 2D images with the `planexy`. 

## planexy

When displaying a flat plain a undocumented festure of the `MODEL` component may be used. 
This feature is used all over the place in the AR-Scene of this project. 

Here is a Example: 
```xml
<MODEL file="planexy" texture="images/marker_found_white.png"/>
```

# more information

For more information visit the [official documentation](https://ip.festo-didactic.com/InfoPortal/AR/doc/fdar_en_latest.html) from Festo Diadactic.