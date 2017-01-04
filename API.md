[REST API coding style guidelines](https://github.com/parklab/refinery-platform/wiki/coding-style-guide#rest-api)

We are in transition from v1 (implemented using Tastypie) to v2 (implemented using Django REST Framework):
* old API URL namespace: `/api/v1/*`
* new API URL namespace: `/api/v2/*`

Proposed API architectures for serving faceted contents of Dataset, Study and Assay objects:
* URL namespace: `/api/v2/{datasets,studies,assays}/<uuid>/files/`
 * `GET` to retrieve faceted contents using the existing attribute order
 * `POST` to retrieve update attribute order and retrieve faceted contents with the new attribute order
* URL namespace: `/api/v2/files/<uuid>/`, `/api/v2/attributeorder/`
 * `GET /api/v2/attributeorder/<id>` to retrieve attribute order
 * `POST /api/v2/attributeorder/<id>` to update attribute order
 * `GET /api/v2/files/<uuid>/` to retrieve faceted contents

---
## Django Rest Swagger
For the new API which uses the django-rest framework: http://192.168.50.50:8000/docs/

The swagger interface can be customized. On the views, add/edit #yaml for each request type.
Example:
```
"""
    Return assay object

    ---
    #YAML

    GET:
        serializer: AssaySerializer
        omit_serializer: false

        parameters:
            - name: uuid
              description: Assay uuid
              type: string
              paramType: path
              required: true

    ...
    """
```
Please review the [documentation](http://django-rest-swagger.readthedocs.org/) for additional information.
* [Swagger Editor](http://editor.swagger.io/)
* [Booknds](http://www.booknds.com/) is a graphical Swagger 2.0 / OpenAPI editor to simplify your API documentation and design process

---

## Django REST Framework Examples:

- [mozilla/idea-town](https://github.com/mozilla/idea-town)
    * `urls.py` - [Example With Explicitly Defined Api Endpoints](https://github.com/mozilla/idea-town/blob/0342234b7a732ceec0398ba55fb0beda4dc4d45e/idea_town/experiments/urls.py)
    * `views.py` - [Example using `ApiView` and Explicitly Defining HTTP Methods](https://github.com/mozilla/idea-town/blob/b5ebd03f1da4d667be80691195ff147b0c124772/idea_town/metrics/views.py#L15)
    * `serializers.py` - [Example With `HyperlinkedModelSerializer`](https://github.com/mozilla/idea-town/blob/ed265be5a5b7c6c3c9d0e60157b339e5ffb19cfa/idea_town/experiments/serializers.py)
- [mozilla/zamboni](https://github.com/mozilla/zamboni)
    * `urls.py` - [Example with `<Viewset>.as_view()` & `include(router.urls)`](https://github.com/mozilla/zamboni/blob/302d024317120ff1dac96b5019100ea78e7573fb/mkt/api/v2/urls.py)
    * `views.py` - [Example with Viewsets Specifying Allowed HTTP Methods](https://github.com/mozilla/zamboni/blob/eba1c06f0e965b50adc402e09f5ef6cda3000a3a/mkt/account/views.py#L81)
    * `serializers.py` - [Example With `ModelSerializer`](https://github.com/mozilla/zamboni/blob/c21f611eb90f795eefee4c3e76e2c2c9bd8889e6/mkt/reviewers/serializers.py#L9)

## Analysis API

Endpoint: `/analysis_manager/<analysis_uuid>/`

Returns a JSON object:
```json
{
  "overall": "<string>",
  "refineryImport": [],
  "galaxyImport": [],
  "galaxyAnalysis": [],
  "galaxyExport": []
}
```
where:
* `"overall"` is either `"SUCCESS"`, `"FAILURE"`, `"RUNNING"`, `"INITIALIZED"` or `"UNKNOWN"`
* `"refineryImport"`, `"galaxyImport"`, `"galaxyAnalysis"`, `"galaxyExport"` are either `[]` or contain one or more objects:
```json
{"state": "<string>", "percent_done": 0}
```
where:
 * `"state"` is `"SUCCESS", "FAILURE", "PROGRESS" or "PENDING"`
 * `"percent_done"` is an integer with values 0 - 100

## Assays API V2
Endpoint: `/api/v2/assays/`
```
GET
parameters: 

  name: uuid
  description: assay uuid
  type: string

  name: study
  description: study uuid
  type: string
```

**Returns** a JSON object:
```json
{
  "uuid": "<string>",
  "study": "<integer>",
  "measurement": "<string>",
  "measurement_accession": "<string>",
  "measurement_source": "<string>",
  "technology": "<string>",
  "technology_accession": "<string>",
  "technology_source": "<string>",
  "platform": "<string>",
  "file_name": "<string>"
}
```

Endpoint: `/api/v2/assays/:uuid/files/`
```
GET
parameters: 

  name: uuid
  description: assay uuid
  type: string

  name: is_annotation
  description: Metadata
  type: boolean
         
  name: filter_attribute
  description: Filters for attributes fields
  type: string
         
  name: include_facet_count
  description: Enables facet counts in query response
  type: boolean
        
  name: offset
  description: Paginate offset response
  type: integer
              
  name: limit
  description: Maximum number of documents returned
  type: integer
            
  name: attributes
  description: Set of attributes to return separated by a comma
  type: string
            
  name: facets
  description: Specify facet fields separated by a comma
  type: string
        
  name: pivots
  description: List of fields to pivot separated by a comma
  type: string
            
  name: sort
  description: Order node response with field name asc/desc
  type: string
```

**Returns** a JSON object: 
   - facet_field_count: obj of attributes containing an array of fields and field counts
   - node_count: total nodes
   - attributes: array of attributes with interal_name, display_name, file_ext, and attribute type
   - nodes: Array of all node objects
```json
{
  "facet_field_counts": {
    "Month_Characteristics_10_5_s": [
      {
        "count": "<integer>",
        "name": "<string>"
      },
    ]
  },
  "nodes_count": "<integer>",
  "attributes": [
    {
      "display_name": "uuid",
      "internal_name": "uuid"
    },
    {
      "attribute_type": "Characteristics",
      "file_ext": "s",
      "display_name": "Month",
      "internal_name": "Month_Characteristics_10_5_s"
    }
  ],
  "nodes": [
    {
      "uuid": "<string>",
      "Month_Characteristics_10_5_s": "<string>"
    },
  ]
}
```

## Assays API V2
Endpoint: `/api/v2/assays/:uuid/attributes/`
```
GET
parameters: 
  name: uuid
  description: assay uuid
  type: string
```

**Returns** an array: 

```
[
  {
    "assay": "<integer>",
    "study": "<integer>",
    "solr_field": "Month_Characteristics_10_5_s",
    "rank": "<integer>",
    "is_exposed": "<boolean>",
    "is_facet": "<boolean>",
    "is_active": "<boolean>",
    "is_internal": "<boolean>",
    "id": "<integer>",
    "display_name": "Month"
  }
]
```
```
PUT
parameters: 

    name: uuid
    description: Assay uuid used as an identifier
    type: string
             
    name: solr_field
    description: Title of solr field used as an identifier
    type: string
            
    name: rank
    description: Position of the attribute in facet list and table
    type: integer
             
    name: is_exposed
    description: Show to non-owner users
    type: boolean
              
    name: is_facet
    description: Attribute used as facet
    type: boolean
              
    name: is_active
    description: Shown in table by default
    type: boolean
              
    name: id
    description: Attribute ID used as an identifier
    type: integer
             
```

**Returns** a JSON object: 

```
{
  "assay": "<integer>",
  "study": "<integer>",
  "solr_field": "Month_Characteristics_10_5_s",
  "rank": "<integer>",
  "is_exposed": "<boolean>",
  "is_facet": "<boolean>",
  "is_active": "<boolean>",
  "is_internal": "<boolean>",
  "id": "<integer>",
  "display_name": "Month"
}
```

## Node Group API V2
Endpoint: `/api/v2/node_groups/`
```
GET
parameters: 

  name: uuid
  description: node group uuid
  type: string

  name: assay
  description: assay uuid
  type: string
```

**Returns** a JSON object if Node Group Uuid is passed:
```json
{
  "uuid": "<string>",
  "node_count": "<integer>",
  "is_implicit": "<boolean>",
  "study": "<string>",
  "assay": "<string>",
  "is_current": "<boolean>",
  "nodes": ["<string>","<string>"],
  "name": "<string>"
}
```

**Returns** an Array if Assay Uuid is passed:
```json
[
 {
   "uuid": "<string>",
   "node_count": "<integer>",
   "is_implicit": "<boolean>",
   "study": "<string>",
   "assay": "<string>",
   "is_current": "<boolean>",
   "nodes": ["<string>","<string>"],
   "name": "<string>"
 }
]
```

```
POST
parameters: 

  parameters:
    
    name: name
    description: Name of node group
    type: string

    name: study
    description: Study uuid or ids
    type: string

    name: assay
    description: Assay uuid or ids
    type: string

    name: is_current
    description: The "current selection" node set for the study/assay
    type: boolean

    name: nodes
    description: uuids of nodes in group expect format uuid,uuid,uuid
    type: array

   name: use_complement_nodes
   description: True will subtract nodes from all assay file nodes
   type: boolean
```

**Returns** a JSON object:
```json
{
  "uuid": "<string>",
  "node_count": "<integer>",
  "is_implicit": "<boolean>",
  "study": "<string>",
  "assay": "<string>",
  "is_current": "<boolean>",
  "nodes": ["<string>","<string>"],
  "name": "<string>"
}
```
```
PUT
parameters: 

  parameters:
    
    name: name
    description: Name of node group
    type: string

    name: is_current
    description: The "current selection" node set for the study/assay
    type: boolean

    name: nodes
    description: uuids of nodes in group expect format uuid,uuid,uuid
    type: array

   name: use_complement_nodes
   description: True will subtract nodes from all assay file nodes
   type: boolean
```
**Returns** a JSON object:
```json
{
  "uuid": "<string>",
  "node_count": "<integer>",
  "is_implicit": "<boolean>",
  "study": "<string>",
  "assay": "<string>",
  "is_current": "<boolean>",
  "nodes": ["<string>","<string>"],
  "name": "<string>"
}
```