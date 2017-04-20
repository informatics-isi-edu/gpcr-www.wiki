### 2017-04-17 at USC
* Data Explorer official released at USC. Live support is provided through Slack 'gpcrde' channel. 

### 2016-10-24 at USC
* The target, construct, and biomass pages should be sorted differently. For example, the constructs can be sorted based on the date that it was last modified. [_Working on it_]
* Sorting of biomass and construct title (e.g. IMPT-1000) should be based on actual ID instead of lexical ordering. Eg. IMPT-9000 should appear before IMPT-10000. [_future work_]  
* Container_id is vague. We should replace this with well_id. However, the experiment_accession_id and well_id unique constraint only works for a subset of experiments. [_working on it_] 
* The ligand list is not comprehensive. Some are missing for existing users' experiments. We need to allow users to add their own ligands and detergent. [_Working on it_]
* Need a personalized sample template that get filled in by default when a sample is created.
* Need the ability to export a set of tables so the data can be integrated with other domain-specific software such as KNIME.   
* The drop-down list of IDs in the form is hard to use. It is difficult to remember the IDs. Descriptive drop-down is more useful. [_We are working on a version that will allow users to search the related entry based on any string_] 
* BUG
  * Link from target to construct page doesn't have the filter automatically applied
  