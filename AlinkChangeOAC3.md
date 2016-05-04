# AlinkChangeOAC3 #
Mass Change of "Links for Content Repositories"

## Requirements ##
+ Netweaver ABAP Stack &ge; 4.6D
+ Developer Access and Authorization

## Description ##
This utility allows ArchiveLink Administrators to perform a mass change of the configuration that is typically managed through Transaction Code (TC) _**OAC3**_.

## Use Cases ##
+ A business or technical event has necessitated the change of the Content Repository ID for a large block of _**Linkages**_.

## Installation ##
At a minimum the installation of the _**Core**_ components listed below is required. If desired, an optional installation step can be taken in order to create a custom transaction code to allow the utility to be called directly.

### Core ###
1. Execute TC _**SE80**_.
2. Find or Create a package "_**ZBC_ALINKUTILS**_".
3. Create a new program with the name "_**ZBC_ALINK_CHANGE_OAC3**_" in package "_**ZBC_ALINKUTILS**_".
4. Copy the contents of the file ["_**zbc_alink_change_oac3.abap**_"](https://github.com/InfoSpire/ArchiveLink-Utilities/blob/master/AlinkChangeOAC3/ZBC_ALINK_CHANGE_OAC3.abap) to the newly created program.
5. Save and Activate the program.

### Optional (Z-TCode) ###

## Usage ##
In order to create

## Additional ##

## License ##
The Apache License v2.0 is used for all development objects.
[Apache License](../blob/master/AlinkChangeOAC3/LICENSE)