## Subrun Definition
Mu2e will use "subruns" to break long runs into manageable chunks, mostly based on the amount of time necessary to create a (possibly compressed) ROOT file larger than 1 GB but not larger than 5 GB. These values are used as they are the optimal sizes for file storage on tape, and are also a good size for a single grid analysis job to digest.

## File Handling
To achieve this goal, `art` processes in the DataLogger stage of the DAQ will be configured with fileProperties such that a single subrun is written per file, and the CFO will periodically issue subrun transitions based on the number of Event Windows since the previous transition. Due to limitations in both the DAQ and the art framework, there will occasionally be events arriving for a subrun after the subrun's file has already been closed. This will cause the two subruns each to have two files:
* Subrun N is ended. DL1 does not receive all expected EndOfSubrun Fragments within its timeout and ends the subrun
* Subrun N+1 is started, closing the Subrun N file
* The `art` filter process which was stuck processing passes an event for Subrun N
* Subrun N+1's file is closed so that a new Subrun N file can be opened
* Subrun N's second file is closed, Subrun N+1's second file is opened

In these cases, the DAQ must run a concatenation process to combine the files and maintain the one-file-per-subrun expectations of the Offline. This concatenation process may involve re-writing subrun-level luminosity products to have consistent results.