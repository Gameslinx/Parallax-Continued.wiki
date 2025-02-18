![image](https://github.com/user-attachments/assets/893190ee-77b0-44c3-b633-94bac776f529)

# Parallax Scaled Configs

## Prerequisites

Before creating a parallax scaled config you must replace the planet mesh with Parallax's cache file:
```
@Kopernicus:FOR[zYourModName] // The z is important for patch ordering. You could also use :AFTER, the ordering is up to you
{
    @Body[Moho]
    {
        %Debug
        {
            %exportMesh = True
            %update = True
        }
        %cacheFile = ParallaxContinued/Models/ScaledMesh.bin
    }
}
```

**If your planet has an atmosphere and will use Scatterer, you might want to replace the %cacheFile line with**
```
%cacheFile:NEEDS[!Scatterer] = ParallaxContinued/Models/ScaledMesh.bin
```
> Note that when using this you MUST add 'usingStockMesh = True` to your scaled config, see below

## Parallax Scaled Config

The scaled component of Parallax is pretty simple to set up. The stock Parallax configs provide these in a separate folder named 'Parallax_StockPlanetTextures' but this isn't necessary for planet modders.

The default node setup is as follows:
```
ParallaxTerrain
{
    Body
    {
        name = ...
        emissive = True/False

        // This is your terrain node
        ShaderProperties
        {

        }

        // This is your scaled node
        ParallaxScaledProperties
        {

        }
    }
}
```

For this wiki page we'll only be focusing on the `ParallaxScaledProperties` node.

## Example Node

This is a basic scaled properties node which adds textures to the scaled planet.
This example uses the "FromTerrain" mode which will be the most commonly used

```
ParallaxScaledProperties
{
    // Possible modes:
    // FromTerrain
    // Baked
    
    // Altitude in meters - Get these from the GUI readout after exporting a planet
    minTerrainAltitude = -1393
    maxTerrainAltitude = 6768
    
    // Shader modes
    mode = FromTerrain
    Material
    {
        _ColorMap = Parallax_StockPlanetTextures/Kerbin/PluginData/Kerbin_Color.dds
        _BumpMap = Parallax_StockPlanetTextures/Kerbin/PluginData/Kerbin_Normal.dds
        _HeightMap = Parallax_StockPlanetTextures/Kerbin/PluginData/Kerbin_Height.dds
        _PlanetBumpScale = 1
        Keywords
        {
            // None defined
        }
    }

    // By default, Parallax Scaled reads a lot of material properties from the terrain material defined in the ShaderProperties node
    // The TerrainMaterialOverride node allows you to adjust these. In this example, the _Tiling value on the scaled material does not inherit from the terrain material, and is instead set to 0.0009
    TerrainMaterialOverride
    {
        _Tiling = 0.0009
    }
}
```

## List of Keywords

Here are the possible keywords you can use on a scaled material:
|Name|Exposed Parameters|Function|Superseded By|
|--|--|--|--|
|EMISSION|_EmissionColor|Sets up your scaled terrain textures to use emission. This is set automatically if your ParallaxTerrain body has 'emissive = True'. You will likely not need to set this unless you ONLY want emissive terrain from orbit.|Nothing|
|OCEAN|_OceanSpecularPower, _OceanSpecularIntensity, _OceanAltitude|Enables the ocean from orbit and exposes specular params. By default this takes the ocean colour from your planet's actual ocean. Ocean altitude defaults to 0 (sea level)|OCEAN_FROM_COLORMAP|
|OCEAN_FROM_COLORMAP|_OceanSpecularPower, _OceanSpecularIntensity, _OceanAltitude|The same as OCEAN, but takes the ocean colour from the planet's _ColorMap|Nothing|
|ATMOSPHERE|_AtmosphereRimMap|Enables a simple atmosphere gradient on your planet. You should use `name:NEEDS[!Scatterer] = ATMOSPHERE` to apply the keyword to make sure it's replaced by Scatterer if it's installed|Nothing|
|SCALED_EMISSIVE_MAP|_EmissiveMap, _EmissiveIntensity|An additional colour map for emission, commonly used for molten worlds. Use _EmissiveIntensity to control how bright the emission is, and use colour in your _EmissiveMap.|Nothing|

## "Baked" mode

If you choose to use the "Baked" mode instead of "FromTerrain", all you need to do is remove the TerrainMaterialOverride node if you have one. The Baked mode implies your planet has detail baked into its maps and can forego the parallax terrain textures. Specular is stored in the alpha channel of the _ColorMap. For simple planets like asteroids or water worlds, use this, as it skips needing to load or shade the terrain and can improve performance.