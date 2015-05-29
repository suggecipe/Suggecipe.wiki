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