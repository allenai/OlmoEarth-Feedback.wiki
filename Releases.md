### 12 Jan, 2025 ###

**Improvements/Optimizations**
* Updated names to remove 'me' from Admin view. 
* Add start/end to sample download since those are required fields
* Replaced a large query with many JOINs to optimize and address a slowdown in performance
* Cleanup API code



**Bug fix**
* Fixed a situation where a user could be assigned project admin rights
* Restrict users to only see projects they're assigned to
* Require tags to have a color
* Only require data if the metadata fields are required


***





### 12 Dec, 2025 ###

**Bug fix**
* Addressed an issue where a user was in a logged out state and couldn't login. - https://github.com/allenai/OlmoEarth-Feedback/issues/134
* Fixed an issue with some areas where previewing the area did not zoom into the area
* Fixed an issue where the name of the area was not displayed in the dataset creation error and deleting modal

**Improvements/Optimizations**
* Change the column header in the My projects screen from Progress to Data labled


**New documentation**
* Added [Area Management to OlmoEarth API](https://docs.olmoearth.allenai.org/area-management)

***

### 8 Dec, 2025 ###

**Bug fix**
* Fixed an issue where >1 basemap could be selected as the default

***

### 1 Dec, 2025 ###

**Bug fix**
* Fixed an issue where 'select all' was not selecting all

**Improvements / Optimizations**
* Removed the crossfade for time line when viewing a map in the OlmoEarth Viewer
* Added a default background so navigating from Viewer to Studio displays the correct color.

***

### 13 Nov, 2025 ###

**Bug fix**

* Fixed a bug where analytics were reported by organization instead of by project. 


***


### 4 Nov, 2025 ###

**New Features**
* OlmoEarth Viewer displays predictions of OlmoEarth fine-tuned models
* Require users to agree to EULA and read Privacy policy
* API and Studio documentation at [docs.olmoearth.allenai.org](https://docs.olmoearth.allenai.org) 

**Improvements / Optimizations**
* Multiple style improvements for consistent branding


***


### 27 Oct, 2025 ###

**New Feature**
* New landing screen

**Improvements / Optimizations**
* Updated annotation view with collapsable Time series and updated Grid view
* Multiple style improvements for consistent branding


***



### 14 Oct, 2025 ###

**Bug Fixes**
* Fixed an issue where filtering on My project would only allow name filtering
* Fixed an issue where annotation forms with read-only metadata or booleans with default values that had been saved as strings, would not save - https://github.com/allenai/OlmoEarth-Feedback/issues/102
* Restrict valid internal tag, tag group, and annotation metadata field names to alphanumerics, underscores, and dashes



***


### 6 Oct, 2025 ###

**Rolling out OlmoEarth name**  

We're excited to share that Earth System is being renamed **OlmoEarth**! The name is changing to better align with Ai2's overall branding while we continue to actively develop the overall platform. Naming changes you'll notice:

* New OlmoEarth logo
* New url: https://olmoearth.allenai.org (https://earth-system-studio.allen.ai/ will redirect to the new URL)
* Contact email: olmoearth@allenai.org 

**Bug Fixes**
* Fixed an issue where copying tags did not work
* Use annotation times to define task times. (Helps to ensure tasks without dates are not created)
* Consistent color picker
* Fixed issues with minimap displaying Areas
* Synchronized filter and manage column data
* Make sure the My queue project filter correctly filters by name, not by ID

**Optimizations**
* Fix UI name inconsistencies
* Update labels to consistently use sentence case


***

### 30 Sep, 2025 ###

**New Features**
* Rename Command center to Model studio

**Bug Fixes**
* Fixed an issue where the metadata group name was not being saved - https://github.com/allenai/Earth-System-Feedback/issues/95
* Fixed an issue where the basemap layer was not updating when in grid view - https://github.com/allenai/Earth-System-Feedback/issues/98
* Hide disabled users from dropdowns - https://github.com/allenai/Earth-System-Feedback/issues/90#issuecomment-3294053735
* Fixed an issue where the Sentinel imagery selected was reverting to a different sentinel image - https://github.com/allenai/Earth-System-Feedback/issues/87
* Fixed an issue preventing metadata boolean working correctly
* Limit edit metadata UI to display names. This prevents users from attempting to edit metadata that cannot be updated.

**Improvements / Optimizations**
* Dataset creation improvements. Work to improve the creation of new datasets
* Small UI style improvements
* Added an icon to indicate when results are filtered
* Improvements to reduce dataset generation time


***

 




### 15 Sep, 2025 ###

**Bug Fix**
* Fixed an issue preventing projects from being assigned to users. - https://github.com/allenai/Earth-System-Feedback/issues/94
* * To add users to projects, click the edit icon to activate the edit modal
* * Use the drop-down to select the project
* * To select multiple projects, hold the shift key down while clicking the projects
* * Click Update

***

### 12 Sep, 2025 ###

**New Features**

* Allow bulk updating of Project tasks - 
- - https://github.com/allenai/Earth-System-Feedback/issues/70
- - https://github.com/allenai/Earth-System-Feedback/issues/71
* Move Command Center link to main navigation - https://github.com/allenai/Earth-System-Feedback/issues/89
* Support GeoJSON dataset uploads
* Support lines in dataset uploads
* Paginating users



**Optimizations**

* Removed project users tab. Configuring users is now done exclusively in the All Users tab

***

### 2 Sep, 2025 ###

**Bug Fixes**

* Fix crash for task/image geometries that barely cross the antimeridian 
* Allow clearing of optional tag group fields  
* * https://github.com/allenai/Earth-System-Feedback/issues/88

**Optimizations**

* Minor UI updates to improve the look and feel of Studio

***

### 26 Aug, 2025 ###

**New Features**

* Added default ordering to basemaps and made them visible and configurable to Project Admins
* Option to delete datasets. The confirmation dialog box now displays the name of thing to be deleted
* Added a keyboard shortcut for saving annotations: https://github.com/allenai/Earth-System-Feedback/issues/85
* Small UI updates to improve the look & feel of Studio.
  
***


### 21 Aug, 2025 ###

**Bug Fixes**

* Fix tag group rename: https://github.com/allenai/Earth-System-Feedback/issues/83
* Fix start/end time annotation display glitch

***


### 11 Aug, 2025

**Workflow Improvements**

* Elimination of annotation 'tags'. All previous tags have been migrated to 'metadata field': 
* * https://github.com/allenai/Earth-System-Feedback/issues/7
* * https://github.com/allenai/Earth-System-Feedback/issues/25
* * https://github.com/allenai/Earth-System-Feedback/issues/35
* * https://github.com/allenai/Earth-System-Feedback/issues/46   

***


### 24 July, 2025

**Bug Fixes**

* Reverted a change to the API that prevented editing of allowed values of metadata enums

***


### 23 July, 2025

**New Features**

* Task ID is now available in the UI. https://github.com/allenai/Earth-System-Feedback/issues/72

***


### 22 July, 2025

**New Features**

* Optimize dataset area calculations: 
* * dataset calculations have been sped up 
* * dataset areas are not calculated when sources have not been requested 

**Bug Fixes**

* Metadata allowed values are now returned in sorted order: https://github.com/allenai/Earth-System-Feedback/issues/73

***

### 14 July, 2025

**New Features**

* Can create datasets with multiple data sources, imagery counts and time ranges: https://github.com/allenai/Earth-System-Feedback/issues/49

**Bug Fixes**

* Support tasks and images that cross the meridian

***

### 10 July, 2025

**New Features**

* Increase max dataset samples to 10,000: https://github.com/allenai/Earth-System-Feedback/issues/66
* Configurable bounding box colors: https://github.com/allenai/Earth-System-Feedback/wiki/Releases/_edit

***

### 2 July, 2025

**New Features**

* Adding Read only and default annotation metadata fields 
* Update dataset UI to save user state when clicking between tabs
* Allowing tabbing and typing in metadata fields https://github.com/allenai/Earth-System-Feedback/issues/13
* Adding copy icon to copy coordinates https://github.com/allenai/Earth-System-Feedback/issues/37
* Adds dataset csv upload validation
* Use annotation time instead of current time for fine-tuning windows
> * https://github.com/allenai/Earth-System-Feedback/issues/36
> * https://github.com/allenai/Earth-System-Feedback/issues/61


**Bug Fixes**

* Making sure metadata field is saved when updating
* Making sure comment field displays
* Reset polygon area on delete
* Make dropdowns clearable https://github.com/allenai/Earth-System-Feedback/issues/59

***

### 24 June, 2025

**New Features**

* Adding image slider to annotation images when there are multiple images. 
* Updating Favicon to reflect Ai2 logo 
* Ability to ingest Annotation Metadata fields from CSV for dataset creation 
* Enforce limits on the maximum dataset size 

**Bug Fixes**

* Annotation tag save bug is fixed https://github.com/allenai/Earth-System-Feedback/issues/53
* Shows a warning when loading a task too close to the poles to be rendered https://github.com/allenai/Earth-System-Feedback/issues/33
* Task count is accurate when selecting My Tasks in Project Tasks table 

***

### 17 June, 2025

**New Features**

* Filtering and sorting state is saved in the Project Tasks and My Queue sections, addressing the following issues:
> * https://github.com/allenai/Earth-System-Feedback/issues/31
> * https://github.com/allenai/Earth-System-Feedback/issues/19
> * https://github.com/allenai/Earth-System-Feedback/issues/18
> * https://github.com/allenai/Earth-System-Feedback/issues/16
> * https://github.com/allenai/Earth-System-Feedback/issues/14
> * https://github.com/allenai/Earth-System-Feedback/issues/11
* Adding a new dataset now responds immediately and executes expensive work in the background
* On tasks there is now a data view without a map that can be used for data entry when annotations are not displayable on a map - https://github.com/allenai/Earth-System-Feedback/issues/33
* Project and dataset creation process is now documented for Global Ecosystem Atlas
* Sentinel-2 imagery is now rendered using True Color Imagery by default

**Bug Fixes**

* The cookie widget is now hidden - https://github.com/allenai/Earth-System-Feedback/issues/43
* Annotation areas are now displayed with a dotted red line and bounding boxes are now displayed with an orange solid line - https://github.com/allenai/Earth-System-Feedback/issues/34
* Project renames are now reflected immediately
* Toggling thumbs up/down now works
* Linestrings are can now be visualized properly
* Only one dataset acquisition can run at a time per project
* Dataset status is now tracked more accurately and precisely
* Acquiring Sentinel-1 imagery now works

***

### 10 June, 2025

**New Features**

* Analytics Feature (Beta). Annotation analytics.
* Command Center Dataset Acquisition Feature

**Bug Fixes**

* Prevent assigning duplicated metadata to a task 
* Remove nonworking option for 500 rows per page https://github.com/allenai/Earth-System-Feedback/issues/30
* Projects are now sorted alphabetically by name 

***

### 5 June, 2025

**New Features**

* Ability to hide task map https://github.com/allenai/Earth-System-Feedback/issues/2
* Update Script used to load GEA data to create the project first 
* Adds ability to order metadata tags 
* Implement support for the ecosystem pixel classification fine-tuning
* Adding task metadata to task page legend 
* Improved automated testing

**Bug Fixes**

* Hiding metadata save button if no metadata 
* Default basemap can be configured by Ai2 Admin. https://github.com/allenai/Earth-System-Feedback/issues/12

