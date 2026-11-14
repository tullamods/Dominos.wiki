All commands are prefixed with `/dom` or `/dominos`

## General Commands

| Command   | Action |
| --------- | ------ |
| \<blank\> | Opens the options menu if Dominos Config is loaded, otherwise show slash command help information
| config    | Toggles configuration mode |
| lock      | Toggles configuration mode |
| bind      | Toggles binding mode |
| actions   | Toggles the action book |
| help      | Shows slash command help information |
| ?         | Shows slash command help information |
| version   | Outputs current version of Dominos in use |

## Bar Customization 

| Command | Arguments | Action | Available In Combat? |
| ------- | --------- | ------ | -------------------- |
| scale | `frames` `scale` | Adjusts the scale for the specified frames. A scale of 2 will double a frame's size, a scale of 0.5 will shrink it by half | No |
| setalpha | `frames` `alpha` | Adjusts the opacity level the specified frames. 0 is transparent, 1 is opaque | Yes |
| fade | `frames` `alpha` | Adjusts the faded opacity level the specified frames. 0 is transparent, 1 is opaque | Yes |
| setcols | `frames` `count` | Sets the number of columns for the specified frames to `count`, if applicable | No |
| pad | `frames` `width` `height` | Sets the padding of the specified frames to `width` and `height` | No |
| space | `frames` `spacing` | Sets the spacing of the specified frames to `spacing` | No |
| show | `frames` | Shows the given frames | No |
| hide | `frames` | Hides the given frames | No |
| toggle | `frames` | Shows frames that are hidden, hides frames that are not | No |
| abs | `<bars>X<buttons>` | Sets how many action to display, and the maximum number of buttons per bar. Example: 10x12 will give you 10 bars of twelve buttons each, 6x24 will give you six bars of 24 buttons each, and 24x6 will give you twenty-four bars of six buttons each. | No |

`frames` can be a space separated list of any of the following

| ID | Description |
| -- | ----------- |
| all | All Dominos bars |
| artifact | The artifact/azerite bar |
| `number` | Action Bar `number` |
| `start-end` | Action Bars `start` through `end` |
| bags | The bag bar |
| cast | The cast bar |
| class | The class bar |
| encounter | The encounter frame |
| extra | The extra ability frame |
| exp | The experience bar |
| menu | The menu bar |
| pet | The pet bar |
| mirrorTimer`number` | Mirror timer `number` |
| vehicle | The exit vehicle button |

## Profiles

| Command | Arguments | Action | Available In Combat? |
| ------- | --------- | ------ | -------------------- |
| set | `profile` | Switches your current profile to `profile` |
| delete | `profile` | Deletes `profile` |
| save | `profile` | Switches your current profile to `profile` and copies all of your settings from your old profile into it. A new profile is created if it does not exist already  |
| copy | `profile` | Copies all settings from `profile` into your current profile |
| reset | | Resets settings for your current profile |
| list | | Displays a list of all Dominos profiles |