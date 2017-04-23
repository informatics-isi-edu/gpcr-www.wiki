1. [Create experiments and samples](https://github.com/informatics-isi-edu/gpcr-www/wiki/Create-experiments-and-data-submission-SOP#1-create-experiments-and-samples)
2. [Submitting request for biomass production](https://github.com/informatics-isi-edu/gpcr-www/wiki/Create-experiments-and-data-submission-SOP#2-submit-request-for-biomass-production)
3. [Edit the detail of experiments and samples](https://github.com/informatics-isi-edu/gpcr-www/wiki/Create-experiments-and-data-submission-SOP#3-edit-the-detail-of-experiments-and-samples)
4. [Submit experiment results to IOBox for automatic ingest](https://github.com/informatics-isi-edu/gpcr-www/wiki/Create-experiments-and-data-submission-SOP#4-submit-experiment-results-eg-assets-to-iobox-for-automatic-ingest)
5. [Modify assets metadata](https://github.com/informatics-isi-edu/gpcr-www/wiki/Create-experiments-and-data-submission-SOP#5-modify-assets-metadata)
6. [Checking assets summary](https://github.com/informatics-isi-edu/gpcr-www/wiki/Create-experiments-and-data-submission-SOP#6-checking-assets-summary)

## 1. Create experiments and samples: 

1. [Create New Experiment](https://data.gpcrconsortium.org/chaise/recordedit/#1/experiments:experiment). If you haven't logged in, the app will redirect you to a login page. Please use your globusid to login. 

![Create an experiment](https://github.com/informatics-isi-edu/gpcr-www/blob/master/wiki-images/experiment_create.png?raw=true)

2. Add samples to the experiment by clicking `Add` on top of the sample table on the experiment page. This action will automatically set the proper experiment_id in the sample. You can also create a sample by choosing [`create` then `sample`](https://data.gpcrconsortium.org/chaise/recordedit/#1/experiments:sample) from the menu bar. There are 4 sections on the sample form: 

    1. Sample unique name, construct and biomass information. If you plan to use an existing biomass for the experiment, please enter both the construct and existing biomass ids. If you plan to request for the biomass production, please enter the construct id and fill in section 2. 
    2. Biomass Request information. Skip if an existing biomass will be used. 
    3. Experiment detail that will be done to this sample. 
    4. SEC configuration. Enter the configuration detail if you plan to run the sample to the Agilent SEC device. The exported csv file of a set of samples will contain the configuration information that can be imported to the device.
 
![Create an experiment](https://github.com/informatics-isi-edu/gpcr-www/blob/master/wiki-images/experiment_detail2.png?raw=true)
![Create an experiment](https://github.com/informatics-isi-edu/gpcr-www/blob/master/wiki-images/sample_detail.png?raw=true)

3. Create an experiment or sample by copying the content from an existing record as a starting point. 
  1. Search for the experiment or sample that you want to copy from.
  2. On the detail page of the record, click `copy` on top of the page. This will lead you to a new form with the content prefilled by the existing record. 

![Create an experiment](https://github.com/informatics-isi-edu/gpcr-www/blob/master/wiki-images/sample_copy.png?raw=true)
![Create an experiment](https://github.com/informatics-isi-edu/gpcr-www/blob/master/wiki-images/sample_copy2.png?raw=true)
  

## 2. Submit request for biomass production 
* [Search for a set of samples that need to have the biomass produced](https://data.gpcrconsortium.org/chaise/search/#1/experiments:sample)
* After the list is reviewed, click `export csv` on the top of the list. 
* Use the exported csv file as an input to request a batch of biomass production:

![Create an experiment](https://github.com/informatics-isi-edu/gpcr-www/blob/master/wiki-images/sample_export.png?raw=true)
![](https://raw.githubusercontent.com/informatics-isi-edu/gpcr-www/master/wiki-images/step_bio.png) 

## 3. Edit the detail of experiments and samples
* The experiments and samples can be edited any time. You can choose [`search->experiment`](https://data.gpcrconsortium.org/chaise/search/#1/experiments:experiment) or [`search->sample`](https://data.gpcrconsortium.org/chaise/search/#1/experiments:sample) from the [menu bar](https://data.gpcrconsortium.org/chaise/search/#1/experiments:experiment). Once the individual record is identified, click the `edit` link on top of the page to edit the content. 

## 4. Submit experiment results (e.g. assets) to iobox for automatic ingest
* Contact Jeff Sui to set up a shared folder that you can drop your assets into. 
* Please use the following file naming convention for your assets. 

### SDS Page
* IOBox Folder
  - Pattern: `<userid>` 
  - Example: jdoe
  - Note: The file must be placed under userid folder in IObox input folder. The `<userid>` folder will be stored as `user_folder` in our catalog available for searching. 
* Filename
  - Pattern: `<experiment_id>_<other_user_defined_attributes>.[jpeg|jpg|tiff|png]`
  - Examples: `GPCRUSC20160929EXP1_test.png`, `NA_apples_and_oranges.tiff`
  - Note: 
    - If the `<experiment_id>` exist, the file will be associated with the `<experiment_id>`. 
    - `<experiment_id>` can be set to 'NA' if experiment_id is not available. However, users will have to login to the data browser later to set appropriate experiments associated with the assets. 

### SEC data
* IOBOX Folder
  - Pattern: `<userid>`
  - Example: `jdoe`
  - Note: The aia directory (generated by the instruments) must be placed under userid folder in IObox input folder. The `<userid>` folder will be stored as `user_folder` available for searching. 

* SEC Filename
 - Pattern: `<experiment_id>_<well_id>_<other_user_defined_attributes>.aia/<signal>.cdf`
 - Example: `GPCRUSC20160929EXP1_1_size_exclusion.aia` or `NA_my_metadata.aia`
 - Note: 
    - If the `<experiment_id>` and `<well_id>` exist, the file will be automatically associated with the sample with `<experiment_id>` and `<well_id>` values. 
    - If `NA` is used as a prefix, the asset will be uploaded without any association. Users will have to login to the data browser later to set appropriate sample associated with the asset. 

### Example Folder Structure
```
...iobox/Documents
    |outbox
        |---fcs (contains fcs files)
        |---assay (contains all the sec and sds_page files)
            |---jdoe
                |---GPCRUSC20160929EXP1_test.png (SDS_PAGE file to be uploaded)
                |---GPCRUSC20160929EXP1_1_size_exclusion.aia (SEC folder to be uploaded) 
                    |---Signal1.cdf
                    |---Signal2.cdf
                    |---Signal3.cdf
    |---failure (failed files stored here)
    |---retry (attempts will be made to upload files in this folder)
    |---success (successfully uploaded files are moved here)
    |---transfer (Not used in current configuration)
    |---config (contains configuration files)
    |---log (contains log file)
    |---reports (contains reports)                  
```

## 5. Modify assets metadata 
For `sds_page`, `sec`, and `cpm` assets that were submitted without a proper experiment_accession_id or sample_accession_id, users will need to login to the GPCR Data Explorer to assign them to the right experiments and samples. 
* SDS Page
  * [Browse the existing sds_page assets](https://data.gpcrconsortium.org/chaise/search/#1/assets:sds_page)  for unassigned experiment. 
  * [Search for the experiment that you want to attach the sds_page to](https://data.gpcrconsortium.org/chaise/search/#1/experiments:experiment). Click on the specific experiment, then use `Add` on top of the sds_page table to add the assets. 
* SEC: 
  * [Search for the SEC assets of interest](https://data.gpcrconsortium.org/chaise/search/#1/assets:sec). Click the individual SEC without any `sample_accession_id`. This will lead to a detailed page associated with the SEC file. Then click **edit record** to assign the sample to the SEC asset. 
  * You can also [search for the sample that you want to attach the SEC asset to](https://data.gpcrconsortium.org/chaise/search/#1/experiments:sample). Click on the specific sample, then use `Add` on top of the SEC table to add the assets. 
* CPM: 
  * [Search for the CPM assets of interest](https://data.gpcrconsortium.org/chaise/search/#1/assets:cpm). Click the individual SEC without any `sample_accession_id`. This will lead to a detailed page associated with the CPM file. Then click **edit record** to assign the sample to the SEC asset. 
  * You can also [search for the experiment that you want to attach the SEC asset to](https://data.gpcrconsortium.org/chaise/search/#1/experiments:experiment). Click on the specific experiment, then use `Add` on top of the CPM table to add the assets. 

## 6. Checking assets summary
* visit [assets summary](https://data.gpcrconsortium.org/chaise/recordset/#1/assets:assets_summary) for overall status. Here is an example of the screenshot. 
![Assets summary screenshot](https://github.com/informatics-isi-edu/gpcr-www/blob/master/wiki-images/assets_summary.png)