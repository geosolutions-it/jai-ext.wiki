# Release Procedure

## Preliminary steps
Make sure to prepare proper subfolders required by the next release steps.
* Go to [**demo.geo-solutions.it**](http://demo.geo-solutions.it) and login as _root_ via **SSH**. 
* Create the folder _/home/www/share/github/jai-ext/releases/1.0.X/XXX_ where _XXX_ is the new version name.

## Release steps

Note that we define _SNAPSHOT_VERSION_ as the current version of the **Jai-Ext** project and _NEW_VERSION_ as the version of the new release.

1. Go to the [**GeoSolutions Jenkins page**](http://build.geo-solutions.it/jenkins/)
2. Search for the project **JAI-Ext-release**
3. Click on the _Configure_ button
4. Edit the Git commit messagges _Renamed pom version NEW_VERSION_, _Tagging NEW_VERSION release_, _Back to SNAPSHOT_VERSION_. This will avoid to have equal commit names.
5. Edit the ```find . -name "*.xml" -exec sed -i 's/NEW_VERSION/SNAPSHOT_VERSION/g' {} \;``` and ```find . -name "*.xml" -exec sed -i 's/SNAPSHOT_VERSION/NEW_VERSION/g' {} \;``` commands in order to change the version in all the files and then return to the snapshot version.
6. Schedule a new build.
7. Update Readme and Wiki homepage to point to the new version