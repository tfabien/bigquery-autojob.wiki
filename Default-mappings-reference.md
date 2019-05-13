The `mapping/000_default_mappings.json` file defines the default configuration for the BigQuery `load` job
You can edit this file prior to deployment to modify or add default behaviour.

The following sections describe the default configuration shipped with this CLoud Function

#### "_global_config"
```json
{
   "id": "_global_config",
   "match": ".*",
   "configuration.load.destinationTable.projectId":"{{{env.PROJECT_ID}}}",
   "configuration.load.destinationTable.datasetId":"{{{env.DATASET_ID}}}{{^env.DATASET_ID}}Staging{{/env.DATASET_ID}}",
   "configuration.load.createDisposition":"{{{env.CREATE_DISPOSITION}}}{{^env.CREATE_DISPOSITION}}CREATE_IF_NEEDED{{/env.CREATE_DISPOSITION}}",
   "configuration.load.writeDisposition":"{{{env.WRITE_DISPOSITION}}}{{^env.WRITE_DISPOSITION}}WRITE_APPEND{{/env.WRITE_DISPOSITION}}",
   "configuration.load.encoding":"{{{env.ENCODING}}}{{^env.ENCODING}}UTF-8{{/env.ENCODING}}",
   "configuration.load.schemaUpdateOptions[0]": "ALLOW_FIELD_ADDITION",
	 "configuration.load.schemaUpdateOptions[1]": "ALLOW_FIELD_RELAXATION"
}
```
This configuration always applies and defines the global configuration options such as project id, dataset id, and write disposition

#### "_source_uri"
```json
{
  "id": "_source_uri",
  "match": "(?<FILE_URI>.*)",
  "configuration.load.sourceUris[0]":"{{{groups.FILE_URI}}}"
}
```
This configuration always applies and defines the source uri for the load job.

#### "_table_naming"
```json
{
   "id":"_table_naming",
   "match":"^gs\\:\\/\\/(?<FILE_BUCKET>[^\\/]+)(?:\\/(?<FILE_SUBDIR>.*))?\\/(?<FILE_NAME>.*?)(?:_(?<FILE_DATE>[\\d\\-\\_]+)*)?(?:\\.(?<FILE_EXTENSION>.*))?$",
   "configuration.load.destinationTable.tableId":"{{{groups.FILE_NAME}}}"
}
```
This configuration applies to all files and defines the table naming pattern for this file.

The table name is derived from the file name minus it's extension and optionnal `yyyyMMdd-HHmmSS` timestamp suffix, using named cature groups inside the regular expression.

> **Example:**
> All the following files will be loaded inside the same **`cities`** table:
> - `gs://bq-autoload/cities.csv`
> - `gs://bq-autoload/cities.json`
> - `gs://bq-autoload/cities_20190506.csv`
> - `gs://bq-autoload/cities_20190506-063000.csv`

You can change the `configuration.load.destinationTable.tableId`property to alter this naming convention if the provided default does not suite your needs.
Depending on the variables you want to use, you may also need to alter the `match` property to add new capturing groups.

### `_format_{csv|json|avro|...}`
Load options for the CSV file format:
```json
{
   "id":"_format_csv",
   "match":".+\\.csv$",
   "configuration.load.sourceFormat":"CSV",
   "configuration.load.autodetect":"True"
}
``` 

Load options for the JSON file format:
```json
{
    "id":"_format_json",
    "match":".+\\.js(?:on)?$",
    "configuration.load.sourceFormat":"NEWLINE_DELIMITED_JSON",
    "configuration.load.autodetect":"True"
}
```

Load options for the AVRO file format:
```json
{
   "id":"_format_avro",
   "match":".+\\.avro$",
   "configuration.load.sourceFormat":"AVRO",
   "configuration.load.useAvroLogicalTypes":"True"
}
```
