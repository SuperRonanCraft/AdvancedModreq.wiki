Here's the full description of every part of the menu file!
Need the default file? Get it [here](files/menu.yml)

## Summary ##
- [Information](#information)
    - [Creating an Item](#creating-an-item)
- [File Configuration](#file-configuration)
    - [List](#list)
    - [Status](#status)
    - [Claimed](#claimed)
    - [Reply](#reply)
    - [Info](#info)
    - [Rating](#rating)
    - [General](#general)
    - [Flagged](#flagged)
    - [Importance](#importance)
    - [Category](#category)
---

#### Information ####
### Creating an Item ###
Learn how to create an item. The format for an item is `<itemName>:[amount]:[durability]`  
Examples:  
- 25 Red Wool = `wool:14:25`  
- Item With Placeholders = `stained_glass:%ticket_importance%:%ticket_rating%`

---
#### File Configuration ####
### List ###
Configuration section for the command `/amr list [open/close/all/flag] [chat]`

### Status ###
Configuration section for the command `/amr status [player]`

### Claimed ###
Configuration section for the command `/amr claim list`

### Reply ###
Configuration section for the command `/amr replies <ticketID>` or after clicking a tickets replies.

### Info ###
Configuration section for the command `/amr view <ticketID>` or after clicking a ticket in [List](#list)

### Rating ###
Configuration section for the command `/amr rate <ticketID>`

### General ###
Configuration section for inventories with pages

### Flagged ###
Basic settings for tickets that are flagged in an inventory

### Importance ###
Configuration section for the command `/amr importance <ticketID>` or when creating a ticket with an importance level

### Category ###
Configuration section for the command `/amr categories` or when creating a ticket with a category