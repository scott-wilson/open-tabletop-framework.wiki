YAML File
====

Each card is a single YAML file. It contains two sections, the metadata and the card body. Each section must be split with `---`

Metadata
========

The cards must have a metadata header that specifies details such as when the card was made, who made it, and what version the system the card is designed for. Any application that handles the cards must gracefully handle cases where there are missing keys in the metadata.

Example:
--------

```yaml
metadata:
  version: 0.1.0
  creator: Scott Wilson
  email: scott@propersquid.com
  # Date format is DD/MM/YY HH:MM:SS, and HH is from 0-23.
  date: 01/02/2013 01:23:45
  comments: This is my awesome card.
---
```

Body
====

The body contains data about the card, such as the name of the card, the active and passive abilities, and when the card can be used.

Fields
------

- `name` (mandatory): The human friendly name of the card.
- `passive` (optional): The passive effects of the card. This is described further in the `Effects Fields` section.
- `active` (optional): The passive effects of the card. This is described further in the `Effects Fields` section.
- `rating` (mandatory): The rating of the card. This can be any integer, and represents if the card helps the player, or is a detriment.
- `requires` (optional): A card or list of cards that this card depends on. The names are based off the relative path of the card. Example: `base/acrobatics`
- `stackable` (mandatory): Whether the card's effects can be stacked against itself multiple times.
- `out_of_turn` (mandatory): Whether the card can be used at any time, regardless of the player's turn.

Effects Fields
--------------

Each passive or active effects contains a human friendly description of the effect, and hints to a computer on what this card does. The hints are useful for player helper tools, or a full computer game that uses the system.

- `description` (mandatory): The human readable description of the card.
- `actions` (optional): A list of actions that the card does, and the triggering rules. More details in the `Actions` section.
- `skills` (optional): Skill attributes that the card affects. The values can be either `+/-percent%` to add or remove the value from the current percent, or `percent%` to set the current percent.
- `inventory` (optional): Actions that affect the character's inventory. More details in the `Inventory` section.
- `stats` (optional): Actions that affect the physical attributes of the character. More details in the `Stats` section.

### Actions

A single action in the actions list can contain the following fields:

- `action` (mandatory): The action function to run.
- `rules` (mandatory): The triggering rules to activate the action.
  - `relationship` (optional): The relationship of the target to the character.
    - `friend`: The target is friendly towards the character, and may try to aid the character.
    - `neutral`: The target is neither friendly, nor aggressive to the character.
    - `enemy`: The target is aggressive to the character, and may attack.
  - `event` (optional): Events to listen to in the world.
    - `on_target`: Returns the target selected by the character.
    - `nearest_target`: Returns the nearest target to the character.
  - `success` (optional): The success overrides to activate the action.
    - `always`: Always activate the action.
    - `random_percent`: The chance of success using a random percentage (from 0 - 100). The success attribute must also include `success_random_percent: percent`.

### Inventory

Inventory supports two fields. `add` and `remove`. Each field supports a list of items, and an optional quantity. Items must be named based off of the relative path to the card. Example: `items/sword`, or the special keyword `money`, which represents the world's currency.

Example:

```yaml
inventory:
  add:
    - items/sword
    - items/arrows: 100
  remove:
    - items/bow
    - money: 2
```

### Stats

Stats represent the physical attributes of the character.

- `defense` (optional): The defense of the character. `+/-int` will add or remove defense to the character, and `int` will set it.
- `max_speed` (optional): The maximum speed of the character, based off of the game rules.
- `physical_damage_received_multiplier` (optional): The multiplier of physical damage received by the character.