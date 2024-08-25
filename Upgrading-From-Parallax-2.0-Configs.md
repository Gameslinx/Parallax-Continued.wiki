# Upgrading From Parallax 2.0 Configs - Scatters

Planet packs that aren't currently compatible with Parallax Continued, but have Parallax support, are likely running Parallax 2.0.

## The Auto Upgrader

The config upgrader will attempt to upgrade configs from the Parallax 2.0 to Parallax Continued. The upgrader only processes terrain scatter configs, as the terrain configs have received changes that it can't guess.

### Usage
1. Install Parallax 2.0 alongside the planet pack that has configs that need upgrading
2. Delete the Parallax folder from GameData (keeping Parallax_StockTextures)
3. Download Parallax Continued, but only install its Parallax folder
4. Launch the game to the main menu
5. The config loader should have attempted to upgrade your configs, and will save them to GameData/Parallax/Exports/LegacyUpgrades

## Activating Upgraded Configs

Upgraded configs will look like this:
```
ParallaxScatters-UPGRADED
{
	Body
	{
		name = Dasar // To activate this config, replace ParallaxScatters-UPGRADED with ParallaxScatters
		configVersion = 2
                Scatter
                {
                        //[...]
                }
        }
}
```

> Note that configVersion = 2 indicates that the upgrade was successful.

You will need to replace `ParallaxScatters-UPGRADED` with `ParallaxScatters` to activate the config. It's worth moving the upgraded config from LegacyUpgrades to the actual location you'll save your configs.

Note that the upgrader has to do some guesswork with new parameters, so some manual editing with the ingame GUI (Ctrl + P) is recommended.