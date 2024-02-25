# How to reduce the build size of your map
*Credit: linus1005*

## 1. **Don't export with Assets**

This is the easiest step of them all and literally takes you 2 seconds. There isn't a reason to not do it. Before you export with the modtool, untick Assets, and only export with scenes and scripts. This can save more than 50%!

![image](https://github.com/nohumanman/descenders-modkit/assets/66914478/63a4f422-14a8-454a-bcb8-bc6051597d7d)




## 2. Use Crunch compression

You can use this on all of your Textures, it will compress your Texture without having a big impact on the Visuals/Performance, but with the benefit of reducing the File size by a lot (For example: Instead of 1,3MB your Texture will now be 400KB). To apply this setting, click on a texture, go to the Inspector, go the bottom and you will find `Use Crunch Compression`, tick the box and click Apply! Now do this with all of your textures.

**Remember**: The skybox can be compressed too!

![image](https://github.com/nohumanman/descenders-modkit/assets/66914478/cb74a128-780d-4f5a-8c20-7a9ff6a22570)

## 3. Lower Texture Resolution

Assets often come with 4k Textures, but usually that is way to much. The only time I would use this is when the Player directly rides over it, but even then a lower Resolution wouldnt make a big difference. To lower it, change the Resolution in the Max Size setting of the Texture. Make it as low as possible, without making the visuals worse. If you have textures that are covered with grass or are far away, e.g. Background Mountains, you can lower it even more. Now do this with every single Texture.

**Trade Tip**: Most of the Textures in the Community Package are 2k, but the max size is set to 512x512 by default.

## 4. Experiment with Normal, Height, Occlusion and Emissionmaps

You can add these Textures to materials to add details, but often you dont need them, or you can lower the Resolution of Occlusion and Heightmap without having a loss in Details.

## 5. Re-use Textures

Re-using textures means you export less textures, and so have a smaller map.

## 6. Turn on Mesh Compression on imports

Turning on mesh compression has a marginal improvement on overall map size, so turn it on.

![image](https://github.com/nohumanman/descenders-modkit/assets/66914478/a064207a-1fbf-4ec2-a24e-33ad4f78d7b1)


*Credit to linus1005 for compiling this information*
