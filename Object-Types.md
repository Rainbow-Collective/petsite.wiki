# Object Types
* Game Session Class 
    * Has levels
    * Methods
        * Save a game session
        * Load a game session
* Level class
    * Has the game board (2d array of tiles)
    * Has all the entities on the board
    * Game state subclass (allows sharing data between entities about what they can do or change and controls render queue passes. Modified through setState)
        * Attack methods
        * Am i on the board (dead/opened/standing) methods
    * Methods
        * Load a level
        * End a level
* Entity superclass
    * Position
    * sprite
    * Helper methods to find contents / tile adjacent to entity (example player.north will list what is on the tile north of the player)
* Mobile Entity Class (USER/ENEMY)
    * Stores data about characters
        * Actions
        * Movement
        * Scripted path
        * Inventory/Equipment
        * Player? NPC?
        * HP
        * Attack(?)/Actions
        * Movement
        * Drops
            * Items (ENEMY)
            * Bones file (Player)
* Sessile Entity Superclass 
    * Stores data about containers or traps
* Container entity (sessile subclass)
    * What item(s) are contained
    * Does it need a key
* Trap entity (sessile subclass)
    * HP
    * Attack
* Next Level entity (Sessile subclass)
    * Position
    * Ends level/Win
* Item class
    * Stores data about items
        * Modifies an entity’s attributes:
            * HP
            * Attack
            * Movement
        * Has name
