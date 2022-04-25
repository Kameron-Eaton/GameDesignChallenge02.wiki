# Steve Salah Classes
- Destroy: Destroys object that the script is on if bullet collides with it.
- Gun: Uses RayCast to shoot Projectiles out of the weapon if enough ammo is held. Destroys objects containing the destroy script
- HurtPlayer: If the turret hits the player with a projectile, it reduces the players health by 25.
- TurretControl: Finds the players position and locks onto it, if the player is within its range. The turret turns toward the player and shoots at it on a time based fire rate.

# Kameron Eaton Classes
- DestroyOnSwitch: Destroys itself when its associated Switch is set to true.
- Equipment: Handles equipment items as a child of the item class.
- FlashlightController: Turns flashlight on and off with 'F'.
- GameManager: Manages player health and scene transitions.
- Interactable: Abstract class for interactable items. Contains flag for if an item is required to interact with the interactable
- Item: Handles inventory items that can be used to unlock certain Interactables.
- ItemPickup: Adds item to a player's inventory if they interact with it while it is in reach.
- MouseLook: Allows player to look around with the mouse.
- KillLights: Turns off all lights associated with the script
- EquipmentSwitch: Allows the player to swap the equipment held in their hands.
- OpenDoor: Plays the door open animation when a door is interacted with.
- PlayerMovement: Controls movement, jumping, and crouching.
- Switch: Handles door and vent interactables. When state of switch is set to true, scripted events happen
- KeyItem: Stores key items in inventory. Child of Item class.