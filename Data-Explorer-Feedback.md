* The target, construct, and biomass pages should be sorted differently. For example, the constructs can be sorted based on the date that it was last modified. [Working on it]
* Sorting of biomass and construct title (e.g. IMPT-1000) should be based on actual ID instead of lexical ordering. Eg. IMPT-9000 should appear before IMPT-10000.   
* Container_id is vague. We should replace this with well_id. However, the experiment_accession_id and well_id unique constraint only works for a subset of experiments. [working on it] 
* The ligand list is not comprehensive. Some are missing for existing users' experiments. We need to allow users to add their own ligands and detergent. [Working on it]
* Need a personalized sample template that get filled in by default when a sample is created.
* Need the ability to export a set of tables so the data can be integrated with other domain-specific software such as KNIME.   
* BUG
  * Link from target to construct page doesn't have the filter automatically applied
  