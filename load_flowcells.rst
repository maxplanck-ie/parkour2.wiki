==============
Load Flowcells
==============

In the ``Load Flowcells`` page, you can see all flowcells loaded in a given
time period and load pools onto flowcells to start a sequencing run. Use the
"From"/"To" date filters in the header to narrow the list to a specific date
range, and "Export to Excel" to download the visible flowcells as a
spreadsheet.

Loading a flowcell
##################

To assign pools to lanes of a flowcell, click “Load” in the top right corner of
the load flowcell window. The load flowcell dialogue appears. All Pools ready
for loading (status pooled) appear in green. Pools colored in red are not ready
for loading and can not be dragged onto a lane.

.. _load-flowcell-window:

.. figure:: img/load_flowcell_window.png
    :figwidth: 80 %
    :align: center

    Load Flowcell window.

To start choose a sequencing instrument using the dropdown menu. Note that
depending on the sequencer, you will see either one or eight lanes. Enter the
flowcell ID. Start dragging the desired pools into the displayed lanes. Note
that for loading of an 8-lane flowcell, read length and size of all pools must
be identical (parameters are shown in the pool list). Also, all lanes must be
loaded to complete the flowcell loading. Click “Save”. Sample status changes to
“Sequencing”.

View the newly generated flowcell in the ``Load Flowcells`` list. Expand the
flowcell to see all lanes loaded. Edit the loading concentration per lane as
well as the percentage of Spike-in (i.e. PhiX) in use.

Each flowcell's group header has its own action buttons: "Select All" /
"Deselect All" for its lanes, "Download Sample Sheet", and (for staff) a
"Destroy Flowcell" action to remove it.

Generating a sample sheet
#########################

To download the sample sheet in CSV format, expand the flowcell and click
"Download Sample Sheet" in its group header. The generated CSV file contains
all information needed to start the demultiplexing after a sequencing run is
completed. Note: Parkour generates sample sheets with identical formats for
all instruments and index designs.

