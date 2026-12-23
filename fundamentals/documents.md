# Supporting Documents

Supporting documents are used to verify a customer's identity and their entitlement to use a vehicle registration.

Plateit determines whether an [Order](/objects/order.md) requires supporting documentation based on the contents of its packages. Where supporting documents are required, a package cannot become ready for fulfilment until all its required documents have been supplied and approved.

The overall document state of the order is exposed through its [SystemOrderDocumentStatus](/objects/system-order-document-status.md).

> [Scoped order access](/fundamentals/scoped-order-access.md) is designed for customer-facing workflows such as public document-upload portals. It provides a safer alternative to general application authentication by granting temporary access to a single order only.

## Document Requirements

There are two types of supporting document:

* **id**: Proof of the customer's identity.
* **entitlement**: Proof that the customer is entitled to use a particular vehicle registration.

An order may require:

* one identity document.
* one entitlement document for each registration requiring supporting documentation.

Only plates configured as requiring documentation contribute to these requirements ([OrderPackagePlate](/objects/order-package-plate.md) objects where `requires_docs` is set to `true`).

## Checking What Is Required

The order's document collection can be used to determine which supporting documents have already been supplied.

**GET** `/v3/orders/{order_id}/documents`

The response body also indicates any outstanding document requirements in its collection metadata.

> The order's [SystemOrderDocumentStatus](/objects/system-order-document-status.md) provides a convenient aggregate status, but the document collection should be used when you need to know the specific outstanding requirements.

## Upload Process

!> Requires the `orders_documents_upload` permission.

Documents are uploaded directly to temporary private storage rather than being sent through the Plateit API.

The process consists of three steps:

1. Request a temporary upload URL from Plateit.
2. Upload the file directly to the returned URL.
3. Create the [OrderDocument](/objects/order-document.md) using the returned temporary path.

Supported file types are:

* JPEG (`image/jpeg`)
* PNG (`image/png`)

The maximum file size is **5 MiB (5,242,880 bytes)**.

### Step 1 - Request an Upload URL

Plateit first provides a temporary signed URL that can be used to upload the file directly to private storage.

<!-- tabs:start -->

#### **Body Parameters**

* **type** `string` The document type. Either `id` or `entitlement`.
* **subtype** `string` The specific document subtype.
* **registration** `string|null` Required for entitlement documents and prohibited for identity documents.
* **mime_type** `string` The MIME type of the file being uploaded.
* **size** `integer` The file size in bytes.

#### **Request**

* Endpoint: `https://api.plateit.co.uk/v3/orders/{order_id}/documents/upload`
* Method: `POST`

```json
{
  "type": "id",
  "subtype": "driving_licence",
  "mime_type": "image/jpeg",
  "size": 284193
}
```

#### **Response**

* Status code: `200`

```json
{
  "path": "tmp/documents/51342/01JXYZ123456789_example.jpg",
  "url": "https://...",
  "headers": {
    "Content-Type": "image/jpeg"
  },
  "expires_at": "2027-09-07T15:45:00.000000Z"
}
```

<!-- tabs:end -->

The response contains:

* **path** `string` The temporary storage path. Keep this value for step 3.
* **url** `string` The temporary signed URL used to upload the file directly to storage.
* **headers** `object` The headers that must be included with the upload request.
* **expires_at** `string` The expiry time of the upload URL in ISO 8601 format.

> Registration values are normalised before validation, so spaces do not affect matching.

For an entitlement document, the request would also include the registration:

```json
{
  "type": "entitlement",
  "subtype": "v5c",
  "registration": "AB12 CDE",
  "mime_type": "image/jpeg",
  "size": 481227
}
```

### Step 2 - Upload the File

The file must now be uploaded directly to the `url` returned in step 1.

<!-- tabs:start -->

#### **Request**

* Endpoint: `{url}`
* Method: `PUT`
* Headers:
  * Content-Type: `image/jpeg`

The request body should contain the raw file contents.

#### **Response**

A successful response confirms that the file has been uploaded to temporary storage.

<!-- tabs:end -->

!> Do not send the document file to the Plateit API. The upload URL points directly to private object storage.

The headers returned in step 1 should be treated as part of the upload contract and included with this request.

### Step 3 - Create the OrderDocument

Once the file has uploaded successfully, create the [OrderDocument](/objects/order-document.md) using the temporary `path` returned in step 1 and, optionally, the reference entered by the customer.

`document_reference` is optional. When supplied, it must be a string of **3–255 characters**. Omit the field rather than sending null or an empty value. New documents without a reference store `null`.

The requesting company decides whether its customer-submitted form requires a document reference. Staff may record it later.

<!-- tabs:start -->

#### **Body Parameters**

* **type** `string` The document type.
* **subtype** `string` The specific document subtype.
* **registration** `string|null` Required for entitlement documents and prohibited for identity documents.
* **path** `string` The temporary storage path returned in step 1.
* **document_reference** `string` Optional reference number shown on the uploaded document. It may be supplied by the customer or recorded later by staff or a company integration.

#### **Request**

* Endpoint: `https://api.plateit.co.uk/v3/orders/{order_id}/documents`
* Method: `POST`

```json
{
  "type": "id",
  "subtype": "driving_licence",
  "path": "tmp/documents/51342/01JXYZ123456789_example.jpg",
  "document_reference": "SMITH001234AB9CD"
}
```

#### **Response**

* Status code: `201`

Returns the created [OrderDocument](/objects/order-document.md).

<!-- tabs:end -->

For an entitlement document:

```json
{
  "type": "entitlement",
  "subtype": "v5c",
  "registration": "AB12 CDE",
  "path": "tmp/documents/51342/01JXYZ987654321_example.jpg",
  "document_reference": "00123456789"
}
```

When the document is created, Plateit validates the uploaded file before moving it into permanent private storage.

Validation includes checking:

* the temporary path belongs to the correct order;
* the uploaded file exists;
* the actual file size is within the permitted limit;
* the actual file type is supported.

The document is saved with a `pending` status and a document reference if one was supplied. Saving a reference does not verify it or approve the document.

## Document Review

!> Requires the `orders_documents_write` permission.

A human reviewer checks the uploaded document, including whether any supplied document reference matches the image, before updating its [OrderDocument](/objects/order-document.md) resource.

!> Plateit does not automatically match document references against files.

Staff may correct the reference of a pending or rejected document. A reference-only update preserves its status, approval timestamp and rejection reason; it does not approve or resubmit the document. Supply at least `status` or `document_reference`. Allowed statuses are `pending`, `approved` and `rejected`.

Document metadata, including `document_reference`, can be read with `orders_read`. Approval, rejection, staff reference corrections and access to the private file require `orders_documents_write`.

### Approve

<!-- tabs:start -->

#### **Request**

* Endpoint: `https://api.plateit.co.uk/v3/orders/{order_id}/documents/{document_id}`
* Method: `PATCH`

```json
{
  "status": "approved"
}
```

#### **Response**

* Status code: `200`

Returns the updated `OrderDocument`.

<!-- tabs:end -->

Approving a document records its approval time and clears any previous rejection reason. Resending `approved` for an already-approved document preserves its existing approval time.

### Correct a Reference During Review

If the image is acceptable but the reference was mistyped, staff can correct it while approving a pending or rejected document, provided its file is still available:

```json
{
  "status": "approved",
  "document_reference": "00123456789"
}
```

A supplied reference must be a non-empty string of 3–255 characters. Omit it to preserve the saved value.

The rules for changing a reference are:

| Current document state | Reference correction |
| --- | --- |
| Pending or rejected, file retained | Allowed alone or alongside a valid status update. |
| Approved, file retained | Read-only. Undo approval in a separate status update before correcting the reference. |
| File no longer available | Reference changes are prohibited, regardless of status. |
| Reference is unchanged | Resending the saved reference is allowed and does not itself reset approval. |

For example, to save only a reference correction on a pending or rejected document:

```json
{
  "document_reference": "00123456789"
}
```

To correct an already-approved reference, first undo approval with a separate request containing only `{"status": "pending"}`. The reference can then be corrected, with or without a subsequent approval decision, after checking it against the image. A prohibited reference change returns `422` with an error on `document_reference`, and no changes from that request are saved.

Status-only corrections remain permitted, including after approval or when the file is unavailable. Moving a document away from `approved` clears `approved_at`.

There is no file-only deletion endpoint.

### Reject

A rejected document must include a valid `rejection_reason`. The reason must be omitted for other statuses. Use `reference_does_not_match` when the supplied reference differs from the number on the uploaded document.

<!-- tabs:start -->

#### **Request**

* Endpoint: `https://api.plateit.co.uk/v3/orders/{order_id}/documents/{document_id}`
* Method: `PATCH`

```json
{
  "status": "rejected",
  "rejection_reason": "document_unreadable"
}
```

#### **Response**

* Status code: `200`

Returns the updated `OrderDocument`.

<!-- tabs:end -->

The available rejection reasons are:

* **id_not_permitted**
* **reg_does_not_match**
* **reference_does_not_match**
* **document_expired**
* **document_unreadable**
* **document_incomplete**
* **wrong_document_type**
* **other**

## Replacing a Rejected Document

!> Requires the `orders_documents_upload` permission.

A rejected document must be resupplied through the normal three-step upload process for the same document requirement. This also applies when rejection was caused only by a reference mismatch: the customer uploads the document again and can provide the corrected reference in step 3.

Replacement uploads save the supplied `document_reference`, or null when omitted. Previous references are not inherited. References remain optional; explicitly supplied null or empty values are invalid. Every replacement resets approval and requires fresh review.

These replacement rules apply to every rejection reason, including `reference_does_not_match`.

When the replacement is completed:

* the existing `OrderDocument` is reused;
* its status returns to `pending`;
* `rejection_reason` is cleared;
* `approved_at` is cleared;
* the previous file is replaced by the new upload;
* the supplied reference is saved, or the reference is set to null when omitted.

When a reference is present, the reviewer must check it against the replacement file.

A document that is currently pending or approved cannot be replaced.

## Accessing a Document File

!> Requires the `orders_documents_write` permission.

Supporting document files are private.

By default, requesting the file endpoint redirects to a temporary signed URL for the underlying document.

<!-- tabs:start -->

#### **Request**

* Endpoint: `https://api.plateit.co.uk/v3/orders/{order_id}/documents/{document_id}/file`
* Method: `GET`

#### **Response**

* Status code: `302`

Redirects to a temporary signed URL for the private document file.

<!-- tabs:end -->

If you do not want the API to redirect automatically, pass `redirect=false`.

<!-- tabs:start -->

#### **Request**

* Endpoint: `https://api.plateit.co.uk/v3/orders/{order_id}/documents/{document_id}/file`
* Method: `GET`
* Query:
  * redirect: `false`

#### **Response**

* Status code: `200`

```json
{
  "url": "https://...",
  "expires_at": "2027-09-07T16:30:00.000000Z"
}
```

<!-- tabs:end -->

The returned `url` provides temporary access to the private document file until the `expires_at` time.

## Deleting a Document

!> Requires the `orders_documents_write` permission.

<!-- tabs:start -->

#### **Request**

* Endpoint: `https://api.plateit.co.uk/v3/orders/{order_id}/documents/{document_id}`
* Method: `DELETE`

#### **Response**

* Status code: `204` (no response body)

<!-- tabs:end -->

Deleting an `OrderDocument` also removes its associated private file.

## Order Lifecycle

Supporting documents contribute to determining whether a paid draft order is ready for fulfilment.

An order may therefore be fully paid while still remaining in a draft state if one or more required documents are:

* awaiting upload;
* awaiting approval.

When the final required supporting document is approved, a fully paid draft order can automatically become `Open`, and its uncancelled packages are committed for fulfilment.

See [SystemOrderStatus](/objects/system-order-status.md) and [SystemOrderDocumentStatus](/objects/system-order-document-status.md) for the corresponding order-level statuses.
