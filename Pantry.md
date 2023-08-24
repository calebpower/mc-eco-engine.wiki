# Pantry

Each cookbook has its own pantry, which essentially is a list of all the
commodities that can be used as a product or ingredients in a cookbook's
recipes.

## List Pantry Contents

**Endpoint:** `GET /v1/cookbooks/:cookbook/pantry` *(application/json)*

| Parameter | Type          | Description                                        |
|-----------|---------------|----------------------------------------------------|
| :cookbook | string (UUID) | The unique identifier of the cookbook in question. |

**Response Body:** *(application/json)*

| Key             | Type          | Description                                                                |
|-----------------|---------------|----------------------------------------------------------------------------|
| .status         | string        | Always exists. Denotes the pass/fail status of the transaction.            |
| .info           | string        | Always exists. Additional human-readable information.                      |
| .cookbook       | string (UUID) | Exists if the pantry could be retrieved. The cookbook's unique identifier. |
| .pantry         | array         | An array of all commodities in the pantry.                                 |
| .pantry[]       | object        | An individual commodity in the pantry.                                     |
| .pantry[].id    | string (UUID) | The unique ID of a commodity in the pantry.                                |
| .pantry[].label | string        | The human-readable label associated with a commodity in the pantry.        |

**Status Codes:**

| Code | Status | Info                   |
|------|--------|------------------------|
| 200  | ok     | Retrieved pantry.      |
| 404  | error  | Cookbook not found.    |
| 500  | error  | Internal server error. |
| 503  | error  | Database malfunction.  |

## Add Commodity to Pantry

**Endpoint:** `PUT /v1/cookbooks/:cookbook/pantry/:commodity` *(application/json)*

| Parameter  | Type          | Description                                         |
|------------|---------------|-----------------------------------------------------|
| :cookbook  | string (UUID) | The unique identifier of the cookbook in question.  |
| :commodity | string (UUID) | The unique identifier of the commodity in question. |

**Response Body:** *(application/json)*

| Key             | Type          | Description                                                                |
|-----------------|---------------|----------------------------------------------------------------------------|
| .status         | string        | Always exists. Denotes the pass/fail status of the transaction.            |
| .info           | string        | Always exists. Additional human-readable information.                      |
| .cookbook       | string (UUID) | Exists if the pantry could be retrieved. The cookbook's unique identifier. |
| .pantry         | array         | An array of all commodities in the pantry.                                 |

**Status Codes:**

| Code | Status | Info                             |
|------|--------|----------------------------------|
| 201  | ok     | Added commodity to pantry.       |
| 202  | ok     | Commodity was already in pantry. |
| 404  | error  | Cookbook not found.              |
| 404  | error  | Commodity not found.             |
| 500  | error  | Internal server error.           |
| 503  | error  | Database malfunction.            |

## Remove Commodity from Pantry

**Endpoint:** `DELETE /v1/cookbooks/:cookbook/pantry/:commodity` *(application/json)*

| Parameter  | Type          | Description                                         |
|------------|---------------|-----------------------------------------------------|
| :cookbook  | string (UUID) | The unique identifier of the cookbook in question.  |
| :commodity | string (UUID) | The unique identifier of the commodity in question. |

**Response Body:** *(application/json)*

| Key             | Type          | Description                                                                |
|-----------------|---------------|----------------------------------------------------------------------------|
| .status         | string        | Always exists. Denotes the pass/fail status of the transaction.            |
| .info           | string        | Always exists. Additional human-readable information.                      |
| .cookbook       | string (UUID) | Exists if the pantry could be retrieved. The cookbook's unique identifier. |

**Status Codes:**

| Code | Status | Info                             |
|------|--------|----------------------------------|
| 200  | ok     | Commodity removed from pantry.   |
| 404  | error  | Cookbook not found.              |
| 404  | error  | Commodity not in pantry.         |
| 409  | error  | Commodity is in use by a recipe. |
| 500  | error  | Internal server error.           |
| 503  | error  | Database malfunction.            |
