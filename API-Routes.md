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
    "description": "Start by cooking the rice. Rinse 1 cup of rice in cold water and drain. In a pot, add 1 ½ cups of water and the rice. Bring to a boil, then reduce the heat to low and cover. Cook for 18-20 minutes or until the water is absorbed and the rice is tender. Once the rice is cooked, transfer it to a large bowl and fluff it with a fork to separate the grains. In a large pan or wok, heat 2 tablespoons of oil over medium-high heat. Add diced onions and cook until they are soft and translucent. Add minced garlic and cook for another 30 seconds. Add your choice of protein (chicken, shrimp, beef, or tofu) and cook until it is no longer pink. Push the protein to one side of the pan and add beaten eggs to the other side. Scramble the eggs until cooked, then mix them with the protein. Add diced vegetables (carrots, peas, corn, bell peppers, and/or green onions) and cook until they are tender. Add the cooked rice to the pan and stir to combine with the vegetables and protein. Add soy sauce, oyster sauce, and sesame oil to the pan, stirring until the rice is evenly coated and the ingredients are well combined. Continue to stir-fry the rice for a few more minutes until it is heated through and slightly crispy. Serve hot, garnished with fresh herbs like cilantro or parsley, and enjoy!",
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
  "img_url": "image url"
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
  "user_id": 1,
  "title": "DogsAndCats",
  "description": "nice animals",
  "city": "Los Angeles",
  "state": "California",
  "country": "USA",
  "img_url": "supercoolurlhere.com"
  "created_at": "02/02/2023"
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
    "title": "Photo title must be less than 50 characters",
    "city": "City is required",
    "state": "State is required",
    "country": "Country is required",
    "description": "Description is required"
  }
}
```

### - Update/Edit Photo

Updates and returns an existing photo.

- Require Authentication: true
- Require proper authorization: Spot must belong to the current user
- Request
  - Method: PUT
  - URL: /api/photos/:photoId
  - Headers:
    - Content-Type: application/json
  - Body:

```json
{
  "title": "DogsAndCats",
  "description": "nice animals",
  "city": "Los Angeles",
  "state": "California",
  "country": "USA",
  "img_url": "newurl.com"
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
  "user_id": 1,
  "title": "DogsAndCats",
  "description": "nice animals",
  "city": "Los Angeles",
  "state": "California",
  "country": "USA",
  "img_url": "newurl.com"
  "created_at": "02/02/2023"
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
    "title": "Photo title must be less than 50 characters",
    "city": "City is required",
    "state": "State is required",
    "country": "Country is required",
    "description": "Description is required"
  }
}
```

- Error response: Couldn't find a photo with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "message": "Photo couldn't be found",
    "statusCode": 404
  }
  ```

### - Delete a Photo

Deletes an existing photo.

- Require Authentication: true
- Require proper authorization: Photo must belong to the current user
- Request
  - Method: DELETE
  - URL:/api/photos/:photoId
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

- Error response: Couldn't find a Photo with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "Photo couldn't be found",
    "statusCode": 404
  }
  ```

---
## Comments

### - Get all Comments of the Current User

Returns all comments of the current user

- Require Authentication: true
- Request
  - Method: GET
  - URL: /api/comments/current
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "Comments": [
      {
        "id": 1,
        "user_id": 1,
        "photo_id": 1,
        "comment": "What an awesome photo!"
        "created_at": "04/15/2021",
        "User": {
          "id": 1,
          "firstName": "Jane",
          "lastName": "Doe",
        },
        "Photos": {
          "id": 1,
          "user_id": 1,
          "title": "DogsAndCats",
          "description": "nice animals",
          "city": "Los Angeles",
          "state": "California",
          "country": "United States"
          "img_url": "!!REPLACE WITH S3 BUCKET!!",
        },
      }
    ]
  }
  ```

### - Get all Comments by a Photo's id

Returns all comments by photo's id

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/photos/:photoId/comments
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "Comments": [
      {
        "id": 1,
        "user_id": 1,
        "photo_id": 1,
        "comment": "What an awesome photo!"
        "created_at": "04/15/2021",
        "User": {
        "id": 1,
        "firstName": "Jane",
        "lastName": "Doe"
      },
      }
    ]
  }
  ```
Error response: Couldn't find a Photo with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Photo couldn't be found",
    "statusCode": 404
  }
  ```

### - Create a Comment for a Photo based on the Photo's id

Create and return a new comment for a photo specified by id.

- Require Authentication: true
- Request
  - Method: POST
  - URL: /api/photos/:photoId/comments
  - Body:
  ```json
  {
    "comment": "What an awesome photo!"
  }
  ```
- Successful Response
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "Comments": [
      {
        "id": 1,
        "user_id": 1,
        "photo_id": 1,
        "comment": "What an awesome photo!"
        "created_at": "04/15/2021"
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
    "comment": "Comment is required"
    }
  }
  ```

  Error response: Couldn't find a Photo with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Photo couldn't be found",
    "statusCode": 404
  }
  ```


### - Edit a Comment

Update and return an existing comment.

- Require Authentication: true
- Require proper authorization: Comment must belong to the current user
- Request
  - Method: PUT
  - URL: /api/comments/:commentId
  - Body:
  ```json
  {
    "comment": "This photo is super cool."
  }
  ```
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "Comments": [
      {
        "id": 1,
        "user_id": 1,
        "photo_id": 1,
        "comment": "This photo is super cool."
        "created_at": "04/15/2021"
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
    "comment": "Comment is required"
    }
  }
  ```

 Error response: Couldn't find a Comment with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Comment couldn't be found",
    "statusCode": 404
  }
  ```

### - Delete a Comment

Delete an existing comment.

- Require Authentication: true
- Require proper authorization: Comment must belong to the current user
- Request
  - Method: DELETE
  - URL: /api/comments/:commentId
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

  Error response: Couldn't find a Comment with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Comment couldn't be found",
    "statusCode": 404
  }
  ```

---

## Albums

### - Get details from album by album id

Returns photos from an album by album Id

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/album/:albumId
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "id": 1,
    "album_name": "DogsAndCats"
    "photos": [
      {
        "id": 1,
        "user_id": 1,
        "title": "DogsAndCats",
        "description": "nice animals",
        "city": "Los Angeles",
        "state": "California",
        "country": "United States"
        "img_url": "!!REPLACE WITH S3 BUCKET!!",
        "createdAt": "02/02/2023"
      }
    ]

  }
  ```

* Error response: Couldn't find an Album with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```
  {
    "message": "Album couldn't be found",
    "statusCode": 404
  }
  ```

### - Get all Albums

Returns photos from an album by album Id

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/albums
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "Albums": [
      {
        "album_name": "DogsAndCats"
        "id": 1
      }
    ]
  }
  ```

### - Create an album

Creates an empty album

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/albums
  - Body:

  ```json
  {
    "album_name": "DogsAndCats"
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
    "album_name": "DogsAndCats"
    "photos": []
  }
  ```

- Error Response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "Validation Error",
    "statusCode": 400,
    "errors": {
      "name": "Name must be 60 characters or less"
    }
  }
  ```

### - Add photo(s) to album

Add photo to an album by photo id

- Require Authentication: true
- Require proper authorization: Current User must be the owner of album and owner of photos
- Request

  - Method: PUT
  - URL: /api/albums/:albumId
  - Body:

  ```json
  {
    "photoId": 1
  }
  ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "message": "Successfully Added"
  }
  ```

- Error Response

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "message": "Couldn't find photo with the specified id"
  }
  ```

- Authentication Error Response
  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "Forbidden"
  }
  ```

### - Delete an album

Delete an album by id

- Require Authentication: true
- Require proper authorization: Current User must be the owner of album
- Request

  - Method: DELETE
  - URL: /api/albums/:albumId
  - Body: none

  ```json
  {
    "album_name": "DogsAndCats"
  }
  ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "message": "Successfully Deleted"
  }
  ```

- Error Response

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
  {
    "message": "Couldn't find album with the specified id"
  }
  ```

- Authentication Error Response
  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:
  ```
  {
    "message": "Forbidden"
  }
  ```

---

## Tags

### - Get all tags

Returns all the Tags

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/tags
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "Tags": [
      {
        "id": 1,
        "tag_name": "Funny",
      },
      {
        "id": 2,
        "tag_name": "Romantic",
      }
    ]
  }
  ```

### - Get all tags attatched to an photo

Returns all the Tags for one photo

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/photos/:photoId/tags
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "PhotoId": 5
    "Tags": [
      {
        "id": 1,
        "tag_name": "Funny",
      },
      {
        "id": 2,
        "tag_name": "Romantic",
      }
    ]
  }

* Error response: Couldn't find a Photo with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Photo couldn't be found",
    "statusCode": 404
  }
  ```


### - Get tag by id

Returns the Tag by the associated Tag Id

- Require Authentication: false
- Request
  - Method: GET
  - URL: /api/tags/:tagId
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "id": 1,
    "tag_name": "Funny",
  }
  ```

* Error response: Coulnd't find a Tag with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Tag couldn't be found",
    "statusCode": 404
  }
  ```

### - Create a new tag

Creates a new tag

- Require Authentication: True
- Request
  - Method: POST
  - URL: /api/tags
  - Body:
  ```json
  {
    "tag_name": "Stunning",
  }
  ```
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "id": 3,
    "tag_name": "Stunning",
  }
  ```

* Error response: That tag already exists
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "That Tag already exists",
    "statusCode": 400
  }
  ```
### - Add a tag to a photo

Adds a tag to a photo

- Require Authentication: True
- Require proper authorization: Photo must belong to the current user
- Request
  - Method: POST
  - URL: /api/photos/:photoId/tags/:tagId
  - Body: None

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "Tag successfully added",
    "statusCode": 200
  }
  ```


* Error response: Couldn't find a Tag with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Tag couldn't be found",
    "statusCode": 404
  }
  ```
* Error response: Tag already attached to photo
  - Status Code: 500
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Tag already attached to photo",
    "statusCode": 500
  }
  ```

* Error response: Couldn't find a Photo with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Photo couldn't be found",
    "statusCode": 404
  }
  ```

### - Remove a tag from a photo

Remove a tag from a photo

- Require Authentication: True
- Require proper authorization: Photo must belong to the current user
- Request
  - Method: DELETE
  - URL: /api/photos/:photoId/tags/:tagId
  - Body: None

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "message": "Tag successfully removed",
    "statusCode": 200
  }
  ```

* Error response: Couldn't find a Tag with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Tag couldn't be found",
    "statusCode": 404
  }
  ```

* Error response: Couldn't find a Photo with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Photo couldn't be found",
    "statusCode": 404
  }
  ```
* Error response: Tag exists but is not attached to photo
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  * Body:
  ```json
  {
    "message": "Tag not attatched to photo",
    "statusCode": 400
  }
  ```