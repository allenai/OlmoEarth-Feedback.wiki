

# Getting Started with OlmoEarth Studio
## Project Admin Guide ##

##### Last updated: 7 Oct, 2025



Welcome to **OlmoEarth (OE) Studio**\!

In this guide, you’ll learn how to navigate OE Studio as a **Project admin**. 

Project admins can:

* Create and manage projects and their tasks  
* Add **users** and assign them annotation and review tasks  
* Access all functions related to annotation 

Before you begin, please ensure your OlmoEarth Studio account is active — you’ll receive an email confirming your access. To sign in, follow these steps: 

1. Go to [https://olmoearth.allenai.org](https://olmoearth.allenai.org)  
2. Click **My projects** to get started   
3. Sign in using the Google account you provided in your platform access request.

This Getting Started Guide walks you through the annotation process for creating labeled data, using the following common steps: 

 
<img width="1523" height="360" alt="OE Studio workflow diagram (2)" src="https://github.com/user-attachments/assets/e408ed16-ca2a-4736-b0ce-6ae7e62f6c8d" />


 

# General Platform Navigation 

After signing in, you will see a sidebar containing the following items:

| Sidebar | Function |
| :---- | :---- |
| [My queue](#my-queue) | View all tasks assigned to you for annotation or review |
| [My projects](#my-projects) | View all your projects; selecting a project will reveal the following project-specific items directly beneath here (indicated by **↳**) |
| ↳ [Project tasks](#project-tasks) | Manage annotation tasks based on a single image tile |
| ↳ [Project settings](#project-settings) | Configure views, user permissions, and project tags |
| ↳ [Annotation tags](#build-annotation-form) | Create and edit the project’s annotation tags and metadata |
| ↳ [Basemaps](#basemaps) | Configure map layers |
|  [Model studio](#model-studio) | Build datasets that automatically generate annotation tasks |
| [All users](#create-users) | Add, view, or remove users on the project |
| [Analytics](#analytics) | View metrics and reports for a selected project |

Further explanations of each sidebar item are in the sections that follow and linked above. 

---

# Project creation 

## My projects 

**My projects** display all projects within your organization. As a **Project Administrator**, you can manage any project and assign annotation or review tasks to users across all projects.

Click Add project **＋**  in the top-right corner to create a new project. Give the project a name and description, then save it.  


# Project settings 

Use the **Project settings** page to create a dataset for annotation tags, n annotation dataset, configure annotation work and user permissions.

### ➊ Default view

Select the default view. Users can change the view in their annotation projects.  
- **Timeline** \- Supports the display of available project imagery over time  
- **Grid** \- Displays project imagery in a grid view so images can be compared simultaneously  
- **Fullscreen** \- Annotation map is full screen  
- **Data** \- Displays available data for the individual annotation 

### ➋ Label type(s)

Select the type of label(s) for annotating or reviewing  
- **Point** \- User annotates or reviews a single point  
- **Polygon \-** User annotates or reviews a polygon  
- **Line \-** User annotates or reviews a line

### ➌ Toggles 

- **Allow custom tags** \- allow users to create a custom tag for a task  
- **Allow image annotations** \- allow users to upload an image to a task they are annotating or reviewing. For example, an image from the ground near the annotation area.   
- **Enable point annotation bounding boxes** \- If **Point** label type has been selected, optional bounding boxes can be enabled to make it easier to locate the point.  

### ➍ Task access 

Specify what users can do with tasks in the project. Options are from most restrictive to least restrictive. 

### ➎ Add a tag to project / Project tags

Add optional tags available for users to select while they annotate tasks. For example, tags like ‘skipped’ or ‘escalated’. These project tags display on the **Project tasks grid** in the Metadata column.  

After making adjustments, click Update project settings to apply them.

# Build annotation form  

## Annotation tags

Here is where you build the form that the annotators will use for annotating data. Tags or metadata are required before data can be annotated. 

### ➊ Metadata

Configure the metadata for your annotation form.  

Note that you can add a subtitle to the annotation form by replacing Untitled metadata group with a name. 

<img width="525" height="556" alt="Annotation form" src="https://github.com/user-attachments/assets/a7360d01-4eb5-4c3e-9a40-74d921d46dc8" />


Data types available for metadata:

1. Text  
2. Number  
3. Boolean  
4. Enum  
5. Multi-Value enum  
6. [Tag group](#➌-tag-groups) \- select a tag group to include in the annotation form. See [Tags](#➋-tags) and [Tag groups](#➌-tag-groups) below for more information on configuring tag groups.   
   

### ➋ Tags 

Create individual enums (tags)  that can be grouped together and shared across projects. For example, if you have a set of descriptors annotators will use across projects, creating a tag group allows you to share the set of enums with other projects. 

Editing the names and color of tags and removing or adding tags to groups is done here. 

You also have the option to copy tags from another project.

### ➌ Tag groups 

Create tag groups and view the enums that make-up the previously created tag groups. 


# Basemaps 

To set a new default basemap for your project:

1. Editing the current default basemap and uncheck the default box. Save your changes.  
2. Edit the basemap you want to make the new default, check the default box and save.

To add a new basemap, click Add Basemap to project and complete the fields.  


# Build task dataset 

## Model studio 

In the future, the **Model studio** will be the central workspace for generating, training, and deploying models. During this **OlmoEarth Platform preview period**, the only fully available feature in the Model studio is annotation task dataset creation. In this section, we’ll focus on creating an imagery dataset for users to annotate and label.   
Note: It typically takes a few hours, but may take up to 24-hours to generate a task dataset. 

To start, click Add dataset in the upper-right corner. Doing so will open a dialog which will prompt you to:

### ➊ Create annotation tasks 

Toggle Create annotation tasks on to create a dataset with imagery to annotate.  See [[Project task > Add a task](https://github.com/allenai/OlmoEarth-Feedback/wiki/_new#--add-a-task)] for more information.

### ➋ Select project

Select the project that you want this dataset associated with.  

### ➌ Select area 

There are three options for selecting an area; two are for OlmoEarth to pull in data and the third to import your own data.

#### OlmoEarth pulls in data 

#####  Draw on map

1. Select the polygon tool in the top-right of the map. Then, click the map to create points/vertices. To complete your polygon, click the first point or press Enter. Your drawn area must be \< 20,000km2  
2. You will then need to select a *grid size*. This is the unit/size that an annotator will be required to annotate (e.g., label everything within this 2km2 area).   
3. [[Select data sources|https://github.com/allenai/OlmoEarth-Feedback/wiki/_new#-select-data-sources]]

#####  Input coordinates

1. Enter bounding box coordinates or a [.wkt formatted set of coordinates](https://en.wikipedia.org/wiki/Well-known_text_representation_of_geometry).   
2. You will then need to select a *grid size*. This is the unit/size that an annotator will be required to annotate (e.g., label everything within this 2km2 area).   
3. [[Select data sources|https://github.com/allenai/OlmoEarth-Feedback/wiki/_new#-select-data-sources]]

#### Import your own dataset 

#####  Upload file

1. Upload a CSV or GeoJSON file. You can download a sample file that will help you with the file format.   
   1. Indicate if you want to create annotations grouped by task\_name   
   2. Indicate if you want to import metadata from the file columns or properties. Metadata and tags can also be created manually in the [Annotation tags screen](#build-annotation-form) after the dataset is created.   
2. Indicate the size of the buffer around annotations  
3. [[Select data sources|https://github.com/allenai/OlmoEarth-Feedback/wiki/_new#-select-data-sources]]

### ➍ Select data sources

By default, all projects and tasks include OpenStreetMap and ESRI satellite composite imagery. Instructions to add other maps  in the [[Basemaps|https://github.com/allenai/OlmoEarth-Feedback/wiki/_new#basemaps]] section.

Available data sources include:

* **Sentinel-1**: Satellite radar  
  * Time range: 2014-10-10 to present  
  * Resolution: 10m  
  * Description: Radiometrically terrain corrected SAR imagery derived from the Sentinel 1 Level 1 GRD product. The resolution of Sentinel-1 is 10 meters and  a revisit time of approximately every 12 days.  
* **Sentinel-2**: Optical imagery  
  * Time range: 2015-06-27 to present  
  * Resolution: 10-60m, 10m for most bands  
  * Description: The Sentinel-2 program provides global imagery in thirteen spectral bands at 10m-60m resolution and a revisit time of approximately five days. This dataset contains the global Sentinel-2 archive, from 2016 to the present, processed to L2A (bottom-of-atmosphere).  
* **Landsat**: Optical imagery  
  * Time range: 1982-08-22 to present  
  * Resolution: 30m  
  * Description: Landsat Collection 2 Level-2 data from the Thematic Mapper (TM) onboard Landsat 4 and 5, the Enhanced Thematic Mapper Plus (ETM+) onboard Landsat 7, and the Operational Land Imager (OLI) and Thermal Infrared Sensor (TIRS) onboard Landsat 8 and 9\.   
* **NAIP**: Optical imagery (US only)  
  * Time range: 2010-01-01 to 2023-12-31  
  * Resolution: 1m  
  * Description: NAIP provides US-wide ([contiguous US](http://bboxfinder.com/#24.744000,-124.784000,49.346000,-66.951000), [Hawaii Big Island](http://bboxfinder.com/#19.059000,-156.003000,20.127000,-154.809000), [Puerto Rico](http://bboxfinder.com/#17.871000,-67.316000,18.565000,-65.596000), [US Virgin Islands](http://bboxfinder.com/#17.622000,-64.940000,17.814000,-64.560000)), high-resolution aerial imagery.  This dataset includes NAIP images from 2010 to the present.

Indicate in *Count* the number of images from the timeframe you create with *Start date* and *End date* for your dataset. Images with the least cloud cover will be acquired for this date range. 

Note: Imagery may not always be available in all locations for any particular day*.*

### ➎ Dataset name

Make sure to fill in the *dataset name* field.

### ➏ Review selections and acquire dataset

Review all fields then click  Acquire dataset . This process may take minutes to several hours depending on the size of the dataset. 

After the dataset is generated (*Status* set to “completed”), individual images/titles will populate as individual tasks in **Project tasks**.


# Create users 

Use the **Create users** page to add and manage the people who can access your project(s).

To add a new user, click  **＋** Add user and populate the associated fields. OlmoEarth Studio uses Google for authentication, so make sure the user you add has a Google or Google-managed email address.

Assignable roles include:

* **Project admin**: (your role)  
* **User**: Can receive annotation tasks and review the work of other users. As a project admin, you can further fine-tune this role’s permissions in **Project settings**.

---

# Project tasks 

Upon selecting a project, you will be taken to **Project tasks**, where any tasks linked to the project will appear. 

### ➊  Add a task 

Although you can add/create new tasks from this screen, the recommended workflow is to generate tasks via the [**Model studio**](#➊-create-annotation-tasks)**/Datasets workflow**. If the Create annotation tasks toggle is on, datasets created there will automatically generate a corresponding set of tasks, which then populate this page for assignment and tracking. 

To create a new task manually, click  Add task **＋**  in the top-right corner of the table and configure it in the dialog that appears. 

To update, delete, or download a task, click the corresponding icon in the same row as the task you want to manage. 

### ➋ Assign a task

Click  Auto assign  to distribute tasks automatically. This will open a dialogue where you can specify how many annotation and review tasks each user should receive. 

To assign tasks manually, find the task, double-click the *Annotator* or *Reviewer* field, and select a user from the dropdown. 

### ➌ Update tasks

To update tasks individually, click the pencil icon on the row of the task you want to update

To update multiple tasks at once, tick the checkboxes next to the tasks you want to edit, or tick the checkbox in the top row to select all tasks. Click Bulk Actions  and select the field to edit. You may select a single value that will overwrite the current data. 

### ➍ Download tasks

To download a json file with the annotation data from any task, click the download icon on the row of the task you want to download. 

---

# Annotate / review annotations

## My queue 

Users can look at **My queue** to see all tasks assigned to them for annotating and/or reviewing. They can also filter and sort the tasks to customize their workflow.

## My projects

User are able to view projects and tasks according to permissions configured by a project admin in the project  [task access](#➍-task-access). They can also filter and sort the tasks to customize their workflow.

# QC annotations

## Analytics 

The **Analytics** dashboard provides a snapshot of project-level annotation metrics. 

To begin, select a project using the *Select project* dropdown. The dashboard will refresh with data for the selected project. Use the **Annotation analytics** and **Workflow analytics** tabs to gain different insights on the project.

Note: This page is currently in beta and the feature set is still evolving. 

### Annotation analytics

Summarizes labeling output using tables and charts. Toggle **Tag report** and **Metadata report** to switch between tag-based views (count and distribution of each label) and metadata views (breakdowns for each custom field) respectively.

### Workflow analytics

Visualizes the distribution of work among users. Toggle **Annotator report** and **Reviewer report** to switch between count and distribution for the respective task type, helping you spot bottlenecks and imbalances.

