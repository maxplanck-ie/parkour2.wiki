# Incoming Libraries and Samples

Once a request is approved by the respective PI, status of all samples or
libraries changes to "submission completed" and samples/libraries appear
in the `Incoming Libraries and Samples` page. At this stage only users with
permission set to "staff" will see the requests and can start conducting
incoming sample/library quality control.

During "incoming quality control" each request is evaluated by users with
"staff" permission, typically staff from the sample processing laboratory. Each
request must pass predefined quality criteria. Even though a user has specified
all parameters (for example the measured value and the mean fragment size),
samples will
be requalified by members of the core facility. Any further steps in the
workflow are based on quality parameters entered by the core facility. In case
of quality issues, an email notification can be sent to the user.

## Editing Incoming Libraries and Samples

Any user with staff permission can see and edit requests awaiting incoming
quality control and quality approval. To start quality control, choose the
`Incoming Libraries and Samples` page. All requests containing
samples/libraries with status "submission completed" are displayed and can
be assessed. Click the plus/minus icon to expand/collapse the requests and
list all samples or libraries belonging to a request.

In the `Incoming Libraries and Samples` page, the table has two column
groups. "From Users" (left) shows the values the request holder entered and
is not editable here. "From Facility" (right) is where staff enter the
facility's own measurements.

![Incoming Quality Control module.](user-manual/img/incoming_libraries_samples.png)

"From Users" columns (read-only):

| Parameter | Explanation | Field type |
| --- | --- | --- |
| Input Type | Type of material the user submitted, for example total RNA or genomic DNA | String |
| Protocol | Library preparation protocol the user chose | String |
| Comment Library/Input | Comment entered by the user | String |
| Input | Amount of material the user reported | String |
| µl | Volume of the submitted sample or library, as reported by the user | Float |
| bp | Mean fragment size, as reported by the user | Integer |

"From Facility" columns (editable):

| Parameter | Explanation | Field type |
| --- | --- | --- |
| Value | Measured amount, in the chosen Unit | Float |
| Unit | Measurement unit, for example ng/µl for concentration or a cell-count unit | Select from dropdown menu |
| µl | Measured volume of the sample or library | Float |
| bp | Measured mean fragment size | Integer |
| % Total | Smear analysis result: percentage of the library within the expected size range (libraries only) | Float |
| RQN | RQN or RIN (RNA Quality Number or RNA integrity number), determined by software of capillary electrophoresis device (samples only) | Float in the range 0-11 |
| Propagable & GMO | Confirms risk assessment for a propagable, genetically modified sample (samples only, and only when the request already marked the sample as GMO) | Select from dropdown menu |
| Comment | Additional information from the facility | String |

The group header above each request also shows its total requested depth,
its read lengths, and its biosafety level.

To enter facility measurements, choose a request and select a cell in the
"From Facility" group. Paste or type individual values into cells and press
enter or save to fix values into the database. To paste a series of values into
multiple cells, mark a cell, press Esc, start pasting data (ctrl + v). To copy
one value into several cells only, select them in one column, right-click and
choose **Apply to Selected**; unlike "Apply to All" it leaves rows hidden by a
filter untouched. An **Expand all** / **Collapse all** button in the page
header opens or closes every request at once.

To attach measurement reports to a request, go to `Libraries & Samples`,
click the **Attachments** action icon on your request, and upload files
from there.

## Quality Evaluation

Once all measurements are conducted and documented in Parkour, staff of the
sample processing laboratory can start quality evaluation. To do this, mark
individual samples or libraries using the checkbox attached to each sample or
library, or use the request header's **Select All**/**Deselect All** action
icons to mark the whole request at once. Then click the header's **Mark
selected as Quality Checked: Passed**, **Failed**, or **Compromised** action
icon to apply that result to the selection.

![Sample/library quality evaluation.](user-manual/img/incoming_libraries_samples_qc.png)

Once evaluated, all samples or libraries that passed quality control change
status to "quality check approved", clear from the `Incoming Libraries and
Samples` page, and appear in the `Index Generator` page. All samples
evaluated as failed are rejected and do not appear in any of the subsequent
steps. Such samples are flagged as failed and can be viewed in the
`Libraries & Samples` page. Samples or libraries evaluated as compromised
move on with the approved samples.
