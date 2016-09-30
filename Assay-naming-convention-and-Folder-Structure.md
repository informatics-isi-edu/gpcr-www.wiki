# SDS Page
## Folder
 - Pattern: <userid> 
 - Example: jdoe
 - The file must be placed under userid folder in IObox input folder

## Filename
  - Pattern:  `<experiment_id>_<other_user_defined_attributes>.[jpeg|jpg|tiff|png]`
  - Examples: GPCRUSC20160929EXP1_test.png, NA_apples_and_oranges.tiff
  - If the `<experiment_id>` exist, the file will be associated with the `<experiment_id>`. 
   - The iobox will check the <userid>. If it doesn't exist, the upload will fail. 
  - <experiment_id> can be set to 'NA' if experiment_id is not available

***

# SEC data
## Folder
- Pattern: <userid>\<experiment_id>_<container_id>_<other_user_defined_attributes>.aia
- Example: jdoe\GPCRUSC20160929EXP1_1_size_exclusion.aia

## Filename
 - Pattern: <signal>.cdf
 - Example: Signal1.cdf
  - The iobox will check the <userid>. If it doesn't exist, the upload will fail. 
  - If the <experiment_id> and <container_id> exist, the file will be associated with the sample with <experiment_id> and <container_id> values. 

***

# Example Folder Structure
```
...iobox
    |---fcs (contains fcs files)
    |---assay (contains all the sec and sds_page files)
          |---input 
                 |---jdoe
                       |---GPCRUSC20160929EXP1_test.png (SDS_PAGE file to be uploaded)
                       |---GPCRUSC20160929EXP1_1_size_exclusion.aia (SEC folder to be uploaded) 
                             |---Signal1.cdf
                             |---Signal2.cdf
          |---failure (failed files stored here)
          |---retry (attempts will be made to upload files in this folder)
          |---success (successfully uploaded files are moved here)
          |---transfer (Not used in current configuration)
    |---config (contains configuration files)
    |---log (contains log file)
    |---reports (contains reports)
                       

```