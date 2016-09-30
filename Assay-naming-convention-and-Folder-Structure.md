##Assay naming convention
* SDS Page: `<globus_id>-<experiment_id>-<other_user_defined_attributes>.[jpeg|jpg|tiff|png]`
  - The iobox will check the `<globus_id>`. If it doesn't exist, the upload will fail. 
  - If the `<experiment_id>` exist, the file will be associated with the `<experiment_id>`. 
* SEC data: `<globus_id>-<experiment_id>-<container_id>-<other_user_defined_attributes>.CDF`
  - The iobox will check the <globus_id>. If it doesn't exist, the upload will fail. 
  - If the <experiment_id> and <container_id> exist, the file will be associated with the sample with <experiment_id> and <container_id> values. 
