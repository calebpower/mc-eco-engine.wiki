# Recipes

Recipes are the indidivual workflows that a player might use to convert one
group of commodities to another through some form of work.

```
ingredient x quantity + ingredient x quantity + ... --[ work x cost ]-> product x yield
```

Ultimately, the chain of recipes used to generate a commodity is used to
determine the relative value of that commodity during analysis.

## Create a Recipe

**Endpoint:** `POST /v1/cookbooks/:cookbook/recipes` *(application/json)*

| Parameter | Type          | Description                                        |
|-----------|---------------|----------------------------------------------------|
| :cookbook | string (UUID) | The unique identifier of the cookbook in question. |

**Request Body:**

| Parameter               | Type          | Description                                                                                              |
|-------------------------|---------------|----------------------------------------------------------------------------------------------------------|
| .product                | string (UUID) | Required. The unique identifier of the commodity that is being produced.                                 |
| .yield                  | integer       | Required. The amount of product that is produced.                                                        |
| .work                   | string        | Required. The type of work being performed. Valid values: `PURCHASE`, `OBTAIN`, `CRAFT`, `SMELT`, `WAIT` |
| .cost                   | float         | Required. The amount of work being performed. Must be positive.                                          |
| .ingredients            | array         | Required. The set of ingredients required to perform the transmutation.                                  |
| .ingredients[]          | object        | A specific ingredient.                                                                                   |
| .ingredients[].id       | string (UUID) | The unique identifier of the commodity that is to be used as an ingredient.                              |
| .ingredients[].quantity | integer       | The amount of the ingredient required for the transmutation. Must be positive.                           |

**Response Body:** *(application/json)*

| Key                            | Type          | Description                                                                              |
|--------------------------------|---------------|------------------------------------------------------------------------------------------|
| .status                        | string        | Always exists. Denotes the pass/fail status of the transaction.                          |
| .info                          | string        | Always exists. Additional human-readable information.                                    |
| .recipe                        | object        | Exists if recipe creation was successful.                                                |
| .recipe.id                     | string (UUID) | Denotes the unique identifier of the recipe.                                             |
| .recipe.cookbook               | string (UUID) | The unique identifier of the cookbook associated with the recipe.                        |
| .recipe.product                | string (UUID) | The unique identifier of the commodity that is being produced.                           |
| .recipe.yield                  | integer       | The amount of product that is produced.                                                  |
| .recipe.work                   | string        | The type of work being performed. One of: `PURCHASE`, `OBTAIN`, `CRAFT`, `SMELT`, `WAIT` |
| .recipe.cost                   | float         | The amount of work being performed.                                                      |
| .recipe.ingredients            | array         | The set of ingredients required to perform the transmutation.                            |
| .recipe.ingredients[]          | object        | A specific ingredient.                                                                   |
| .recipe.ingredients[].id       | string (UUID) | The unique identifier of the commodify that is used as an ingredient.                    |
| .recipe.ingredients[].quantity | integer       | The amount of the ingredient required for the transmutation.                             |

**Status Codes:**

| Code | Status | Info                         |
|------|--------|------------------------------|
| 201  | ok     | Created recipe.              |
| 400  | error  | Yield out of bounds.         |
| 400  | error  | Invalid work method.         |
| 400  | error  | Cost out of bounds.          |
| 400  | error  | Invalid ingredient quantity. |
| 400  | error  | Syntax error.                |
| 404  | error  | Cookbook not found.          |
| 404  | error  | Unsupported product.         |
| 404  | error  | Unsupported ingredient.      |
| 500  | error  | Internal server error.       |
| 503  | error  | Database malfunction.        |

## List Recipes

**Endpoint:** `GET /v1/cookbooks/:cookbook/recipes` *(application/json)*

| Parameter | Type          | Description                                        |
|-----------|---------------|----------------------------------------------------|
| :cookbook | string (UUID) | The unique identifier of the cookbook in question. |

**Response Body:** *(application/json)*

| Key                            | Type          | Description                                                                              |
|--------------------------------|---------------|------------------------------------------------------------------------------------------|
| .status                        | string        | Always exists. Denotes the pass/fail status of the transaction.                          |
| .info                          | string        | Always exists. Additional human-readable information.                                    |
| .cookbook                      | string (UUID) | Exists if the cookbook exists and its recipes were retrieved.                            |
| .recipes                       | array         | Exists if the cookbook exists, even if it has no recipes.                                |
| .recpies[]                     | string (UUID) | The unique identifier of an individual recipe utilized by this cookbook.                 |

**Status Codes:**

| Code | Status | Info                         |
|------|--------|------------------------------|
| 200  | ok     | Retrieved recipes.           |
| 404  | error  | Cookbook not found.          |
| 500  | error  | Internal server error.       |
| 503  | error  | Database malfunction.        |

## Retrieve a Recipe

**Endpoint:** `GET /v1/cookbooks/:cookbook/recipes/:recipe` *(application/json)*

| Parameter | Type          | Description                                        |
|-----------|---------------|----------------------------------------------------|
| :cookbook | string (UUID) | The unique identifier of the cookbook in question. |
| :recipe   | string (UUID) | The unique identifier of the recipe in question.   |

**Response Body:** *(application/json)*

| Key                            | Type          | Description                                                                              |
|--------------------------------|---------------|------------------------------------------------------------------------------------------|
| .status                        | string        | Always exists. Denotes the pass/fail status of the transaction.                          |
| .info                          | string        | Always exists. Additional human-readable information.                                    |
| .recipe                        | object        | Exists if recipe retrieval was successful.                                               |
| .recipe.id                     | string (UUID) | Denotes the unique identifier of the recipe.                                             |
| .recipe.cookbook               | string (UUID) | The unique identifier of the cookbook associated with the recipe.                        |
| .recipe.product                | string (UUID) | The unique identifier of the commodity that is being produced.                           |
| .recipe.yield                  | integer       | The amount of product that is produced.                                                  |
| .recipe.work                   | string        | The type of work being performed. One of: `PURCHASE`, `OBTAIN`, `CRAFT`, `SMELT`, `WAIT` |
| .recipe.cost                   | float         | The amount of work being performed.                                                      |
| .recipe.ingredients            | array         | The set of ingredients required to perform the transmutation.                            |
| .recipe.ingredients[]          | object        | A specific ingredient.                                                                   |
| .recipe.ingredients[].id       | string (UUID) | The unique identifier of the commodify that is used as an ingredient.                    |
| .recipe.ingredients[].quantity | integer       | The amount of the ingredient required for the transmutation.                             |

**Status Codes:**

| Code | Status | Info                         |
|------|--------|------------------------------|
| 200  | ok     | Retrieved recipes.           |
| 404  | error  | Cookbook not found.          |
| 500  | error  | Internal server error.       |
| 503  | error  | Database malfunction.        |

## Modify a Recipe

**Endpoint:** `PATCH /v1/cookbooks/:cookbook/recipes/:recipe` *(application/json)*

| Parameter | Type          | Description                                        |
|-----------|---------------|----------------------------------------------------|
| :cookbook | string (UUID) | The unique identifier of the cookbook in question. |
| :recipe   | string (UUID) | The unique identifier of the recipe in question.   |

**Request Body:**

| Parameter               | Type          | Description                                                                                                          |
|-------------------------|---------------|----------------------------------------------------------------------------------------------------------------------|
| .product                | string (UUID) | Optional. The unique identifier of the commodity that is being produced.                                             |
| .yield                  | integer       | Optional. The amount of product that is produced.                                                                    |
| .work                   | string        | Optional. The type of work being performed. Valid values: `PURCHASE`, `OBTAIN`, `CRAFT`, `SMELT`, `WAIT`             |
| .cost                   | float         | Optional. The amount of work being performed. Must be positive.                                                      |
| .ingredients            | array         | Optional. If specified, the entire set is overwritten. The set of ingredients required to perform the transmutation. |
| .ingredients[]          | object        | A specific ingredient.                                                                                               |
| .ingredients[].id       | string (UUID) | The unique identifier of the commodity that is to be used as an ingredient.                                          |
| .ingredients[].quantity | integer       | The amount of the ingredient required for the transmutation. Must be positive.                                       |

**Response Body:** *(application/json)*

| Key                            | Type          | Description                                                                              |
|--------------------------------|---------------|------------------------------------------------------------------------------------------|
| .status                        | string        | Always exists. Denotes the pass/fail status of the transaction.                          |
| .info                          | string        | Always exists. Additional human-readable information.                                    |
| .recipe                        | object        | Exists if recipe creation was successful.                                                |
| .recipe.id                     | string (UUID) | Denotes the unique identifier of the recipe.                                             |
| .recipe.cookbook               | string (UUID) | The unique identifier of the cookbook associated with the recipe.                        |
| .recipe.product                | string (UUID) | The unique identifier of the commodity that is being produced.                           |
| .recipe.yield                  | integer       | The amount of product that is produced.                                                  |
| .recipe.work                   | string        | The type of work being performed. One of: `PURCHASE`, `OBTAIN`, `CRAFT`, `SMELT`, `WAIT` |
| .recipe.cost                   | float         | The amount of work being performed.                                                      |
| .recipe.ingredients            | array         | The set of ingredients required to perform the transmutation.                            |
| .recipe.ingredients[]          | object        | A specific ingredient.                                                                   |
| .recipe.ingredients[].id       | string (UUID) | The unique identifier of the commodify that is used as an ingredient.                    |
| .recipe.ingredients[].quantity | integer       | The amount of the ingredient required for the transmutation.                             |

**Status Codes:**

| Code | Status | Info                         |
|------|--------|------------------------------|
| 200  | ok     | Modified recipe.             |
| 400  | error  | Yield out of bounds.         |
| 400  | error  | Invalid work method.         |
| 400  | error  | Cost out of bounds.          |
| 400  | error  | Invalid ingredient quantity. |
| 400  | error  | Syntax error.                |
| 404  | error  | Recipe not found.            |
| 404  | error  | Unsupported product.         |
| 404  | error  | Unsupported ingredient.      |
| 500  | error  | Internal server error.       |
| 503  | error  | Database malfunction.        |

## Delete a Recipe

**Endpoint:** `DELETE /v1/cookbooks/:cookbook/recipes/:recipe` *(application/json)*

| Parameter | Type          | Description                                        |
|-----------|---------------|----------------------------------------------------|
| :cookbook | string (UUID) | The unique identifier of the cookbook in question. |
| :recipe   | string (UUID) | The unique identifier of the recipe in question.   |

**Response Body:** *(application/json)*

| Key                            | Type          | Description                                                                              |
|--------------------------------|---------------|------------------------------------------------------------------------------------------|
| .status                        | string        | Always exists. Denotes the pass/fail status of the transaction.                          |
| .info                          | string        | Always exists. Additional human-readable information.                                    |

**Status Codes:**

| Code | Status | Info                         |
|------|--------|------------------------------|
| 200  | ok     | Deleted recipe.              |
| 404  | error  | Recipe not found.            |
| 500  | error  | Internal server error.       |
| 503  | error  | Database malfunction.        |
