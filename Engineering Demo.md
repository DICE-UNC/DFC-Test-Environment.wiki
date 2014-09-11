## Features

* Format Registry
* Format Identification
* Format Conversion
* RodsWiki
* Ingest to CDR

## Dataset

* Snake Robot?
* Something engineer'y
* Quick mention of CIBER-U?

## Software Dependencies

### Server

* iRODS 4.0
* Polyglot Microservice
* Polyglot Microservice AVU trigger

### Local

* iDrop folder sync client
* Curator's Workbench

## Demo Script

### Setup

* Local software requirements installed.
* Snake Robot dataset in local folder sync'd to iRODS folder.

### Script

* Take source files in work folder, run a simulation (or something?), save new result file.
* File is synchronized to iRODS
* File identification is invoked
* Open MediaWiki, browse to collection, view simulation output.
* Create new MediaWiki page, add brief description of results, link to file.
* View format registry entry for simulation output
* Tag simulation output for conversion to "open" format
* Polyglot invoked
* Show link to conversion, show conversion results
* Open folder share to repository server, copy all files over there
* Role change: Curator
* Open Curator's workbench, browse to deposited files
* Curate files (remove temp files, add metadata, do some automatic metadata extraction?)
* Ingest bundle into CDR
* Browse to CDR, show published entry