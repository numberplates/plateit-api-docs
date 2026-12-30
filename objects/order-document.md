# OrderDocument

`https://api.plateit.co.uk/v3/orders/{order_id}/documents`

An `OrderDocument` represents a supporting document supplied for an [Order](/objects/order.md), such as proof of identity or entitlement to use a vehicle registration.

Orders containing plates that require supporting documentation cannot become ready for fulfilment until all required documents have been supplied and approved.

> Note: *all* OrderDocuments (not just the ones pertaining to a single order) can be retrieved at `https://api.plateit.co.uk/v3/documents`.

> The overall document state of an order is reflected by its [SystemOrderDocumentStatus](/objects/system-order-document-status.md).

## Data References

### Attributes

* **id** `integer` The unique ID of the document.
* **order_id** `integer` The ID of the [Order](/objects/order.md) the document belongs to.
* **type** `string` The document type.
* **subtype** `string` The document subtype.
* **document_reference** `string|null` Optional reference recorded by the customer, staff or a company integration, 3–255 characters. It is null until recorded. References are strings to preserve leading zeros.
* **registration** `string|null` The vehicle registration the document relates to, where applicable.
* **mime_type** `string` The detected MIME type of the uploaded file.
* **size** `integer` The file size in bytes.
* **status** `string` The current approval status of the document.
* **rejection_reason** `string|null` The reason the document was rejected, where applicable.
* **file** `string` The API path providing access to the private document file; access requires `orders_documents_write`.
* **approved_at** `string|null` The timestamp at which the document was approved, in ISO 8601 format.
* **file_purged_at** `string|null` The timestamp at which the document was automatically purged from storage, in ISO 8601 format. *
* **created_at** `string` The creation timestamp in ISO 8601 format.
* **updated_at** `string` The last-updated timestamp in ISO 8601 format.
* **href** `string` The path to the resource.

!> Approved document image files will be purged 30 days after approval if they have a corresponding `document_reference`. These stored files are copies of sensitive documents that are no longer needed to meet legal record-keeping obligations once the corresponding document numbers have been saved. Once deleted, the Document object will contain a `file_purged_at` value and the object will become read only.

## Document Types

The following document types are supported:

* **id** - Proof of identity.
* **entitlement** - Proof of entitlement to use a vehicle registration.

An entitlement document is associated with the relevant vehicle `registration`.

## Document Statuses

An `OrderDocument` can have one of the following statuses:

* **pending** - The document has been uploaded and is awaiting review.
* **approved** - The document has been reviewed and approved.
* **rejected** - The document has been reviewed and rejected.

> These individual document statuses are separate from the aggregate [SystemOrderDocumentStatus](/objects/system-order-document-status.md) applied to the parent order.

## Relationships

The following relationships may be included:

* [order](/objects/order.md)

See [Including Relationships](/fundamentals/conventions.md#including-relationships) for usage.

## Query Capabilities

All currently supported query fields, including filters and ordering, can be retrieved from:

**GET** `/v3/orders/{order_id}/documents/capabilities`

See the [conventions guide](/fundamentals/conventions.md) for syntax and behaviour.

## List

!> Requires the `orders_read` permission.

**GET** `/v3/orders/{order_id}/documents`

Returns a collection of `OrderDocument` resources associated with the order.

## Retrieve

!> Requires the `orders_read` permission.

**GET** `/v3/orders/{order_id}/documents/{document_id}`

Returns the requested `OrderDocument`.

## Create

!> Requires the `orders_documents_upload` permission.

**POST** `/v3/orders/{order_id}/documents`

Creates an `OrderDocument` from a previously uploaded temporary JPEG or PNG image and returns it with status `201`. Other document file formats are not supported.

Supply `type`, `subtype` and `path`. Optionally include `document_reference` as a string (omit it rather than sending null or an empty value). Entitlement documents also require `registration` ( to be omitted for identity documents). New uploads start a `pending` human review of the document and its reference.

Replacement uploads save the supplied `document_reference`, or null when omitted. Previous references are not inherited. References remain optional; explicitly supplied null or empty values are invalid. **Every replacement resets approval and requires fresh review.**

See the [supporting documents guide](/fundamentals/documents.md) for the complete upload and replacement workflow.

## Request Upload URL

!> Requires the `orders_documents_upload` permission.

**POST** `/v3/orders/{order_id}/documents/upload`

Returns a temporary URL that can be used to upload a supporting document directly to private storage.

See the [supporting documents guide](/fundamentals/documents.md) for usage.

## Update

!> Requires the `orders_documents_write` permission.

**PATCH** `/v3/orders/{order_id}/documents/{document_id}`

Updates the approval status and optionally corrects the document reference. Returns the updated resource with status `200`.

### Body Parameters

* **status** `string` Optional when supplying `document_reference` or `subtype`; otherwise required. Either `pending`, `approved` or `rejected`.
* **subtype** `string` Optional correction while "pending", limited to the existing document type.
* **document_reference** `string` Optional correction. It cannot be null or empty. Omit it to preserve the saved value. Documents that are "pending" allow a reference-only correction without changing their review decision.
* **rejection_reason** `string` Required when `status` is `rejected`, and prohibited otherwise.

> All updates require the existing `file_purged_at` to be null. In other words, Document objects that no longer have corresponding files in storage cannot be updated because the supporting evidence no longer exists.

> To edit approved or rejected documents (for example, to correct a `document_reference` typo), first they must be reverted to "pending" using a separate `{"status": "pending"}` request.

The supported rejection reasons are:

* `id_not_permitted`
* `reg_does_not_match`
* `reference_does_not_match`
* `document_expired`
* `document_unreadable`
* `document_incomplete`
* `wrong_document_type`
* `other`.

See the [supporting documents guide](/fundamentals/documents.md#document-review) for review and correction examples.

## File

!> Requires the `orders_documents_write` permission.

**GET** `/v3/orders/{order_id}/documents/{document_id}/file`

Provides temporary access to the document's private file.

## Delete

!> Requires the `orders_documents_write` permission.

**DELETE** `/v3/orders/{order_id}/documents/{document_id}`

Deletes the specified `OrderDocument` and its associated file. Returns `204` with no response body. There is currently no file-only deletion endpoint.
