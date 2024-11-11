The FA Checkpoint Checker helps tracking people along a sequence of checkpoints with several checkers in parallel.

## General Concept for Checkpoints:

A checkpoint is a named collection of persons. A checkpoint usually refers to a given domain of viable persons, which is fixed at creation time of a checkpoint. 

### 1. Creating a new Checkpoint:
In the most basic form, you give a _New Checkpoint_ a name -- say "Tageswanderung 2024" --  for referral to this checkpoint later on. This creates a checkpoint with the name "Tageswanderung 2024" locally on your machine from scratch and fixes its domain to all known persons without any filter.

### 2. Using the Checkpoint:
Now, you may remove/add persons to the checkpoint by 
- manually selecting +/x on a person
- simply scan their QR-code with the QR button
- mass remove/add persons from a hotel by clicking on the respective K?? name

Your changes are stored locally on your device persistently, until you decide to delete the checkpoint.

### 3. Follow-up Checkpoints:
Starting from an existing checkpoint, you may create a _Follow-up Checkpoint_ , which has a domain, that is **restricted to a subset** of all known people. The subset consists in all checked persons from the checkpoint, from which you derived your Follow-up Checkpoint.

**Example:** _You started with Checkpoint A at the bus-stop, and checked 34 people from hotel AA into checkpoint A. Now, you create Follow-Up Checkpoint B, based on Checkpoint A. Checkpoint B starts empty, but with exactly those 34 people from checkpoint A as its domain._

**Side-note:** Once, a checkpoint has been created as a Follow-Up, it fixes its domain, even if the underlying checkpoint changes its checklist.

## Sharing Checkpoints via Cloud

... is planned but not implemented yet.

- You share a checkpoint via a handle (hashtag+name), creating an empty checkpoint with the chosen handle/tag, whose domain is the currently checked subset of people.
- This can be retrieved by other contributors -> all contributors share the fixed domain for that tagged checkpoint now
- Contributors can locally modify their instance of the checkpoint
- Contributors can choose to synchronize their instance via cloud. 

**Important note:** _on synchronization, the cloud instance and the local instance will join their set of checked people. Internally in the cloud joining checkpoints is a set-union operation. Once, a person has been checked locally, and synchronized with the cloud, it will remain checked for this tagged checkpoint. People that have been locally removed after synchronization from the checklist may become re-checked again upon the next synchronization the cloud_