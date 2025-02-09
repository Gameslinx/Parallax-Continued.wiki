# Compiling Parallax Continued from Source
If you wish to download Parallax Continued, you can find it on my Patreon [[HERE]](https://www.patreon.com/linx_)

This guide will walk you through how to compile and assemble the mod from the source.

## Prerequisites

### Environment

------------------------------------------------------------------------------------------------------------------------------------------------------


~~**Make sure you clone the Stable_Release3 branch. DO NOT CLONE THE MASTER BRANCH, as it often contains work-in-progress data not yet configured for the game**~~

For now, clone the Master branch

------------------------------------------------------------------------------------------------------------------------------------------------------


### Software

1. Unity version 2019.4.18f1 - You **must** use precisely this version
2. Visual Studio 2022 (or other preferred IDE) - this guide will assume you use Visual Studio

### Files

1. Clone the Parallax Continued repository
2. Browse to Mod Source/GameData and move all of the folders to your GameData folder - The lifeless eve patch folder is optional
3. Install Kopernicus
4. Install KSPBurst

## Compilation - Code

First open the Parallax.csproj file located in the Mod Source/Parallax folder. Find the '<GameDataPath>' entry and if applicable, change the file path to point to your KSP's GameData path. This should mean that all references and output paths are set and correctly located.

Now open the Parallax.sln file in the Mod Source folder. If all references are correctly set, you should have no errors. Otherwise, the errors will tell you to add an assembly reference - these are located in GameData as part of Kopernicus or KSPBurst, or refer to the KSP_x64_Data/Managed folder in your Kerbal Space Program folder.

Now build the solution. Usually this is Ctrl+B or F6, or via the Build tab at the top. If the GameData path is correctly set, this will output the built Parallax.dll and Parallax.bdb to GameData/Parallax/Plugins.

## Compilation - Shaders

Now start Unity and open the root Parallax Continued directory (the folder which contains the Assets folder). You'll get a few errors when first starting unity if you're missing the Burst and Mathematics addons but these can be ignored since we're only interested in the shaders.

### Terrain Shader

In Unity, browse to Assets/Shaders/Terrain. Select DiscardAll, Parallax and Wireframe. Go to Assets -> Build Shader Bundle and save these as ParallaxTerrain in GameData/Parallax/Shaders

### Scatter shaders

Now browse to Assets/Shaders/Scatters/InstancingShaders. Select Barebones, Bubble, InstancedBiplanar and InstancedSolid. Build these as ParallaxScatters in GameData/Parallax/Shaders

### Scaled Shaders

Now browse to Assets/Shaders/Scaled. Select the 'Raymarched Shadows' folder and the shaders 'ParallaxScaled' and 'ParallaxScaledBaked'. Build these as ParallaxScaled in GameData/Parallax/Shaders

### Compute Shaders

Now browse to Assets/Shaders/Scatters. Select TerrainScatters. Build this as ParallaxCompute in GameData/Parallax/Shaders

### Debug Shaders

Now browse to Assets/Shaders/Debug. Select everything except the Old Parallax folder. Build these as ParallaxDebug in GameData/Parallax/Shaders.
You might get an error with some shaders with this, it's safe to ignore - some of these debug shaders are old and need cleaning up.

## End

You're done! Launch the game, set your terrain detail to High, restart, and everything should work.