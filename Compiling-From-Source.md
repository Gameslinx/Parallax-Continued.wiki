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

1. **Clone the Parallax Continued repository**

![image](https://github.com/user-attachments/assets/ebc3bd80-50ea-4a97-a883-19e462132318)

2. **Browse to Mod Source/GameData and move all of the folders to your GameData folder - The lifeless eve patch folder is optional**
3. **Install Kopernicus**
4. **Install KSPBurst**

## Compilation - Code

First open the Parallax.csproj file located in the Mod Source/Parallax folder. Find the '<GameDataPath>' entry and if applicable, change the file path to point to your KSP's GameData path. This should mean that all references and output paths are set and correctly located.

Now open the Parallax.sln file in the Mod Source folder. If all references are correctly set, you should have no errors. Otherwise, the errors will tell you to add an assembly reference - these are either located in GameData as part of Kopernicus or KSPBurst, or refer to the KSP_x64_Data/Managed folder in your Kerbal Space Program folder.

Now build the solution. Usually this is Ctrl+B or F6, or via the Build tab at the top. If the GameData path is correctly set, this will output the built Parallax.dll and Parallax.bdb to GameData/ParallaxContinued/Plugins.

![image](https://github.com/user-attachments/assets/6fc9e536-7e7e-4848-9e03-8a10bf6f56f6)


## Compilation - Shaders

Now start Unity and open the root Parallax Continued directory (the folder which contains the Assets folder). You'll get a few errors when first starting unity if you're missing the Burst and Mathematics addons but these can be ignored since we're only interested in the shaders.

### Terrain Shader

In Unity, browse to Assets/Shaders/Terrain. Select DiscardAll, Parallax and Wireframe. Go to Assets -> Build Shader Bundle and save these as ParallaxTerrain in GameData/ParallaxContinued/Shaders

![image](https://github.com/user-attachments/assets/ee2ecc39-d067-4401-ab98-5df58dfab804)

### Scatter shaders

Now browse to Assets/Shaders/Scatters/InstancingShaders. Select Barebones, Bubble, InstancedBiplanar and InstancedSolid. Build these as ParallaxScatters in GameData/ParallaxContinued/Shaders

![image](https://github.com/user-attachments/assets/a779e9f7-5710-4646-85cb-49d5608931d5)

### Scaled Shaders

Now browse to Assets/Shaders/Scaled. Select the 'Raymarched Shadows' folder and the shaders 'ParallaxScaled' and 'ParallaxScaledBaked'. Build these as ParallaxScaled in GameData/ParallaxContinued/Shaders

![image](https://github.com/user-attachments/assets/85267070-2745-4c8d-84ff-e7c3db07bd0d)

### Compute Shaders

Now browse to Assets/Shaders/Scatters. Select TerrainScatters. Build this as ParallaxCompute in GameData/ParallaxContinued/Shaders

![image](https://github.com/user-attachments/assets/2177d934-7d69-4922-9a0e-34317022cd52)

### Debug Shaders

Now browse to Assets/Shaders/Debug. Select everything except the Old Parallax folder. Build these as ParallaxDebug in GameData/ParallaxContinued/Shaders.
You might get an error with some shaders with this, it's safe to ignore - some of these debug shaders are old and need cleaning up.

![image](https://github.com/user-attachments/assets/b1166fc1-c6bf-4024-9402-00df982fbc0f)

## Verifying

Your GameData/ParallaxContinued/Shaders folder should look like this:
![image](https://github.com/user-attachments/assets/c64a262c-ba1c-41b6-89bd-5794b7174dba)

Your GameData/ParallaxContinued/Plugins folder should look like this:
![image](https://github.com/user-attachments/assets/b352e52f-3b5e-498b-99c1-268f50f73bac)

## End

You're done! Launch the game, set your terrain detail to High, restart, and everything should work.

And if you enjoy the mod, please consider donating to my **[Patreon](https://www.patreon.com/linx_)** to support further development!