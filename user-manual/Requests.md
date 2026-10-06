# Requests

Requests no longer live on a separate tab. They are created and managed from
the `Libraries & Samples` page, which is also where you review status,
attachments, and RO-Crate metadata for everything you have submitted. The
search bar at the top of the page filters the list by name, creation date, or
description as you type.

![Libraries & Samples page.](img/requests.png)

## Request creation

Log in to Parkour and go to `Libraries & Samples`. Click **Add Request** in
the page header to open the "New Request" dialog. Unlike the 2019 version,
everything happens in this one dialog. There is no separate "add samples"
step afterward.

The dialog has two parts. A left-hand panel holds the request-level fields:
**Cost Unit**, **Description**, **Related Project(s)**, and **Files** (use
the "Add Files" button to attach documents). A right-hand table holds the
individual libraries or samples.

![New Request dialog.](img/new_request_window.png)

In the table's toolbar, toggle **Library** or **Sample**. A request can
contain either type, not both. Choose "Library" if the user already prepared
the sequencing libraries. Choose "Sample" if the sequencing facility will
prepare the libraries.

Enter a count and click "Add Libraries" (or "Add Samples") to add that many
empty rows. The columns shown depend on which type you picked. Use "Delete
Selected" to remove rows.

The table below lists the fields you fill in for each library or sample.

Request generation, editable parameters, marked fields are mandatory:

| Parameter | Explanation | Field type, Restrictions |
| --- | --- | --- |
| Name\* | Meaningful label for your sample | String, only A-Za-z0-9 as well as _ and- are allowed; no duplicate entries |
| Nucleic/Input Type\* | Type of material submitted for library preparation, for example total RNA, genomic DNA, or cells | Select from dropdown menu |
| Protocol\* | Library preparation protocol used to prepare the sequencing libraries | Select from dropdown menu |
| Analysis Type\* | Type of sequencing analysis to run, for example RNA-Seq, ChIP-Seq | Select from dropdown menu |
| Unit\* | Measurement unit for Value, for example ng/µl for concentration or a cell-count unit | Select from dropdown menu |
| Value\* | Measured amount in the chosen Unit | Float |
| Size (bp)\* | Size distribution of submitted samples/libraries in bp (base pairs) | Integer |
| Volume (µl)\* | Volume of the submitted sample or library | Float |
| Index Type\* | Predefined compilations of indices, differ per library preparation protocol | Select from dropdown menu |
| Index I7\* | Sequence ID and sequence of index I7 used to construct library | Select from dropdown menu |
| Index I5\* | Sequence ID and sequence of index I5 used to construct library | Select from dropdown menu |
| Minimum Read Length\* | Number of bases to be sequenced by the sequencing instrument | Select from dropdown menu |
| Depth (M)\* | Requested sequencing depth, in millions of reads | Integer |
| Organism\* | Origin of samples or libraries | Select from dropdown menu |
| Biosafety Level | Biosafety level of the sample (samples only) | Select from dropdown menu |
| Propagable & GMO | Whether the sample is a propagable, genetically modified organism (samples only) | Select from dropdown menu |
| Comment | Additional information on libraries or samples | String |

The table's toolbar has "Cut", "Copy", "Paste", and "Clear" buttons for
spreadsheet-style bulk editing. Select cells, then use these buttons instead
of the old copy/paste-by-hand method. An "Apply to All" button copies the
value of the selected cell to every row.

> [!NOTE]
> Invalid cells are marked in **dark red**. Hover on them to see a tooltip
> with a help message.

Most of the fields are mandatory. The dialog shows how many "valid
libraries/samples" are ready at the bottom. Fill in a description and choose
a cost unit in the left-hand panel, then click **Save Request**.

Parkour allocates a request ID and shows the request in the `Libraries &
Samples` list. The request ID is a running number followed by the user's last
name and the last name of the principal investigator. Each sample or library
gets a barcode: the year, the letter "S" or "L" for sample or library, and a
running 6-digit number.

## Attaching files to a request

You can attach files to a request at any time. In the `Libraries & Samples`
list, click the **Attachments** icon on the request row to open the request
files window. There you can view attached files, add new ones, download
existing ones, or remove files you no longer need. Users and laboratory
staff should both use this to store additional files, for example raw data
from sample quality assessment.

## Request approval

A request, including all attached samples or libraries, changes status from
"Pending submission" to "Submission completed" only once the PI in charge has
approved it. Once approved, a request moves into the `Incoming Libraries and
Samples` stage and further processing can start.

Paperless (email) approval is now the only approval method. The old
print-sign-scan-upload cycle for general request approval is gone. Click the
row's **Approval Required: Solicit Approval via Email** action icon to open
the "New Email for Approval Solicitation" dialog. There you can edit the
email subject and add a message. Check "Include the list of all libraries
and samples" to attach that list, then click **Send**. The PI then receives
an email with an approval link.

Some request types, for example GMO material, still need a signed paper form
for compliance reasons. This is separate from request approval. Use the
request editor's "Download Formblatt S1 (GMO)" or "Download the RELACS
submission form" links to generate the PDF. Sign it, then upload it back as
a request attachment.

![Soliciting PI approval by email.](img/request_approval_window.png)

## Request editing

Until a request is approved ("Submission completed"), both active and staff
users can edit its samples and libraries. Once approved, editing is reserved
for staff users only.

To edit a request, click the **View / Edit Request** action icon on its row in
the `Libraries & Samples` list. This reopens the same dialog used for request
creation, pre-filled with the request's Cost Unit, Request Owner, Description,
Related Project(s), Files, and its libraries or samples.

Unlike at creation time, the Library/Sample toggle is locked to the
request's existing type. If you try to change it, Parkour shows "Switching
library/sample mode is not available in edit mode." Edit the fields you
need, then click **Update Request** to save, or **Cancel** to discard your
changes.

In edit mode, staff users can also change ownership of a request. The
**Request Owner** field becomes a search box: type to search, then pick a
different user from the suggestions. This does not affect the request's
Cost Unit.

Staff users can also use the **Delete Request** action icon on the
`Libraries & Samples` list to remove a whole request.

![Editing an existing request.](img/request_editing_window.png)

## Request status

When a stage in Parkour finishes, libraries and samples change status. A
coloured status dot in the "status" column of the `Libraries & Samples`
list shows this. Hover over a dot for an explanation. Requests highlighted in
very light blue are still waiting for approval.

A request can hold samples and libraries at different stages of the
workflow at the same time. For this reason, Parkour always shows status per
sample or library, never one overall status for the whole request.

| Code | Status | Dot colour | Meaning |
|---|---|---|---|
| 0 | Pending Submission | Gray (`#9e9e9e`) | Request created by user, not yet approved. |
| 1 | Submission Completed | Brown (`#8d6e63`) | Request approved by the principal investigator. Appears in `Incoming Libraries and Samples`. |
| 2 | Quality Check Approved | Green (`#66bb6a`) | Incoming quality control passed, ready for preparation. |
| 3 | Library Prepared | Blue (`#3f51b5`) | Library quality check passed. |
| 4 | Library Pooled | Pink (`#f48fb1`) | Pooling completed, ready for sequencing. |
| 5 | Sequencing | Purple (`#ba68c8`) | Sequencing ongoing. |
| 6 | Delivered | Teal (`#009688`) | Data released to the user. Set automatically when the request's file paths are stored (`put_filepaths`). |
| -1 | Quality Check Failed | Red (`#ef5350`) | Sample failed the initial quality check or preparation. Does not appear in any later step. |
| -2 | Quality Check Compromised | Yellow (`#ffc107`) | Quality compromised, but the sample still moves to the next stage. |
