===========
Preparation
===========

All samples that undergo library preparation in the core facility will be
listed in the preparation window of the Parkour LIMS. For simple overview and
grouping of samples from multiple requests into a single library preparation,
samples are grouped by protocol.  Note: Any submitted library will skip the
prepartion step and directly appear in the pooling step. To view all samples
awaiting preparation of a selected protocol, click on the plus/minus icon to
expand/collapse the list of samples.

To start sample preparation, mark all samples to be prepared: check each
individual sample, or check the box in the protocol group's header row to
select all samples under that protocol at once.

The page header also offers a search bar to filter samples, a "Select
Columns" button to show/hide and resize table columns (with a "Reset
Visibility/Width Settings" option), and a "Toggle Views" button to switch
between the grouped-by-protocol view and a flat table of all samples.

Click "Export to Excel" to generate a spreadsheet with all the information.
This spreadsheet will be the basis to start sample input normalization by
amount and volume. The spreadsheet is appointed with formulas needed to
calculate starting volume of sample and buffer and contains the layout for
index assignment.

To edit the records in the Parkour preparation table, click the cell and
enter or paste a value. The table also accepts pasting into multiple
selected cells at once, so you can fill a whole column in one go, for
example with concentration measurements.

Once all mandatory fields are filled, evaluate the library result and choose
“passed” to approve library quality or “failed” to stop further processing.
Select the individual samples (or select all samples under a protocol via
its header checkbox) and apply the status to the whole selection. Once
evaluated, libraries will disappear from the Preparation page and appear in
the Pooling page. All failed libraries will be rejected and are marked in
the Libraries & Samples page with the status “failed”.

.. csv-table:: Editable Preparation parameters
    :header: "Parameter", "Explanation", "Field type"
    :delim: ;
    :quote: ~

    ~ng/µl samples~;~Concentration of sample. Filled with value from quality check. Can get overwritten if needed~;~Float~
    ~Starting amount (ng)~;~Amount of nucleic acid used for library preparation~;~Float~
    ~Spike-in~;~Description of Spike-In ~;~Float~
    ~Spike-in µl~;~Volume of Spike-In (DF * ng/µl * µl)~;~Float~
    ~Cycles~;~Number of PCR cycles used to enrich sequencing library~;~Integer~
    ~ng/µl library~;~Concentration library~;~Float~
    ~bp (mean fragment size)~;~Mean size distribution of library~;~Integer~
    ~nM~;~Calculation of library yield. Conversion of ng/µl into nM~;~Automatically calculated field~
    ~Comment~;~Additional information on library~;~String~

.. _preparation:

.. figure:: img/preparation.png
    :figwidth: 100 %
    :align: center

    Preparation module.
