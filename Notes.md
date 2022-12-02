## Schema Purpose

## Schema in Use

## Parts
### Food Labs

### Recipes

### Partials
- Essentially a delta of change. A diff if you will. And you will.
- Each partial behaves differently

## Action Items
- Find recipes
- Massage into existing schema (one from package)
- Andric
  - Make the UI
- Jorge
  - Look into instructions & start schema

## Thoughts
### Instruction stuff
Would this make the instructions part more complicated? Perhaps call pre-process steps?
- Prep
- Pre-cook
  - ex: Preheat oven
- Modifier, does it make sense to rename this to 'prep'?
- Consider floats on ingredients (fuckin' floats muh dude)
- So, what if we had a recipe that required other more complicated recipes?
  - Ex: demi glace

## Bugs
- The fuck is `ingredient_1` in the `.yaml` output?

```json
{
  "description": "Lorem ipsum dolor sit amet, consectetur elit",
  "type": "",
  "timing": "2hr",
  "images": [],
  "tip": "Lorem ipsum dolor sit amet, consectetur elit",

  "ingredients": [{
    "delta": 1,
    "id": "RS-rw9iV65rqYE",
    "name": "ingredient name",  
    "required": "boolean",
    "modifier": "modifier",
    "units": "...",
    "amount": "...",  
    "alternate": "...",
    "link": "..."  
  }, {
    "delta": -10,
    "id": "RS-rw9iV65rqYB",
    "name": "ingredient name",  
    "required": "boolean",
    "modifier": "modifier",
    "units": "...",
    "amount": "...",  
    "alternate": "...",
    "link": "..."  
  }],  
  "text": {
    "long": "Lorem ipsum dolor sit amet, consectetur elit",
    "short": "Lorem ipsum"
  },
  "techniques": {
    "why": "Lorem ipsum dolor sit amet, consectetur elit",
    "technique": "Lorem ipsum dolor sit amet, consectetur elit"
  },
}```
