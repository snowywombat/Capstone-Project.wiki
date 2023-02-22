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
    "description": "Start by cooking the rice. Rinse 1 cup of rice in cold water and drain. In a pot, add 1.5 cups of water and the rice. Bring to a boil, then reduce the heat to low and cover. Cook for 18-20 minutes or until the water is absorbed and the rice is tender. Once the rice is cooked, transfer it to a large bowl and fluff it with a fork to separate the grains. In a large pan or wok, heat 2 tablespoons of oil over medium-high heat. Add diced onions and cook until they are soft and translucent. Add minced garlic and cook for another 30 seconds. Add your choice of protein (chicken, shrimp, beef, or tofu) and cook until it is no longer pink. Push the protein to one side of the pan and add beaten eggs to the other side. Scramble the eggs until cooked, then mix them with the protein. Add diced vegetables (carrots, peas, corn, bell peppers, and/or green onions) and cook until they are tender. Add the cooked rice to the pan and stir to combine with the vegetables and protein. Add soy sauce, oyster sauce, and sesame oil to the pan, stirring until the rice is evenly coated and the ingredients are well combined. Continue to stir-fry the rice for a few more minutes until it is heated through and slightly crispy. Serve hot, garnished with fresh herbs like cilantro or parsley, and enjoy!",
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