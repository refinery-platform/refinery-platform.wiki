**ToolDefinitons** are the refinery-platform's solution to a generic model that satisfies the overlapping requirements of the different tools that we envision being a part of our system. 

In general, refinery-based tools need to have some knowledge of their:
- Required input files and the structure of said input files
- Output files
- Configurable tool Parameters

### When annotating Tools for use with the refinery-platform, please adhere to this [schema]()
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

