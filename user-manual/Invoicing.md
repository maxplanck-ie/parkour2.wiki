# Invoicing

An automated invoicing system is part of the Parkour LIMS. Each request that
reaches status "Sequencing" appears on the `Invoicing` page. Parkour
groups processed requests by month. Use the Month/Year dropdowns in the
header to pick the period, and the search and filter controls to narrow by
request, cost unit, sequencer, or protocol.

A "Costs" side panel lists Fixed, Preparation, and Sequencing cost sections.
To edit or share the data, use the Excel export button. You can export
without extra sheets, or upload a custom template to shape the exported
report. The export also has a "Prices" sheet that lists the Fixed, Sequencing
and Preparation prices in force in the selected month, one row per price
period with Valid From / Valid To. With a macro-enabled (.xlsm) template, the
prices go into an empty "Prices" sheet already present in the template; if
there is none, the export still works and shows a warning.

Price calculation is based on predefined costs for service, consumables and
reagents. Prices are stored in Parkour and are freely editable.
A price change applies to the whole month in which it is made: a month is
invoiced with the last price set in that month, so changing a price on the 15th
also changes the invoices of the 1st to the 14th. Earlier months keep their
price, and the Costs panel and the "Prices" sheet of the Excel export show the
price in force in the selected month, including prices archived afterwards.
Each flowcell is invoiced with the price in force on its date. An archived
price counts as 0 only for flowcells dated after it was archived.

Prices are calculated for sample preparation or performed quality control by
multiplication of the number of samples, that reach the status "quality
approved", times costs for the respective protocol. If prepared libraries are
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
