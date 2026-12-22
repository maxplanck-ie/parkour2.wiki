# Requests

Requests no longer live on a separate tab. They are created and managed from
the `Libraries & Samples` page, which is also where you review status,
attachments, and RO-Crate metadata for everything you have submitted. The
search bar at the top of the page filters the list by name, creation date, or
description as you type.

![Libraries & Samples page.](user-manual/img/requests.png)

## Request creation

Log in to Parkour and go to `Libraries & Samples`. Click **Add Request** in
the page header to open the "New Request" dialog. Unlike the 2019 version,
everything happens in this one dialog. There is no separate "add samples"
step afterward.

The dialog has two parts. A left-hand panel holds the request-level fields:
**Cost Unit**, **Description**, **Related Project(s)**, and **Files** (use
the "Add Files" button to attach documents). A right-hand table holds the
individual libraries or samples.

![New Request dialog.](user-manual/img/new_request_window.png)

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
| Name\* | Meaningful label for your sample | String, only letters, numbers and underscores (_), up to 99 characters; no duplicate entries |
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
| Depth (M)\* | Requested sequencing depth, in millions of reads | Positive number, 1 decimal position |
| Organism\* | Origin of samples or libraries | Select from dropdown menu |
| Biosafety Level | Biosafety level of the sample (samples only) | Select from dropdown menu |
| Propagable & GMO | Whether the sample is a propagable, genetically modified organism (samples only) | Select from dropdown menu |
| Comment | Additional information on libraries or samples | String |

The table's toolbar has "Cut", "Copy", "Paste", and "Clear" buttons for
spreadsheet-style bulk editing. Select cells, then use these buttons instead
of the old copy/paste-by-hand method. An "Apply to All" button copies the
value of the selected cell to every row. To change only some rows, select
several cells in one column (drag or Shift+click), right-click one of them and
choose **Apply to Selected**. Pasting copied cells (for example a column from
Excel) works in all editable tables. If a pasted value is rejected, the error
list shows the value that was pasted into each rejected cell.

> [!NOTE]
> Invalid cells are marked in **dark red**. Hover on them to see a tooltip
> with a help message.

Most of the fields are mandatory. The dialog shows how many "valid
libraries/samples" are ready at the bottom. Fill in a description and choose
a cost unit in the left-hand panel, then click **Save Request**.

The dialog also has a **Submission forms** checklist with a **Download**
button. Tick one form to download it, or several to get them in one zip. Each
form shows its version date (also part of the file name), so outdated templates
are easy to spot, and forms added in the last 15 days are marked "New!". In
Libraries mode the dialog offers the submission guidelines.

A library or sample you created but have not put into a request yet can only
be added to a request by you (or by staff). Libraries and samples that already
belong to another request are refused.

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

Every uploaded file is recorded with its SHA-256 checksum, size, uploader and
time, so the request keeps a traceable record of its documents (for example
signed biosafety or non-GMO forms). What happens when you remove a file
depends on the request's status:

- **Before approval** (all libraries and samples still in draft): the file is
  deleted for good. The deletion is logged, with time, checksum, file name
  and user.
- **After approval**: the file is not deleted. It is kept as an earlier
  version and no longer shows in the file list. If you upload a file with the
  same name and type, it is linked as the new version of the old one.

To see earlier versions, open the request with **View / Edit Request** and
click the **File history** button (clock icon) next to **Add Files** in the
Files section. The window lists replaced and removed versions and deleted
drafts, with the checksum, who uploaded and removed them, and a download link
for each kept version. It is read-only. Files uploaded before this feature
existed have no checksum until they are replaced or removed.

![The file history of a request.](user-manual/img/request_file_history.png)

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
an email with an approval link. Opening the link approves the request (it
only works for a request that was sent to the PI for approval). Approval
emails also go to the PI's "approval delegates", if the administrators set
any for that PI; the PI always stays a recipient. The end user gets an
approval email without a copy to the Deep Sequencing Facility, and the PI's
email reads "The request NNNN was approved".

Some request types, for example GMO material, still need a signed paper form
for compliance reasons. This is separate from request approval. Download the
needed form (for example "GMO Table S1.6" or the RELACS submission form) from
the **Submission forms** checklist. Sign it, then upload it back as a request
attachment. "GMO Table S1.6" is an Excel file: fill it in and upload it as the
filled-in Excel file (editable format), not as a scan or PDF. Uploading it
does not approve the request.

![Soliciting PI approval by email.](user-manual/img/request_approval_window.png)

## Request editing

Until the libraries and samples of a request are submitted, both active and
staff users can edit them. Once submitted, only staff can change or delete the
request; owners and PIs can then only edit its Related Project(s). If your
session changed in the meantime (for example you logged in again in another
tab), saving shows a message asking you to reload the page instead of losing
your changes.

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

![Editing an existing request.](user-manual/img/request_editing_window.png)

## Request status

When a stage in Parkour finishes, libraries and samples change status. A
coloured status dot in the "status" column of the `Libraries & Samples`
list shows this. Hover over a dot for an explanation. Requests highlighted in
very light blue are still waiting for approval.

The "Date" column shows the latest available request date: submission, else
PI approval, else creation (the Request PDF follows the same order). All dates
are shown as `YYYY.MM.DD`. Other columns include Organism, Flowcell Created
(creation date of each flowcell a library/sample was sequenced on) and, in the
Excel export, "Input" split into "Input" (number) and "Input Unit". Column
filters apply 800 ms after you stop typing (2.5 s, or Enter, in this page); the
tooltip of a filter box names the column and explains the filter.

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
