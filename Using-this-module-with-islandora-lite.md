## Using Views Data Export module to generate csv
1. Download and enable [module](https://www.drupal.org/project/views_data_export) 
2. Go to views and add view

   a. In View Settings, "Show: Index Default Solr Content Index for Islandora Lite"

   b. Check "Create a page"

3. In Page Settings

   a. Have fields configured like this 

   <img width="300" alt="image" src="https://github.com/user-attachments/assets/88d3ee90-adb4-4aaf-9de3-25e8cffdac9d" />

   b. In pager, change "Use Pager: Display All Items"

   c. Save

4. Add Data Export Display

   a. In Format section "Data export", Click "Settings" change Accepted Request format to csv.

   b. In Format Section "fields", Click Settings and change as follow

   <img width="600" alt="image" src="https://github.com/user-attachments/assets/c4f5fff8-3914-4afd-90a6-dba2f440bb67" />

   c. In Path Settings, add a path e.g. /export . IMPORTANT: Add a filename. In "Attach to" choose page

   d. For large datasets, in Export settings, change "Method:" to batch (batch size 100)

   e. Save

