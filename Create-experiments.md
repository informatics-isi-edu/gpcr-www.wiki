Steps to create experiments and samples: 

1. [Create new Standard Operating Procedure (SOP) if not-exist] (https://staging.gpcrconsortium.org/chaise/recordedit/#1/experiments:SOP)
2. [Create new Experiment Type if not-exist] (https://staging.gpcrconsortium.org/chaise/recordedit/#1/experiments:Experiment_Type) (Optional)
3. [Create New Experiment] (https://staging.gpcrconsortium.org/chaise/recordedit/#1/experiments:Experiment)
4. [Identify biomass to be used for the experiment] (https://staging.gpcrconsortium.org/chaise/search/#1/gpcr_browser:biomassprodbatch_gui)  
5. [Add Samples to experiment] (https://staging.gpcrconsortium.org/chaise/recordedit/#1/experiments:Sample)

Browsing Data:

* [Experiments] (https://staging.gpcrconsortium.org/chaise/search/#1/experiments:Experiment)
* [Samples] (https://staging.gpcrconsortium.org/chaise/search/#1/experiments:Sample)
* [Detergent] (https://staging.gpcrconsortium.org/chaise/search/#1/experiments:Detergent)
* [Ligand] (https://staging.gpcrconsortium.org/chaise/search/#1/experiments:Ligand)
* [Purification] (https://staging.gpcrconsortium.org/chaise/search/#1/experiments:Purification)

## Assay naming convention
* SDS Page: `<globus_id>-<experiment_id>-<other_user_defined_attributes>.[jpeg|jpg|tiff|png]`
  - The iobox will check the `<globus_id>`. If it doesn't exist, the upload will fail. 
  - If the `<experiment_id>` exist, the file will be associated with the `<experiment_id>`. 
* SEC data: `<globus_id>-<experiment_id>-<container_id>-<other_user_defined_attributes>.CDF`
  - The iobox will check the <globus_id>. If it doesn't exist, the upload will fail. 
  - If the <experiment_id> and <container_id> exist, the file will be associated with the sample with <experiment_id> and <container_id> values. 
