# Models

## Jasper's Initial Model Idea

```
┌───────────┐                            ┌────────────────┐                 
│RecipeStep │                            │RecipeIngredient│                 
│           │     ┌────────────────┐     │                │                 
│recipe     ├─────▶Recipe          ◀─────┤recipe          │     ┌──────────┐
│order      │     │                │     │ingredient      ├─────▶Ingredient│
│picture    │     │title           │     │form            │     │          │
│description│     │slug            │     │amount          │     │title     │
└───────────┘     │picture         │     │unit            │     └──────────┘
                  │description     │     └────────────────┘                 
                  │preparation_time│                                        
                  │cooking_time    │                                        
                  │waiting_time    │                                        
                  │num_persons     │                                        
                  │ingredients     │                                        
                  │type            │                                        
                  │source          │                                        
                  │created         │                                        
                  │updated         │                                        
                  └────────────────┘                                                                              
```

## Raymond's Initial Model Idea



## Features (todo: move)
recipe suggestions
recipe management
ingredient management
recipe ingredients to grocery list
[login/logout]
[sign-up]
check-in (register when you last prepared a recipe, so it’s less relevant for suggestions)
automatic unit conversion (for ingredients)
auto-adjust required ingredients for amount of eaters
automatically suggest/complete ingredients when entering them in a recipe
tablet optimised interface
voice control to step through cooking directions

tabs :
home: recipes (w/ suggest button and optional filters)
ingredients
groceries (ability to export to third party lists, no update of exported list because it should only contain ingredients relevant to the recipe)
account (settings, profile, etc.)