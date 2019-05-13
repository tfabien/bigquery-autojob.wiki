## How it works

When fired, the Cloud Function creates a BigQuery load job for the triggering file.

This job will be auto-configured with sensible default options, but you can alter these options using:
* Environment variables
* Custom metadata on the file
* Mapping files

The complete list of available configuration options is available at [https://cloud.google.com/bigquery/docs/reference/rest/v2/JobConfiguration#JobConfigurationLoad](https://cloud.google.com/bigquery/docs/reference/rest/v2/JobConfiguration#JobConfigurationLoad)

## Environment variables
These **environment variables** can be set during the deployment to override the default bahaviour without editing mappings:
* **`PROJECT_ID`**: GCP Project ID _(any `String`, **mandatory**, no default value)_
* **`DATASET_ID`**: Default dataset for the destination table _(any `String`, defaults to `"Staging"`)_
* **`CREATE_DISPOSITION`**: Should new tables be automatically created _(`CREATE_IF_NEEDED|CREATE_NEVER`, defaults to `CREATE_IF_NEEDED`)_
* **`WRITE_DISPOSITION`**: How new data for an existing table should be processed _(`WRITE_TRUNCATE|WRITE_APPEND|WRITE_EMPTY`, defaults to `WRITE_APPEND`)_
* **`ENCODING`**: Encoding of the file _(`UTF-8|ISO-8859-1`, defaults to `UTF-8`)_

## Custom metadata
Any custom metadata prefixed with `bigquery.` will be added to the `load` job configuration
Any option specified in custom metadata will take precedence and override existing configuration options if present

>**Example:**
> Changing the table name and dataset by setting custom metadata at upload time
> *Note: Custom metadata keys must be prefixed with `x-goog-meta-` when using gsutil to upload the file*
>```bash
>  gsutil -h "x-goog-meta-bigquery.configuration.load.destinationTable.datasetId: Test" \
>         -h "x-goog-meta-bigquery.configuration.load.destinationTable.tableId: City" \
>         cp "samples/cities_20190506.csv" "gs://bq-autoload/"
>```

## Mapping files

### Mapping file structure
A mapping file is a list of mapping configurations.

A mapping configuration is defined as follows:
```js
{
  /**
   *A unique id identifying the mapping configuration
  **/
  "id": "_unique_id_",
  
  /**
   * A Regex pattern.
   * If this expression matches the filepath, this mapping configuration will be active.
   * Multiple mapping configuration can match a single file, all active maping configuration will be merged to determine the resulting effective configuration.
   * If (named) capturing groups are defined in the expression, they will be available for usage in configuration value templating
  **/
  "match": "gs:\/\/.+\/MyFile\.csv" //,
  
  /**
   * Any number of configuration options for the load job
   * This are the options that will be merged into the effective job configuration if this mapping is active
   * @see https://cloud.google.com/bigquery/docs/reference/rest/v2/JobConfiguration#JobConfigurationLoad for the list of available options
  **/
  "configuration.load.destinationTable.tableId": "MyTable",
  "configuration.load.writeDisposition":"WRITE_TRUNCATE"
}
```
### Adding a new mapping file
All files of the autoload bucket matching the _(glob)_ pattern **`/mappings/**/*.json`** will be aggregated to obtain the full mapping configuration

Therefore, you can add any number of arbitrary JSON files to the `/mappings/` directory, defining the mappings you want to use.
These mappings can be specific to a single file, or a file pattern matching multiple similar files you want to process the same way.

[Mustache](https://mustache.github.io/) templating engine is used for the `String` values of the configuration.
Named capturing groups are available as variables for replacement inside the values of the configuration options under the `groups` prefix.
Environment variables are available under the `env`prefix.

>**Example:**
> The following file will instruct biquery-autoloader to load data from `export_{table}_{yyyyMMdd}.csv` into the `{table}` table, and use truncate data dwrite disposition at load rather than append. 
> 
> _eg: `/export_cities_20190506.csv` will be loaded into the `cities` table_
>```bash
>$> cat /mappings/export_TABLE_yyyyMMdd.json
>```
>```json
>[
>   {
>      "id": "export_{table}_{yyyyMMdd}.csv",
>      "match": "\\/export_(?<TABLE>.*)_\\d{8}\\.csv$",
>      "configuration.load.destinationTable.tableId": "{{{groups.TABLE}}}",
>      "configuration.load.writeDisposition":"WRITE_TRUNCATE"
>   }
>]
>```
  
> **Example:**
> Use the first subdirectory as `datasetId`, and the second one as `tableId`, ignoring the file name
> The `gs://bq-autoload/Public/Cities/export_cities_2019-05-06.csv` will be loaded into the `Public.Cities` table
> ```json
> {
>   "id": "_table_naming",
>   "match": "^gs\\:\\/\\/[^\\/]+\\/(?<DATASET_ID>\\/[^\\/]+)\\/(?<TABLE_ID>[^\\/]+)\\/.*$",
>   "configuration.load.destinationTable.datasetId": "{{{groups.DATASET_ID}}}",
>   "configuration.load.destinationTable.tableId": "{{{groups.TABLE_ID}}}"
>}
>```