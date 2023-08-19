# Cookbooks

Cookbooks are temporal references to the state that your economy is in. When
you decide that you want to modify your economy, you can clone a cookbook as
sort of a scratch area, make changes, and then make comparisons with your
current economy. In this way, you'll be able to make well-informed decisions
about how to administrate your environment.

Cookbooks have pantries, which is essentially a running list of all the valid
commodities for your environment. As new game versions get released, you might
decide to add or remove commodities from your pantry to keep your work area
relatively clean.

## Create a Cookbook

**Endpoint:** `POST /v1/cookbooks` *(application/json)*

**Request Body:**

| Parameter    | Type          | Description                                                                                                                                                                           |
|--------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| .parent      | string (UUID) | Optional (but required if `.description` is not specified). Denotes the cookbook you're cloning, if you're not making one from scratch.                                               |
| .description | string        | Optional (but required if `.parent` is not specified). Can be used in conjunction with `.parent` to override its description. Denotes the human-readable description of the cookbook. |

**Response Body:** *(application/json)*

| Key                   | Type          | Description                                                                            |
|-----------------------|---------------|----------------------------------------------------------------------------------------|
| .status               | string        | Always exists. Denotes the pass/fail status of the transaction.                        |
| .info                 | string        | Always exists. Additional human-readable information.                                  |
| .cookbook             | object        | Exists if the cookbook was successfully created.                                       |
| .cookbook.id          | string (UUID) | The unique identifier of the cookbook.                                                 |
| .cookbook.description | string        | The description of the cookbook, trimmed if necessary.                                 |
| .cookbook.parent      | string        | Denotes the unique ID of the cookbook's parent, or `null` if the cookbook is orphaned. |

**Status Codes:**

| Code | Status | Info                   |
|------|--------|------------------------|
| 201  | ok     | Created cookbook.      |
| 400  | error  | Syntax error.          |
| 404  | error  | Parent not found.      |
| 500  | error  | Internal server error. |
| 503  | error  | Database malfunction.  |

## List Cookbooks

**Endpoint:** `GET /v1/cookbooks` *(application/json)*

**Response Body:** *(application/json)*

| Key                     | Type          | Description                                                                            |
|-------------------------|---------------|----------------------------------------------------------------------------------------|
| .status                 | string        | Always exists. Denotes the pass/fail status of the transaction.                        |
| .info                   | string        | Always exists. Additional human-readable information.                                  |
| .cookbooks              | array         | Exists as long as there wasn't some malfunction, even if there are no cookbooks.       |
| .cookbooks[]            | object        | An individual cookbook.                                                                |
| .cookbook[].id          | string (UUID) | The unique identifier of the cookbook.                                                 |
| .cookbook[].description | string        | The description of the cookbook, trimmed if necessary.                                 |
| .cookbook[].parent      | string        | Denotes the unique ID of the cookbook's parent, or `null` if the cookbook is orphaned. |

**Status Codes:**

| Code | Status | Info                   |
|------|--------|------------------------|
| 200  | ok     | Retrieved cookbooks.   |
| 400  | error  | Syntax error.          |
| 404  | error  | Parent not found.      |
| 500  | error  | Internal server error. |
| 503  | error  | Database malfunction.  |

## Retrieve a Cookbook

**Endpoint:** `GET /v1/cookbooks/:cookbook` *(application/json)*

| Parameter | Type          | Description                                        |
|-----------|---------------|----------------------------------------------------|
| :cookbook | string (UUID) | The unique identifier of the cookbook in question. |

**Response Body:** *(application/json)*

| Key                     | Type               | Description                                                                            |
|-------------------------|--------------------|----------------------------------------------------------------------------------------|
| .status                 | string             | Always exists. Denotes the pass/fail status of the transaction.                        |
| .info                   | string             | Always exists. Additional human-readable information.                                  |
| .cookbook               | object             | Exists if the cookbook was successfully retrieved.                                     |
| .cookbook.id            | string (UUID)      | The unique identifier of the cookbook.                                                 |
| .cookbook.description   | string             | The description of the cookbook.                                                       |
| .cookbook.parent        | string             | Denotes the unique ID of the cookbook's parent, or `null` if the cookbook is orphaned. |
| .cookbook.children      | array              | Exists even if the cookbook doesn't have any children.                                 |
| .cookbook.children[]    | string (UUID)      | Denotes the unique ID of a child of this cookbook.                                     |
| .cookbook.commodities   | array              | Exists even if the cookbook has an empty pantry.                                       |
| .cookbook.commodities[] | string (UUID)      | Denotes the unique ID of a commodity in the pantry.                                    |
| .cookbook.timeCreated   | string (timestamp) | The date and time at which the cookbook was first created.                             |
| .cookbook.timeModified  | string (timestamp) | The date and time at which the cookbook was last modified.                             |

**Status Codes:**

| Code | Status | Info                   |
|------|--------|------------------------|
| 200  | ok     | Retrieved cookbook.    |
| 400  | error  | Syntax error.          |
| 404  | error  | Cookbook not found.    |
| 500  | error  | Internal server error. |
| 503  | error  | Database malfunction.  |

## Modify a Cookbook

**Endpoint:** `PATCH /v1/cookbooks/:cookbook` *(application/json)*

| Parameter | Type          | Description                                        |
|-----------|---------------|----------------------------------------------------|
| :cookbook | string (UUID) | The unique identifier of the cookbook in question. |

**Request Body:**

| Parameter    | Type          | Description                                                       |
|--------------|---------------|-------------------------------------------------------------------|
| .description | string        | Optional. Denotes the human-readable description of the cookbook. |

**Response Body:** *(application/json)*

| Key                     | Type               | Description                                                                            |
|-------------------------|--------------------|----------------------------------------------------------------------------------------|
| .status                 | string             | Always exists. Denotes the pass/fail status of the transaction.                        |
| .info                   | string             | Always exists. Additional human-readable information.                                  |
| .cookbook               | object             | Exists if the cookbook was successfully modified.                                      |
| .cookbook.id            | string (UUID)      | The unique identifier of the cookbook.                                                 |
| .cookbook.description   | string             | The description of the cookbook.                                                       |
| .cookbook.parent        | string             | Denotes the unique ID of the cookbook's parent, or `null` if the cookbook is orphaned. |
| .cookbook.timeCreated   | string (timestamp) | The date and time at which the cookbook was first created.                             |
| .cookbook.timeModified  | string (timestamp) | The date and time at which the cookbook was last modified.                             |

**Status Codes:**

| Code | Status | Info                   |
|------|--------|------------------------|
| 200  | ok     | Retrieved cookbook.    |
| 400  | error  | Syntax error.          |
| 404  | error  | Cookbook not found.    |
| 500  | error  | Internal server error. |
| 503  | error  | Database malfunction.  |

## Delete a Cookbook

**Endpoint:** `DELETE /v1/cookbooks/:cookbook` *(application/json)*

| Parameter | Type          | Description                                        |
|-----------|---------------|----------------------------------------------------|
| :cookbook | string (UUID) | The unique identifier of the cookbook in question. |

**Response Body:** *(application/json)*

| Key                     | Type               | Description                                                     |
|-------------------------|--------------------|-----------------------------------------------------------------|
| .status                 | string             | Always exists. Denotes the pass/fail status of the transaction. |
| .info                   | string             | Always exists. Additional human-readable information.           |

**Status Codes:**

| Code | Status | Info                   |
|------|--------|------------------------|
| 200  | ok     | Deleted cookbook.      |
| 404  | error  | Cookbook not found.    |
| 500  | error  | Internal server error. |
| 503  | error  | Database malfunction.  |
