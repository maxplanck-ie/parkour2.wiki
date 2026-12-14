# Load Flowcells

In the `Load Flowcells` page, you can see all flowcells loaded in a given
time period and load pools onto flowcells to start a sequencing run. Use the
"From"/"To" date filters in the header to narrow the list to a specific date
range (pick dates from the calendar popup or type them), and "Export to Excel"
to download the visible flowcells as a spreadsheet. An **Expand all** /
**Collapse all** button opens or closes every flowcell at once.

## Loading a flowcell

To assign pools to lanes of a flowcell, click "Load" in the top right corner of
the load flowcell window. The load flowcell dialogue appears. All Pools ready
for loading (status pooled) appear in green. Pools colored in red are not ready
for loading and can not be dragged onto a lane. A pool that holds only
QC-failed libraries/samples next to fully pooled ones can still be loaded; a
warning is shown. Pools with any other non-ready status are rejected.

![Load Flowcell window.](user-manual/img/load_flowcell_window.png)

To start choose a sequencing instrument using the dropdown menu. Note that
depending on the sequencer, you will see either one or eight lanes. Enter the
flowcell ID. Start dragging the desired pools into the displayed lanes. Note
that for loading of an 8-lane flowcell, read length and size of all pools must
be identical (parameters are shown in the pool list). Also, all lanes must be
loaded to complete the flowcell loading. Click "Save". Sample status changes to
"Sequencing".

View the newly generated flowcell in the `Load Flowcells` list. Expand the
flowcell to see all lanes loaded. Edit the loading concentration per lane as
well as the **PhiX %** in use. "Apply to All" on these two values only changes the lanes
of the flowcell it was used on. Pools can also be unloaded from a flowcell.

Each flowcell's group header has its own action buttons: "Select All" /
"Deselect All" for its lanes, "Download Sample Sheet", and (for staff) a
"Destroy Flowcell" action to remove it.

## Generating a sample sheet

To download the sample sheet in CSV format, expand the flowcell and click
"Download Sample Sheet" in its group header. The generated CSV file contains
all information needed to start the demultiplexing after a sequencing run is
completed. Note: Parkour generates sample sheets with identical formats for
all instruments and index designs, except for sequencers whose name starts
with `AVITI`: there the file is an AVITI RunManifest and the i5 index is
reverse complemented.
