# Paths
* /map
* /entities
* /items
* /users
* /sessions
# API  Data and Uses

## Data Structure 
* Auth
    * The sessions controller works with this table to control authenticated access to the game
    * Users have a username and a password digest. The digest should not be provided to the client.
* Pet Statuses
        * Can find through owner - either yourself or a friend (?)
    * Name
    * Hunger
    * Attention
    * Weight
    * Height 
* User - Pet relationships
    * User’s relationship to pet
    * Pet bio
    * Guestbook (history of user interactions)
    * IF OWNER: can update bio
* Users save-game-data
    * Links users to a save file
* User save game json
    * User’s sprite 
    * Position on the map
    * Map seed
    * Current stats
* Environment save data
        * Another function somewhere in the ruby app should calculate the available food points in a player’s garden if the map type is player garden, and set the pet’s hunger accordingly if there is not enough food available in the garden
    * Seed for generating pathable areas
    * Environment type used for determining tileset
    * Entity manifest
        * Entity id
        * Position
        * Placed by  - mostly for community management reasons
* Entity lookup data
    * Entities have type names (class)
    * Abilities (determines what interactions are available)
    * Sprite lookup
* Sprite Table
    * Just a list of ID’s and img paths
    * Not directly accessible via api
