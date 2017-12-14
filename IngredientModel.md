```javascript
mongoose.Schema({
    name: {type: String, required: true},
    isRecipe: {type: Boolean, required: true, default: false},
    recipeId: {type: String},
});
```