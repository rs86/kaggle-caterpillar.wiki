# Key Findings

Tube assemblies from the test set are different from those from the train set.

This can be tested by running:

    select tube_assembly_id from train_set intersect select tube_assembly_id from test_set;

All tube assemblies from test_set are available in tube.csv.