Using 'Site Admin' panel for adding data in bulk is not comfortable. Thankfully, we have other means to populate the database with, for example, Indexes.

## Fixtures

We have a custom command: `load_initial_data` that wraps Django's `loaddata` administrative command (for further details, see [official docs on this topic](https://docs.djangoproject.com/en/latest/howto/initial-data/#initial-data-via-fixtures).) This command loads the fixtures (JSON files), it's all wrapped in `make load-fixtures`.

## Spreadsheet Import

Instead of editing JSON files manually, the best approach is to <!-- load the fixtures, and use the 'Export' button in each model's site admin (for example, http://localhost:9980/admin/library_sample_shared/indexpair/export/). Adjust the table, and then use the 'Import' button.

The functionality behind such buttons is provided by the `django-import-export` extension. --> Use the custom functionality, check for example: http://localhost:9980/admin/library_sample_shared/indexpair/import_index_pairs/