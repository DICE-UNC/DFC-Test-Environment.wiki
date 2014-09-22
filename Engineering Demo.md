## Features

* Format Registry
* Format Identification
* Format Conversion
* RodsWiki
* Ingest to CDR

## Dataset

* 20 file subset of "national design repository" engineering artifacts

## SERVERS and SETUP

### DFC test grid

* drexel account
* home directory with dataset loaded into it
* format registry indexer _not done_
* polyglot microservice + trigger
* format registry indexer already run on test dataset folder

### Test RodsWiki Server

* Home page/project page created
* Test login created
* Linked to DFC test irods grid
* _not done_

### Polyclone server

* http://polyglot.cci.drexel.edu
* _Done_

### Format Registry Server

* http://format-registry.cci.drexel.edu
* Still undergoing server migration, server configuration needed, but no software changes

### Digital Repository Server

* https://aig-data-dev.cci.drexel.edu
* _Done_

### Demo Laptop ###

* Web browser
* Self-signed certificate for https://aig-data-dev.cci.drexel.edu accepted and saved
* Local hostname alias for demo rodswiki server
* Demo RodsWiki pages bookmarked, logged into
* CDR webpage bookmark, logged into as administrator
* Curator's Workbench Installed
* Remote drive mounted via. samba share
* iDrop desktop setup to synchronize a local folder to the design repo irods collection

### Script

* Open MediaWiki, browse to collection, browse files
* Create new MediaWiki page, add brief description of dataset, link to file
* View format registry entry for simulation output
* Tag STEP file for conversion to STL (polyglot triggered in background, file identification triggered in background)
* Show link to conversion, show conversion results, show format registry link for STL
* Manually trigger iDROP synchronization if not already done in background
* Open folder share to repository server, copy all files over there
* Role change: Curator
* Open Curator's workbench, browse to deposited files
* Curate files (remove temp files, add collection level metadata, do some automatic metadata extraction from STEP file(s))
* Save METS file
* Browse to CDR, logged in as administrator, upload METS file to trigger ingest
* Role Change: Consumer
* Browse to CDR, show published entry