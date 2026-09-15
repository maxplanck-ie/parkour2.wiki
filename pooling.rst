=======
Pooling
=======

In the ``Pooling`` page, you can see all samples that reach the status library
quality check passed. This can either be libraries generated in the core
laboratory (submitted as sample) or libraries submitted to Parkour LIMS.
Libraries are grouped by pool number. All pools ready for processing (all
libraries in the pool reached the status "libraries prepared") are coloured
green. Pools containing non-finished libraries are coloured red.

To start pooling, select a Pool and expand the list of associated libraries by
clicking on the plus/minus icon on the left.

The page header offers the same tools as ``Preparation``: a search bar, a
**Select Columns** button for showing/hiding and resizing columns, and a
**Toggle Views** button to switch between the grouped-by-pool view and a
flat table.

To choose all libraries of a pool, check the box in the pool's header row to
select all, then click "Export to Excel". All pooling-relevant information
will be printed into a spreadsheet that can be used for further editing and
serves as a template to start library pooling.

Once pooling is completed, select all libraries in a pool and choose
"passed". Status changes to "Pooling completed, ready for sequencing" and the
pool is cleared from the ``Pooling`` page.

.. _pooling:

.. figure:: img/pooling.png
    :figwidth: 100 %
    :align: center

    Pooling module.
