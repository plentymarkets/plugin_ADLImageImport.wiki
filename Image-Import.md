## General considerations

Each file name on the FTP will have the following naming convention: 
> [_Variation_External_ID_] _ [_Image_Position_] . [_Extension_]

For each image on the FTP server, the plugin will search for all the variations in Plenty, which external ID matches the one in the file name. All those variations need to be part of the same item. The image will be added to the item, on the specified position, and attached to all variations with the specified external ID.


## Importing images process

The process of importing images is based on a cron, which runs daily. All the files on the FTP are processed according to the previous general considerations. If a file is successfully imported, then it is deleted from the FTP. All the files left on the FTP server failed the import process because one of the following reasons:
* the file name does not follow the naming convention
* there are no variations with the specified external ID
* the image could not be attached to all variation that have the specified external ID
* wrong FTP credentials set in the plugin configuration
