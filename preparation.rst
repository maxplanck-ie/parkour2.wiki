===========
Preparation
===========

All samples that undergo library preparation in the core facility are listed
in the ``Preparation`` page of the Parkour LIMS. For simple overview and
grouping of samples from multiple requests into a single library preparation,
samples are grouped by protocol. Note: any submitted library skips the
preparation step and appears directly in the ``Pooling`` step. To view all
samples awaiting preparation of a selected protocol, click the plus/minus
icon to expand/collapse the list of samples.

To start sample preparation, mark all samples to be prepared: check each
individual sample, or check the box in the protocol group's header row to
select all samples under that protocol at once.

Filtering and views
####################

The page header offers a search bar to filter samples, a **Select Columns**
button to show/hide and resize table columns (with a **Reset
Visibility/Width Settings** option), and a **Toggle Views** button to switch
between the grouped-by-protocol view and a flat table of all samples.

Click **Export to Excel** to generate a spreadsheet with all the
information. This spreadsheet is the basis to start sample input
normalization by amount and volume. The spreadsheet has formulas to
calculate starting volume of sample and buffer, and it has the layout for
index assignment.

Editing preparation records
############################

To edit the records in the Parkour preparation table, click the cell and
enter or paste a value. The table also accepts pasting into multiple
selected cells at once, so you can fill a whole column in one go, for
example with concentration measurements.

.. csv-table:: Editable Preparation parameters
    :header: "Parameter", "Explanation", "Field type"
    :delim: ;
    :quote: ~

    ~Value~;~Measured amount of sample. Filled with the value from quality check. Can get overwritten if needed~;~Float~
    ~Unit~;~Measurement unit for Value, for example ng/µl~;~Select from dropdown menu~
    ~bp Sample~;~Mean size distribution of the input sample~;~Integer~
    ~Starting Amount~;~Amount of nucleic acid used for library preparation~;~Float~
    ~Cycles~;~Number of PCR cycles used to enrich the sequencing library~;~Integer~
    ~ng/µl~;~Concentration of the prepared library~;~Float~
    ~bp Library~;~Mean size distribution of the prepared library~;~Integer~
    ~% Total~;~Smear analysis result: percentage of the library within the expected size range~;~Float~
    ~Comment~;~Additional information on the library~;~String~

Quality evaluation
###################

Once all mandatory fields are filled, evaluate the library result and choose
"passed" to approve library quality or "failed" to stop further processing.
Select the individual samples (or select all samples under a protocol via
its header checkbox) and apply the status to the whole selection. Once
evaluated, libraries disappear from the ``Preparation`` page and appear in
the ``Pooling`` page. All failed libraries are rejected and marked in the
``Libraries & Samples`` page with the status "failed".

.. _preparation:

.. figure:: img/preparation.png
    :figwidth: 100 %
    :align: center

    Preparation module.
