There exists a basic API to create, read, and update a Recipe, Ingredient, Instruction, Measurement, and User. There are essentially two types of functions: getters and setters. For each, when you emit the socket signal, the response is sent on the same signal. For instance, if you emit the 'getRecipe' signal, then the response is also sent on 'getRecipe'.

Here's how you use the getters and setters:

**Getters**

|Signal|Arguments|Response|
|---|---|---|
|getRecipe|opts|{success: Boolean, message: String, recipes: Array}|
|getIngredient|opts|{success: Boolean, message: String, ingredients: Array}|
|getInstruction|opts|{success: Boolean, message: String, instructions: Array}|
|getMeasurement|opts|{success: Boolean, message: String, measurements: Array}|
|getUser|opts|{success: Boolean, message: String, users: Array}|

**Setters**

|Signal|Arguments|Response|
|---|---|---|
|saveRecipe|recipeObj|{success: Boolean, message: String, response: Array}|
|saveIngredient|ingredientObj|{success: Boolean, message: String, response: Array}|
|saveInstruction|instructionObj|{success: Boolean, message: String, response: Array}|
|saveMeasurement|measurementObj|{success: Boolean, message: String, response: Array}|
|saveUser|userObj|{success: Boolean, message: String, response: Array}|

**Example**
```javascript
// Init function to receive recipes
socket.on('getRecipe', (response) => {
    if(response.success) {
        console.log(response.recipes) // Array of recipes for user with id '1234'
    }
    else {
        console.log(`Error - couldn't get recipes: ${response.message}`);
    }
});

// Emit signal to retrieve recipes from database
socket.emit('getRecipe', {authorID: '1234'});
```

For information on how each collection looks in the database, please refer to [[Database Models]].