## Recipes

### - Get all recipes

Returns all the recipes

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/recipes
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

```json
  {
    "Recipes": [
      {
        "id": 1,
        "userId": 1,
        "name": "Fried Rice",
        "description": "This easy-to-follow recipe combines tender chicken, fragrant herbs and spices, and colorful veggies into a delicious one-pan meal. Perfectly balanced and packed with flavor, it's sure to become a family favorite.",
        "imgUrl": "image url",
        "createdAt": "05/27/2021"
      }
    ]
  }
```

### - Get details of a recipe by id

Returns the details of a recipe specified by its id.

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/recipes/:recipeId
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "id": 1,
  "userId": 1,
  "name": "Fried Rice",
  "description": "This easy-to-follow recipe combines tender chicken, fragrant herbs and spices, and colorful veggies into a delicious one-pan meal. Perfectly balanced and packed with flavor, it's sure to become a family favorite.",
  "imgUrl": "image url",
  "createdAt": "05/27/2021",
  "user": { 
     "id": 1,
     "firstName": "Jane",
     "lastName": "Doe",
   },
  "kitchenware": [
     {
     "id": 1,
     "name": "bowl",
     }
   ]
  "ingredients": [
    {
    "id": 1,
    "servingsNum": 8,
    "measurementNum": 2,
    "measurementType": "cups",
    "description": "diced carrots",
    }
   ]
  "preparation": [
    {
    "id": 1,
    "description": "Start by cooking the rice. Rinse 1 cup of rice in cold water and drain. In a pot, add...",
    }
   ]
}
```

- Error response: Couldn't find a Recipe with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:

```json
{
  "message": "Recipe couldn't be found",
  "statusCode": 404
}
```

### - Create a new recipe

Creates and returns a new recipe

- Require Authentication: true
- Request

  - Method: POST
  - URL:/api/recipes
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "name": "Gyros",
  "description": "Gyros are made with marinated meat (traditionally lamb or beef) cooked on a vertical spit and served in a warm pita with veggies and tzatziki.",
  "imgUrl": "image url"
}
```

- Successful Response
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "id": 1,
  "userId": 1,
  "recipeId": 1,
  "name": "Gyros",
  "description": "Gyros are made with marinated meat (traditionally lamb or beef) cooked on a vertical spit and served in a warm pita with veggies and tzatziki.",
  "imgUrl": "image url"
  "createdAt": "04/12/2022"
}
```

- Error Response Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "message": "Validation Error",
  "statusCode": 400,
  "errors": {
    "name": "Name is required",
    "description": "Description is required",
    "imageUrl": "Image is required",
  }
}
```

### - Update Recipe

Updates and returns an existing recipe.

- Require Authentication: true
- Require proper authorization: Recipe must belong to the current user
- Request
  - Method: PUT
  - URL: /api/recipes/:recipeId
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "name": "Gyros",
  "description": "Gyros are made with marinated meat (traditionally lamb or beef) cooked on a vertical spit and served in a warm pita with veggies and tzatziki.",
  "imgUrl": "image url"
}
```

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "id": 1,
  "userId": 1,
  "recipeId": 1,
  "name": "Gyros",
  "description": "Gyros are made with marinated meat (traditionally lamb or beef) cooked on a vertical spit and served in a warm pita with veggies and tzatziki.",
  "imgUrl": "image url"
  "createdAt": "04/12/2022"
}
```

- Error Response Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "message": "Validation Error",
  "statusCode": 400,
  "errors": {
    "name": "Name is required",
    "description": "Description is required",
    "imageUrl": "Image is required",
  }
}
```

- Error response: Couldn't find a recipe with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "message": "Recipe couldn't be found",
    "statusCode": 404
  }
  ```

### - Delete a Recipe

Deletes an existing recipe.

- Require Authentication: true
- Require proper authorization: Recipe must belong to the current user
- Request
  - Method: DELETE
  - URL:/api/recipes/:recipeId
  - Body: none
- Successful Response

  - Status Code: 200
  - Headers:

    - Content-Type: application.json
    - Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Recipe with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "Recipe couldn't be found",
    "statusCode": 404
  }
  ```

---
## Reviews

### - Get all Reviews by a Recipe's id

Returns all reviews by recipe's id

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/recipes/:recipeId/reviews
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "Reviews": [
      {
        "id": 1,
        "userId": 1,
        "recipeId": 1,
        "stars": 5,
        "location": "Los Angeles, CA",
        "review": "This was a delicious recipe to make.",
        "createdAt": "08/11/2021",
        "User": {
        "id": 1,
        "firstName": "Jane",
        "lastName": "Doe"
      },
      }
    ]
  }
  ```
Error response: Couldn't find a Recipe with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Recipe couldn't be found",
    "statusCode": 404
  }
  ```

### - Create a Review for a Recipe based on the Recipe's id

Create and return a new review for a recipe specified by id.

- Require Authentication: true
- Request
  - Method: POST
  - URL: /api/recipes/:recipeId/reviews
  - Body:
  ```json
  {
    "review": "This was a delicious recipe to make.",
    "stars": 5,
    "location": "Los Angeles, CA",
  }
  ```
- Successful Response
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "Reviews": [
      {
        "id": 1,
        "userId": 1,
        "recipeId": 1,
        "review": "This was a delicious recipe to make.",
        "stars": 5,
        "location": "Los Angeles, CA",
        "createdAt": "08/11/2021"
      }
    ]
  }
  ```
  Error response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Validation error",
    "statusCode": 400,
    "errors": {
    "review": "Review is required",
    "stars": "Stars must be between 1 and 5",
    "location": "Location is required"
    }
  }
  ```

  Error response: Couldn't find a Recipe with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Recipe couldn't be found",
    "statusCode": 404
  }
  ```


### - Edit a Review

Update and return an existing review.

- Require Authentication: true
- Require proper authorization: Review must belong to the current user
- Request
  - Method: PUT
  - URL: /api/reviews/:reviewId
  - Body:
  ```json
  {
    "review": "This was a delicious recipe to make.",
    "stars": 5,
    "location": "Los Angeles, CA",
  }
  ```
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "Reviews": [
      {
        "id": 1,
        "userId": 1,
        "recipeId": 1,
        "review": "This was a delicious recipe to make.",
        "stars": 5,
        "location": "Los Angeles, CA",
        "createdAt": "08/11/2021"
      }
    ]
  }
  ```

  Error response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Validation error",
    "statusCode": 400,
    "errors": {
    "review": "Review is required",
    "stars": "Stars must be between 1 and 5",
    "location": "Location is required"
    }
  }
  ```

 Error response: Couldn't find a Review with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Review couldn't be found",
    "statusCode": 404
  }
  ```

### - Delete a Review

Delete an existing review.

- Require Authentication: true
- Require proper authorization: Review must belong to the current user
- Request
  - Method: DELETE
  - URL: /api/reviews/:reviewId
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "Successfully deleted",
    "statusCode": 200
  }
  ```

  Error response: Couldn't find a Review with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Review couldn't be found",
    "statusCode": 404
  }
  ```