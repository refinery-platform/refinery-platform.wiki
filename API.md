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
