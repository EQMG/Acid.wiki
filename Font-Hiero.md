Fonts in Flounder use a signed distance field texture along with a Angle Code descriptor file. These files can be generated though a tool developed by libgdx called [Hiero](https://libgdx.badlogicgames.com/tools.html).

![](https://i.imgur.com/FGRSU9q.png)

# Steps
* Download [Hiero](https://libgdx.badlogicgames.com/tools.html)
* Choose a font, and change rendering to Java
* Change the text format to ASCII
* Under the font panel set the size to 34, or when the text fits on one page
* Change the padding values to 8
* Remove the color effect and add a distance field with a scale of 15 and spread of 10.0
* Save BMFont