## How to create new kits?
To create new kits you need to follow this steps.
### Before creating the kit
You need to decide the identifier, the name, the icon and slot.\
In this example the identifier will be `supporter-kit`.\
The name will be `Supporter Kit` so we will use `Supporter_Kit` replacing spaces with underscore.\
The kit icon will be a diamond so we need to hold a diamond in our main hand.\
The slot we will use for the icon will be slot 0 (The first slot)\
\
Note: Don't use color nodes, you'll change that later in configuration file.

### Creating the empty kit
While holding the diamond in our hand we run the next command:\
`/alonsopvp kit create supporter-kit Supporter_Kit 0`

### Selecting armor and inventory
Place items in your inventory like if you had the kit, they will be saved in the exact slot you decide.\
Once you decide, run the next command:\
`/alonsopvp kit inventory supporter-kit` \
This will save the inventory for the kit.

### Adding rewards per kill
If you want players to get an item per kill like "sniper" kit which gives the player x3 arrows per kill.\
While holding the item you want to give run the next command:\
`/alonsopvp kit add supporter-kit`\
This will add a new reward for the kit when a player kills another.