=========
Invoicing
=========

An automated invoicing system is part of the Parkour LIMS. Each request that
reaches status "Sequencing" appears on the ``Invoicing`` page. Parkour
groups processed requests by month. Use the Month/Year dropdowns in the
header to pick the period, and the search and filter controls to narrow by
request, cost unit, sequencer, or protocol.

A "Costs" side panel lists Fixed, Preparation, and Sequencing cost sections.
To edit or share the data, use the Excel export button. You can export
without extra sheets, or upload a custom template to shape the exported
report.

Price calculation is based on predefined costs for service, consumables and
reagents. Princes are stored in Parkour and are freely editable.

Prices are calculated for sample preparation or performed quality control by
multiplication of the number of samples, that reach the status “quality
approved”, times costs for the respective protocol. If prepared libraries are
submitted to Parkour, preparation costs are calculated by multiplication of the
number of approved libraries times preset costs for quality control per sample.
Prices for sequencing of samples are calculated by multiplication of requested
sequencing depth times preset prices for sequencing on a certain instrument
with preset run conditions. Note that the user is billed exclusively for the
number of requested reads.

Final costs for a request are the sum of the calculated costs for sample
preparation (can be a quality control only) and the calculated costs for
sequencing. Additionally, to account for labor and instrument usage, overhead
costs can be added to the calculated costs for preparation and sequencing.
