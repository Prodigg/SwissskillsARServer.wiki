# Marker specification 

The markers use for the name a GUID witch is also used for generating them. A marker is a DataMatrix code. Eatch DataMatrix is a 354 x 354 300 dpi JPG image.

These markers have their GUID encoded in the data of the DataMatrix.

The pictures of the markers use as their filename their GUID. 

>[!IMPORTANT]
>This is **NOT** a QR-Code a QR-Code reader will not work. Please use a scanner for a DataMatrix. 

# generate markers

This section describes how to generate the markers.

## Generate GUID

First a UUID for the marker must be generated. 

For this task, any GUID generater can be used. 

>[!TIP]
>[Dev Toys](https://devtoys.app/) has a reliable GUID generator. Witch was used for generating all GUIDs for this project. 

A GUID looks something like this `1267b7a8-4388-4fd1-9212-f7d317224d94`. 

Generate for eatch marker a new GUID. 

## generate DataMatrix

For generating the DataMatrix you may use any generator. 
We recomend a 354 x 354 300 dpi JPG image for the DataMatrix. 

>[!TIP]
>All DataMatrixes where generated with the following website: [barcode-generator.de](https://www.barcode-generator.de/de/datamatrix-erstellen/Datamatrix). 
>Remember to configure the generator correctly to the specification. 

## Finishing touches

After generating the Markers, name the images after the GUID that was used during their generation. If this information isn't avalable, scan the markers to get the GUID. 

When printing these markers, make shure they are 3x3 cm.

The markers should look like this:

![5c7d8221-0852-418d-a3ef-e39b266c6bf8](https://github.com/user-attachments/assets/6556d448-755e-45b1-8cd0-ed2db38da4c7)

The name of the marker is this: `5c7d8221-0852-418d-a3ef-e39b266c6bf8.jpg`


