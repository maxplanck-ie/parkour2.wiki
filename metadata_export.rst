===============
Metadata Export
===============

.. note::

    This page previously described a dedicated ENA Export tool (TSV files
    uploaded through Galaxy). That workflow has been replaced by RO-Crate
    export, described below. The old ``ena_exporter_1.png`` /
    ``ena_exporter_2.png`` screenshots no longer apply and should be removed
    once replacement screenshots are taken.

Parkour LIMS exports request metadata as an `RO-Crate
<https://www.researchobject.org/ro-crate/>`_ package: a structured,
ISA-aligned format for sharing linked metadata with other systems, rather
than a repository-specific template (for example, an ENA-only one).

To export metadata, go to ``Libraries & Samples``, open the request you want
to export, select the libraries or samples to include (or use "Select
All"/"Deselect All"), and click the **Export RO-Crate** action. This
downloads a ``.zip`` package containing:

* ``ro-crate-metadata.json``: the linked metadata that describes the
  selected samples/libraries and their provenance.
* ``ro-crate-preview.pdf``: a human-readable preview of the same metadata.
* Any request files you chose to include, if attachments are part of the
  export.

Because the package is a standard RO-Crate, it can be handed to downstream
tools or archives (including ENA submission pipelines) that consume this
format, without Parkour needing to know about each archive's specific upload
API.
