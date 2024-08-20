![](https://i.imgur.com/IYUETgS.png)

# Terrain Textures

This is the fabled texture guide which has been highly requested for years. This page will walk you through the texture formats, what they do, and their best practices.

## Workflow

Parallax uses PBR (Physically Based Rendering) textures for its high quality terrain. PBR has two workflows, "Metallic Roughness" and "Specular Glossiness". **Parallax uses the Specular Glossiness workflow**. If you are authoring textures using industry software such as Quixel or Substance, make sure you set your workflow accordingly. This means you can use **most** maps without converting them.

Being in the wonderful world of real time rendering, Parallax doesn't use every PBR texture. These are the relevant PBR textures used by the shader:
* Albedo
* Glossiness
* Displacement
* Normal
* Emission (coloured texture not supported, emission is intensity only)

## Texture Setup

You next need to assemble your textures into a format that parallax understands. The channel setup (that is, what the Red, Green, Blue and Alpha channels are used for) is detailed below.

| Parallax Texture Name  | R Channel | G Channel | B Channel | A Channel | Texture Format | Mipmaps? | Remarks |
| ------------- | ------------| --------- | --------- | --------- | ------- | ----- | -------- |
| _MainTex      | Albedo Red  | Albedo Green | Albedo Blue | Glossiness | DXT5 | Yes |  |
| _BumpMap      | Normal X (Red)  | Normal Y (Green) | Normal Z (Blue) | Emission | DXT5NM or DXT5 | Yes | If using emission, you MUST save as DXT5 |
| _DisplacementMap | Low Displacement | Mid Displacement | High Displacement | Steep Displacement | DXT5 | Yes | |
| _Influence Map | Low Influence | Mid Influence | High Influence | Steep Influence | DXT5 | Yes | See below for more information on the Influence Map |
