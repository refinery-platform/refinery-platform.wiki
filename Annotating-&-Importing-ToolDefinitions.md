**ToolDefinitons** are the refinery-platform's solution to a generic model that satisfies the overlapping requirements of the different tools that we envision being a part of our system. 

In general, refinery-based tools need to have some knowledge of their:
- Required input files and the structure of said input files
- Output files
- Configurable tool Parameters

### Structuring of Input Files:
   One of the main focuses while designing the Generic ToolDefinition model was being able to support more complex Galaxy-based workflows. Galaxy itself already has this functionality, and it is able to model complex workflows through the use of Galaxy Dataset Collections. In short, DatasetCollections can encapsulate a `LIST` of files, a `PAIR` of files, or any nested combination of these two types. We now expose this functionality through the refinery-platform `tools` api, specifically with the `file_relationship` field of a ToolDefinition.

### When annotating Tools for use with the refinery-platform, please adhere to this [schema](https://github.com/refinery-platform/refinery-platform/wiki/Annotating-&-Importing-ToolDefinitions#schema)

---

# Schema:
## `ToolDefinition`
* ### `name` (string, required)
* ### `description` (string, required)
* ### `tool_type` (string, enum, required)
    This element must be one of the following enum values:
    * `"WORKFLOW"`
    * `"VISUALIZATION"`
* ### `file_relationship` (object, required)
    * The object is self-referential in nature with each level of nesting satisfiying the subschema: `file_relationship`.
* ### `output_files` (array)
    The object is an array with all elements satisfiying the subschema: `output_file`.
* ### `parameters` (array)
    The elements of the array must match *exactly one* of the following `subschemas`:
    * `parameter`
    * `galaxy_parameter`

---

# Sub-Schemas:
### `filetype` (object)
* `name` (string, required)

### `file_relationship` (object)
* `name` (string, required)
* `value_type` (string, enum, required)
    This element must be one of the following enum values:
    * `"PAIR"`
    * `"LIST"`
* `input_files` (array)
    The object is an array with all elements of the type `input_file`.
    Additional restrictions:
    * Minimum items: `1`
* `file_relationship` (object, required)
    The object must be one of the following types:
    * `file_relationship`
    * `{}`
### `parameter` (object)
This subschema must satisfy *exactly one* of the following subschemas:
* `number_parameter`
* `boolean_parameter`
* `string_parameter`
* `other_parameter`

### `number_parameter` (object)
* `name` (string, required)
* `description` (string, required)
* `value_type` (string, enum, required)
This element must be one of the following enum values:
    * `"INTEGER"`
    * `"FLOAT"`
* `default_value` (number, required)

### `boolean_parameter` (object)
* `name` (string, required)
* `description` (string, required)
* `value_type` (string, enum, required)
This element must be one of the following enum values:
    * `"BOOLEAN"`
* `default_value` (boolean, required)

### `string_parameter` (object)
* `name` (string, required)
* `description` (string, required)
* `value_type` (string, enum, required)
This element must be one of the following enum values:
    * `"STRING"`
* `default_value` (string, required)

### `other_parameter` (object)
* `name` (string, required)
* `description` (string, required)
* `value_type` (string, enum, required)
This element must be one of the following enum values:
    * `"GENOME_BUILD"`
    * `"ATTRIBUTE"`
    * `"FILE"`
* `default_value` (string, required)

### `galaxy_parameter` (`parameter`)
galaxy_parameter is an extension of the `parameter` subschema adding additional fields relevant to Galaxy-based Workflows.
* `galaxy_workflow_step` (number, required)

### `input_file` (object)
* `name` (string, required)
* `description` (string, required)
* `allowed_filetypes` (array, required)
The object is an array with all elements satisfying the subschema: `filetype`.

### `output_file` (object)
* `name` (string, required)
* `description` (string, required)
* `filetype` (object, required)

---

## Examples of valid Tool annotations:

#### Tool Annotation: Flat list of files
```json
{
  "description": "This workflow does really cool things",
  "parameters": [
    {
      "name": "String Param",
      "description": "String Param description",
      "value_type": "STRING",
      "default_value": "Coffee is great",
      "galaxy_workflow_step": 1
    },
    {
      "name": "Boolean Param",
      "description": "Boolean Param description",
      "value_type": "BOOLEAN",
      "default_value": true,
      "galaxy_workflow_step": 2
    }
  ],
  "output_files": [
    {
      "filetype": {"name": "FASTQ"},
      "name": "Output File",
      "description": "Output File Description"
    }
  ],
  "file_relationship": {
    "file_relationship": {},
    "value_type": "LIST",
    "name": "Flat list of N Samples",
    "input_files": [
      {
        "allowed_filetypes": [{"name": "FASTQ"}],
        "name": "Input File",
        "description": "Input File Description"
      }
    ]
  }
}
```

#### Tool Annotation: LIST:LIST:PAIR

```json
{
    "description": "This is a more complex annotation",
    "parameters": [
       {
        "name": "Integer Param",
        "description": "Integer Param description",
        "value_type": "INTEGER",
        "default_value": 10,
        "galaxy_workflow_step": 1
      },
      {
        "name": "Attribute Param",
        "description": "Attribute Param description",
        "value_type": "ATTRIBUTE",
        "default_value": "Species",
        "galaxy_workflow_step": 4
      },
      {
        "name": "File Param",
        "description": "File Param description",
        "value_type": "FILE",
        "default_value": "/media/file_store/file.cool",
        "galaxy_workflow_step": 5
      }
    ],
    "output_files": [
      {
        "filetype": {"name": "FASTQ"},
        "name": "Output File",
        "description": "Output File Description"
      }
    ],
    "file_relationship": {
      "value_type": "LIST",
      "name": "List of Lists",
      "file_relationship": {
        "value_type": "LIST",
        "name": "List of Pairs",
        "file_relationship": {
          "file_relationship": {},
          "value_type": "PAIR",
          "name": "Pairs",
          "input_files": [
            {
              "allowed_filetypes": [
                {"name": "FASTQ"},
                {"name": "BAM"}
              ],
              "name": "Input File A",
              "description": "Input File A Description"
            },
            {
              "allowed_filetypes": [
                {"name": "FASTQ"},
                {"name": "BAM"}
              ],
              "name": "Input File B",
              "description": "Input File B Description"
            }
          ]
        }
      }
    }
  }
```