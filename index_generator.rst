===============
Index Generator
===============

Sample Selection
################

``Index Generator`` is one of the central components in Parkour LIMS. The tool
groups samples by compatible index types and run conditions and assigns
generated indices to them. The ``Index Generator`` chooses indices from predefined
lists to ensure proper image registration on sequencing devices.

All samples or libraries with status quality approved will appear in the Index
Generator for either index assignment or index validations. On the left side of
the window, grouped by request, you can select libraries and samples for
grouping and index validation or assignment.

Before starting to work with the samples, specify a pool size using the
**Multiplier** and **Size** dropdowns in the header. Together, these two
values define how many samples a pool should hold. You should not exceed
the chosen pool size, but you can still save the samples as a pool if you
do.

The available pool sizes come from a shared table. A staff user or higher
can add, edit, or archive them under ``/admin`` > ``Shared Tables`` > Pool
Sizes (see :doc:`getting_started`). Archiving a pool size removes it from
this dropdown without affecting pools that already use it.

A pool is the set of samples/libraries physically loaded together onto one
lane or flow cell and sequenced together to a target depth. Pool Sizes
express this as **Multiplier x Size**, for example ``1x400`` (one full
400 M-read lane) or ``2x400`` (a two-lane 400 M-read flow cell used as a
single unit). Pool Sizes are derived from the lane capacities defined in
the Sequencers shared table (see :doc:`getting_started`) — set up the
sequencer's lanes and per-lane capacity first, then add the matching Pool
Size entries. You do not need to fill a pool exactly to its stated size
(e.g. three 120 M-read requests can share a 1x400 pool), but using the
full lane capacity is most economical.

Once ``Save Pool`` (see below) creates a pool, it also appears in
``/admin`` > ``Shared Tables`` > Pools, where a staff user or higher can
change its pool size or update its loaded status if needed.

If you are generating indices from a 96-well (or similar) plate layout, the
header also has **Start Coordinate** and **Direction** controls (see
"Subsequent Indices" below) that must be set before clicking "Generate
Indices".

You can group only those libraries and samples if they have:

* the same read length

* compatible index type

  - The same index length (6 or 8 nucleotides)

  - Either Index I7 (single index ) or Index I7 + Index I5 (dual index)

Index Type is required to be set for all samples to proceed.

The ``Index Generator`` can handle different index types and formats such as
single- and dual-indexing in individual tubes or standard 96-well plates.

Index Generation
################

After you selected libraries and samples, you should see them on the right side
of the window.

.. _index-generator:

.. figure:: img/index_generator.png
    :figwidth: 100 %
    :align: center

    ``Index Generator``.

Now you can click the "Generate Indices" button. If all the requirements to
the pool size and index types are met, you should be able to see the newly
generated indices. Otherwise, a corresponding message(s) will appear.

``Index Generator`` shows the colour diversity of the generated indices as
"Color Balance (I7, R/G)" and, for dual-indexed pools, "Color Balance (I5,
R/G)". Each is a red/green percentage pair per sequencing cycle, for
example "C1: 55% / 45%", rather than a single overall ratio. Balanced
signal in both channels (red and green) at every cycle is a requirement for
proper image registration and base calling on Illumina sequencing
instruments.

When indices have been generated, click "Save Pool" to save the selected
libraries and samples as a pool. For best organization and simple tracking a
running number is assigned to each pool. The generated pool number is
completely independent of the pooled/grouped requests. After index
generation and pool saving, samples will disappear from the right side of the
index generator window and appear in the next stage of the workflow.

To add libraries/samples to the pool selection without regenerating indices
for everything already selected, use "Apply to Selected Records" together
with the "Read Length" and "Index Type" dropdowns and the "Add Selected to
Pool" button.

To maximize sample throughput, facilitate shallow sequencing and sequencing of
small sample batches (do not fill complete lanes) the index generator provides
the following grouping options.

A pool can consist of libraries only. To this the index generator displays
index diversity of the already assigned indices and allows index saving only if
none of the indices is duplicated. For dual indexed libraries the index
generator allows duplicates in i5 or i7 index sequence, but rejects duplicated
i5 or i7 index pairs.

A pool can consist of samples only. To this the index generator generates and
assigns indices as described above.

A pool can contain samples and libraries. To do this, the index generator
displays index sequence of libraries and assigns on top of those libraries
indices to samples from predefined lists.

There are two principal approaches to the index generation.

Randomized
~~~~~~~~~~

If the number of selected samples is less than a certain threshold, Index
Generator will randomly pick an index for the first sample and then generate
indices for the remaining samples, maximizing the color diversity score by
reaching to the 50%/50% ratio as close as possible. Indices will be assigned to
samples in an ascending order, based on the numbering of each index. This
ensures simple and immaculate handling of index tubes during sample preparation
in a laboratory.

Subsequent Indices
~~~~~~~~~~~~~~~~~~

If the samples are set to have a 96-well plate index type, ``Index Generator`` will
take subsequent index pairs (predefined Index I7 + Index I5 pairs), starting
from a certain position and direction. By default the start position is A1 and
the direction is right.

Assume we have a 9-well plate:

.. _nine-well-plate:

.. table:: 9-well plate.
    :widths: auto

    +---+-------------+-------------+-------------+
    |   |      1      |      2      |      3      |
    +===+=============+=============+=============+
    | A | I7_1 - I5_1 | I7_2 - I5_1 | I7_3 - I5_1 |
    +---+-------------+-------------+-------------+
    | B | I7_1 - I5_2 | I7_2 - I5_2 | I7_3 - I5_2 |
    +---+-------------+-------------+-------------+
    | C | I7_1 - I5_3 | I7_2 - I5_3 | I7_3 - I5_3 |
    +---+-------------+-------------+-------------+

Depending on the selected direction, ``Index Generator`` will consider index pairs
in the following order:

* **Right**: A1, A2, A3, B1, … , C3
* **Down**: A1, B1, C1, A2, … , C3
* **Diagonal**: A1, B2, C3, A2, … , C2

The start position controls the first position to be considered. For example,
given the start position B3 and the direction down, the index pairs will be
taken in the following order: B3, C3, A1, B1, … , A3.

