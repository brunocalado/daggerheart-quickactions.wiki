# Fate Roll

Request a fate roll.

Hope
```javascript
QuickActions.Fate('hope');
```

Fear
```javascript
QuickActions.Fate('fear');
```

If you add the `ask` it will ask the user to pick a die.
```javascript
QuickActions.Fate('hope', 'ask');
// Or
QuickActions.Fate('fear', 'ask');
```

Use the system fate roll
```javascript
QuickActions.Fate('hope', "system");
// Or
QuickActions.Fate('fear', "system");
```

# Chain Lightning
GM use only. Player rolls spellcasting and damage. GM enters values into this macro after selecting the source token.

```javascript
QuickActions.Features('Chain Lightning');
```

# Beastform
This function creates a folder structure in a selected path. Once created, you can add images to each beastform folder. This is the fastest way to bulk-assign images to your beastforms.

Example: The structure will look like this:

* RootFolder/Tier1/AgileScout
* RootFolder/Tier1/AquaticScout
* RootFolder/Tier1/HouseholdFriend

<p align="center"><img width="400" src="https://github.com/brunocalado/daggerheart-quickactions/blob/main/docs/beastformfolders.webp?raw=true"></p>

Simply place all the images you want to use for a specific beastform inside its corresponding folder (e.g., the AgileScout folder).

<p align="center"><img width="400" src="https://github.com/brunocalado/daggerheart-quickactions/blob/main/docs/beastformmain.webp?raw=true"></p>

```javascript
QuickActions.Beastform();
```

When the system is updated, these settings will be lost. To prevent this, enable the 'Auto Update Beastform Paths' setting, which automatically restores them upon detecting an update. Before enabling this, ensure the correct path is entered in the 'Beastform Root Folder' field.

<p align="center"><img width="400" src="https://github.com/brunocalado/daggerheart-quickactions/blob/main/docs/beastformsettings.webp?raw=true"></p>
