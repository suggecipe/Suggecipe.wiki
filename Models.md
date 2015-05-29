# Models

## Jasper's Initial Model Idea

```
                                                                  
        ┌────────────────┐                                        
        │Recipe          │                                        
        │                │                                        
        │title           │                                        
        │slug            │                                        
        │picture         │                                        
        │description     │                                        
        │preparation_time│                                        
        │cooking_time    │                                        
        │waiting_time    │                                        
        │num_persons     │     ┌────────────────┐                 
        │ingredients     │     │RecipeIngredient│                 
        │type            │     │                │                 
        │source          │     │recipe          │     ┌──────────┐
        │created         │     │ingredient      │     │Ingredient│
        │updated         │     │form            │     │          │
        └────────────────┘     │amount          │     │title     │
          ┌───────────┐        │unit            │     └──────────┘
          │RecipeStep │        └────────────────┘                 
          │           │                                           
          │recipe     │                                           
          │order      │                                           
          │picture    │                                           
          │description│                                           
          └───────────┘                                           
```

## Raymond's Initial Model Idea