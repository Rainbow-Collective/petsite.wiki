# How do pets gain skills from a development perspective?

## Database-y and probably incurs a lot of fetch latency

The way the game behaves can be affected by changing the rules. Inspect JSON stored rules on entities on loading an area. 

- entity types have a "has rules" property in the entity type lookup table
- if 'it' can have rules, check to see if it has rules
- if it has rules, add to the list of game rules to be evaluated at the start of each scene

## Skill typing

- Type the skills and reference the skills from the entity class