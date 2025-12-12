# Using Views Data Export module to generate csv
1. Download and enable [module](https://www.drupal.org/project/views_data_export) 
2. Go to views and add view

   a. In View Settings, "Show: Index Default Solr Content Index for Islandora Lite"

   b. Check "Create a page"

3. In "Page" Display

   a. Have fields configured like this 

   <img width="300" alt="image" src="https://github.com/user-attachments/assets/88d3ee90-adb4-4aaf-9de3-25e8cffdac9d" />

   b. In pager, change "Use Pager: Display All Items"

   c. Save

4. Add Data Export Display

   a. In Format section "Data export", Click "Settings" change Accepted Request format to csv.

   b. In Format Section "fields", Click Settings and change as follow

   <img width="600" alt="image" src="https://github.com/user-attachments/assets/c4f5fff8-3914-4afd-90a6-dba2f440bb67" />

   c. In Path Settings, add a path e.g. /export . IMPORTANT: Add a filename in File Storage/Download Settings before saving. In "Attach to" choose page.

   d. For large datasets, in Export settings, change "Method:" to batch (batch size 100)

   e. Save

5. Go to the page url, find csv icon and click on it. Download file after export complete. 

Ensure csv format is same as below

<img width="1000"  alt="image" src="https://github.com/user-attachments/assets/25cc2ce1-a194-4332-9f5f-7d482f7f1bca" />


# Using Views Geojson module to generate json
1. Download and enable [module](https://www.drupal.org/project/views_geojson) 
2. Go to views and add view

   a. In View Settings, "Show: Index Default Solr Content Index for Islandora Lite"

   b. Check "Create a page"

3. Click "+Add" for displays and add GEOJSON Export

   a. Have fields configured like this 

   <img width="300" alt="image" src="https://github.com/user-attachments/assets/88d3ee90-adb4-4aaf-9de3-25e8cffdac9d" />

   b. In format, click settings next to GEOJSON. Map Data Sources should be "geolocation", Geolocation should be "Coordinates".

   c. In pager, change "Use Pager: Display All Items"

   d. Add a path to GEOJSON export (e.g./geojson-export)

   e. Save

4. Visit path (e.g.https://islandora.dev/geojson-export) and copy the text and save to a json file. Json ouput should look as below.

       You may encounter an error when visiting the page if you export a large data set (>5000). Run the following code in drush for the json file.

          Replace as needed
          * geojson_export: view machine name
          * geojson_export_1: Geojson Export's machine name

          `php -d memory_limit=-1 vendor/drush/drush/drush views:execute geojson_export geojson_export_1 > map.json`


   <img width="400"  alt="image" src="https://github.com/user-attachments/assets/4a63909e-5c32-4701-95c5-9f833f488983" />

   



# Using module
1. Install module
2. Place block

   a. Go to Structure > Block layout

   b. Click "Place block"

   c. Search for "LeafletJS"

   d. In block configuration, change configuration as needed. Upload the csv or json file in Location Data File

   <img width="500" alt="image" src="https://github.com/user-attachments/assets/b02606a3-e734-4502-944f-95b717139f4c" />

   Note: The file will be converted into .txt format with new file name after saving. 

   e. Save


# 10,000 locations map Example 

<img height="500"  alt="image" src="https://github.com/user-attachments/assets/d1a4b317-7d74-4d45-ad85-990de8888fd4" />

<img height="500"  alt="image" src="https://github.com/user-attachments/assets/3d8cc873-abeb-4185-aa7f-213244359491" />

