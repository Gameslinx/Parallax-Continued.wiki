# Module Manager Best Practices
Parallax doesn't use one file with root configs that itself adds the stock planets to via @ParallaxScatters unlike some mods, and this is deliberate to make sure that you're able to export scatters from the GUI directly to the config file!

## Things to Avoid

### 1. Adding to ParallaxScatters node directly
This is example number 1 because it's a common pitfall you should absolutely NOT fall into. This is an incorrect example of an attempt to patch in a new planet.
```
@ParallaxScatters:FOR[MyCustomPatch]
{
    Body
    {
        name = MyNewPlanet
        configVersion = 2
        Scatter
        {
           ...
        }
    }
}
```
If this patch is used alongside the stock parallax configs, this actually adds the planet 16 times.

This doesn't work because remember, the stock planet configs have 16 cfg files that all begin with the ParallaxScatters root node, then the planet. When you attempt to patch `ParallaxScatters` using `@ParallaxScatters` you are telling ModuleManager to **iterate all ParallaxScatters node** - there is not just one.

If you need to add a body, do not use `@ParallaxScatters`, just use `ParallaxScatters`

## Useful MM Patches

### 1. Remove some scatters from Eve

Here is a non-exhaustive list of useful patches that I'll add over time as the need arises.
You might recognise this from the Lifeless Eve patch which removes all flora and bubble scatters from Eve.

```
@ParallaxScatters:FOR[LifelessEvePatch]     // First target all ParallaxScatters nodes - LifelessEvePatch identifier allows other mods to target this patch
{
    @Body:HAS[#name[Eve]]                   // Find the body named 'Eve' and remove some Scatters, and the SharedScatter that parents from Flora
    {
        !Scatter[Flora] {}
        !Scatter[Leaves] {}
        !Scatter[GrassBubbles] {}
        !Scatter[LargeFlora] {}
        !Scatter[Bubbles] {}
        !Scatter[HugeBubble] {}
        !Scatter[SubBubbles] {}
        !Scatter[TallBubbles] {}
        !Scatter[BigBubble] {}

        !SharedScatter[FloraTop] {}
    }
}
```

