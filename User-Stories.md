## - Recipes

### Create Recipes

- As a logged-in user, I want to be able to post my recipes.
  - When I'm on the `/recipes` page:
    - I can add and submit a new recipe.
      - So that I can share my culinary creations with the community.

### Viewing Recipes

- As a logged in _or_ logged out user, I want to be able to browse through the most recent recipes posted by users.

  - When I'm on the `/recipes` page:
    - I can view all the current recipes on the website
      - So that I can gain inspiration from other's recipes / make and enjoy the recipe for myself.

- As a logged in _or_ logged out user, I want to be able to view a particular recipe with its reviews.
  - When I'm on the `/recipes/:recipeId` page:
    - I can view the entirety of the recipe's content
      - So that I can view the recipe and see what reviews other users have given it.

### Updating Recipes

- As a logged-in user, I want to be able to update my recipes by clicking an Edit button associated with the recipe on the recipe's page.
  - When I'm on the `/recipes/:recipeId` page:
    - I can click "Edit" to make permanent changes to the recipe I have posted.
      - So that I can make updates to my recipe if there is an error, or if I decide to update.

### Deleting Recipes

- As a logged-in user, I want to be able to delete my recipes by clicking a Delete button associated with the recipe on the recipe's page.
  - When I'm on the `/recipes/:recipeId` page:
    - I can click "Delete" to permanently delete a recipe I have posted.
      - So that I can remove my recipe from the website if I wish.

## - Reviews

### Create Reviews

- As a logged-in user, I want to be able to post a review.
  - When I'm on the `/recipes/:recipeId` page:
    - I can add a review to an existing recipe.
      - So that I can share my evaluation of the recipe.

### Viewing Reviews

- As a logged in _or_ logged out user, I want to be able to view all the reviews that a recipe has.
  - When I'm on the `/recipes/:recipeId` page:
    - I can view all the current reviews on the website
      - So that I can see what others thought of the recipe.

### Updating Reviews

- As a logged-in user, I want to be able to edit my reviews by clicking an Edit button associated with the recipe I created.
  - When I'm on the `/recipes/:recipeId` page:
    - I can click "Edit" to make permanent changes to the review I posted
      - So that I can fix any errors or change my thoughts on the review I posted.

### Deleting Reviews

- As a logged-in user, I want to be able to delete my review by clicking a Delete button associated with the recipe I created a review on.
  - When I'm on the `/recipes/:recipeId` page:
    - I can click "Delete" to permanently delete a review I have posted
      - So that I can remove my review from the website if I wish.