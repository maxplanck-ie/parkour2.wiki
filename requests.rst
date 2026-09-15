========
Requests
========

Requests no longer live on a separate tab. They are created and managed from
the **Libraries & Samples** page, which is also where you review status,
attachments, and RO-Crate metadata for everything you have submitted. The
search bar at the top of the page filters the list by name, creation date, or
description as you type.

.. _requests:

.. figure:: img/requests.png
    :figwidth: 100 %
    :align: center

    Libraries & Samples page.

Request creation
#################

Log in to Parkour and go to **Libraries & Samples**. Click **Add Request** in
the page header to open the "New Request" dialog. Unlike the 2019 version,
everything happens in this one dialog. There is no separate "add samples"
step afterward.

The dialog has two parts. A left-hand panel holds the request-level fields:
**Cost Unit**, **Description**, **Related Project(s)**, and **Files** (use
the "Add Files" button to attach documents). A right-hand table holds the
individual libraries or samples.

.. _new-request-window:

.. figure:: img/new_request_window.png
    :figwidth: 100 %
    :align: center

    New Request dialog.

In the table's toolbar, toggle **Library** or **Sample**. A request can
contain either type, not both. Choose "Library" if the user already prepared
the sequencing libraries. Choose "Sample" if the sequencing facility will
prepare the libraries.

Enter a count and click "Add Libraries" (or "Add Samples") to add that many
empty rows. The columns shown depend on which type you picked. Use "Delete
Selected" to remove rows.

The table below lists the fields you fill in for each library or sample.

.. csv-table:: Request generation, editable parameters, marked fields are mandatory
    :header: "Parameter", "Explanation", "Field type, Restrictions"
    :delim: ;
    :quote: ~

    ~Name*~;~Meaningful label for your sample~;~String, only A-Za-z0-9 as well as _ and- are allowed; no duplicate entries~
    ~Nucleic Acid Type*~;~Type of nucleic acid submitted for library preparation i.e. total RNA, genomic DNA.~;~Select from dropdown menu~
    ~Protocol*~;~Library preparation protocol used to prepare the sequencing libraries~;~Select from dropdown menu~
    ~Library Type*~;~Type of sequencing library generated i.e. RNA-Seq, ChIP-Seq.~;~Select from dropdown menu~
    ~Concentration (ng/µl)*~;~Measured concentration ~;~Float~
    ~RNA quality (RQN)*~;~RQN or RIN (RNA Quality Number or RNA integrity number), determined by software of capillary electrophoresis device~;~Float in the range 1-10~
    ~Size (bp)*~;~Size distribution of submitted samples/libraries in bp (base pairs)~;~Integer~
    ~Index Type*~;~Predefined compilations of indices, differ per library preparation protocol~;~Select from dropdown menu~
    ~Index Reads*~;~Total number of index reads to be conducted by the sequencing instrument~;~0,1 or 2~
    ~Index I7*~;~Sequence ID and sequence of index I7 used to construct library~;~Select from dropdown menu~
    ~Index I5*~;~Sequence ID and sequence of index I5 used to construct library~;~Select from dropdown menu~
    ~Read Length*~;~Number of bases to be sequenced by the sequencing instrument~;~Select from dropdown menu~
    ~Sequencing Depth*~;~Number of reads that align to known reference bases~;~Integer~
    ~Amplification cycles~;~Number of PCR amplification cycles~;~Integer~
    ~Equal representation of nucleotides~;~Technical requirement for sequencing on Illumina sequencing instruments~;~Check = yes, no check = no~
    ~qPCR result~;~qPCR quantification result~;~Integer~
    ~Concentration determined by*~;~Specify concentration measurement concept i.e. fluorometry, spectrometry~;~Select from dropdown menu~
    ~Organism*~;~Origin of samples or libraries~;~Select from dropdown menu~
    ~Comment~;~Additional information on libraries or samples~;~String~

The table's toolbar has "Cut", "Copy", "Paste", and "Clear" buttons for
spreadsheet-style bulk editing. Select cells, then use these buttons instead
of the old copy/paste-by-hand method. An "Apply to All" button copies the
value of the selected cell to every row.

.. note::

    Invalid cells are marked in **dark red**. Hover on them to see a tooltip
    with a help message.

Most of the fields are mandatory. The dialog shows how many "valid
libraries/samples" are ready at the bottom. Fill in a description and choose
a cost unit in the left-hand panel, then click **Save Request**.

Parkour allocates a request ID and shows the request in the Libraries &
Samples list. The request ID is a running number followed by the user's last
name and the last name of the principal investigator. Each sample or library
gets a barcode: the year, the letter "S" or "L" for sample or library, and a
running 6-digit number.

.. note::

    ``img/add_library_sample_window.png`` and ``img/add_samples_window.png``
    documented separate "add library/sample" and "add samples" popups. These
    popups no longer exist: everything shown above now happens in the single
    New Request dialog (``img/new_request_window.png``, updated). Both files
    are now unused and can be deleted from ``img/``.

Attaching files to a request
#############################

You can attach files to a request at any time. In the Libraries & Samples
list, click the **Attachments** icon on the request row to open the request
files window. There you can view attached files, add new ones, download
existing ones, or remove files you no longer need. Users and laboratory
staff should both use this to store additional files, for example raw data
from sample quality assessment.

Request approval
#################

A request, including all attached samples or libraries, changes status from
"Pending submission" to "Submission completed" only once the PI in charge has
approved it. Once approved, a request moves into the "Incoming libraries and
samples" stage and further processing can start.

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

.. _request-approval-window:

.. figure:: img/request_approval_window.png
    :figwidth: 80 %
    :align: center

    Soliciting PI approval by email.

Request editing
################

Until a request is approved ("Submission completed"), both active and staff
users can edit its samples and libraries. Once approved, editing is reserved
for staff users only.

To edit a request, click the **View / Edit Request** action icon on its row in
the Libraries & Samples list. This reopens the same dialog used for request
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

Staff users can also use the **Delete Request** action icon on the Libraries
& Samples list to remove a whole request.

.. _request-editing-window:

.. figure:: img/request_editing_window.png
    :figwidth: 100 %
    :align: center

    Editing an existing request.

Request status
###############

When a stage in Parkour finishes, libraries and samples change status. A
coloured status dot in the "status" column of the Libraries & Samples list
shows this. Hover over a dot for an explanation. Requests highlighted in
very light blue are still waiting for approval.

A request can hold samples and libraries at different stages of the
workflow at the same time. For this reason, Parkour always shows status per
sample or library, never one overall status for the whole request.

.. _statuses:

.. figure:: img/statuses.png
    :figwidth: 50 %
    :align: center

    Statuses of samples/libraries (screenshot pending update).
