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

![ER](http://i.imgur.com/Xx9zTmE.png)

```graphviz
digraph er {
  rankdir=LR;
  graph [overlap=false, splines=false];
  node [shape=record, fontname="serif"];

  recipe [label="<e> Recipe
    | title \l\
    | description \l\
    | created_at \l\
    | updated_at \l\
    | photo \l\
    | favorite \l\
    | prep_time \l\
    | num_persons \l\
    | <ingredients>ingredients [] \l\
    | <directions> directions [] \l\
    | <tags> tags [] \l\
    | <bites> bites [] \l\
    | <gallery> gallery [] \l\
  "]
  ingredient [label="<e> Ingredient
    | title \l\
    | photo \l\
    | created_at \l\
    | updated_at \l\
    | <tags> tags [] \l\
  "]
  recipe_ingredient [label="<e> RecipeIngredient
    | amount \l\
    | unit \l\
    | created_at \l\
    | updated_at \l\
    | <ingredient> ingredient \l\
  "]

  direction [label="<e> Direction
    | sort_order \l\
    | title \l\
    | content \l\
  "]
  tag [label="<e> Tag
    | title \l\
    | created_at \l\
    | updated_at \l\
  "]
  bite [label="<e> Bite
    | created_at \l\
    | location \l\
  "]
  gallery_image [label="<e> GalleryImage
    | title \l\
    | created_at \l\
    | updated_at \l\
  "]

  recipe:directions -> direction:e
  recipe:tags -> tag:e
  recipe:ingredients -> recipe_ingredient:e
  recipe:bites -> bite:e
  recipe:gallery -> gallery_image:e

  recipe_ingredient:ingredient -> ingredient:e

  ingredient:tags -> tag:e
}
```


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