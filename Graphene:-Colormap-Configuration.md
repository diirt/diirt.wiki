Colormaps are used to convert numeric value to a color within a graph. Graphene allows to customize the colormaps available throught the DIIRT_HOME/graphene/colormaps directory. Each file in that directory is read, loaded as a color map and made it available to the framework.

# Default Colormaps 
If the directory is not present, one is created and pre-populated with a few widely used default color maps (e.g. "JET", "GRAY", "HOT", "HSV", ..). "JET" is the default used in all graphs.

# Customized Colormaps 
The default files can also serve as examples. Additional colormaps can be created just by copying one of the default files and modifying the content.

Graphene supports two colormap file formats. 

## .cmap
The first file type is a `.cmap` file, which contains a list of comma separated RGB values. One can generate this file through Matlab. The following picture shows a list of supported colormaps by Matlab.
![matlab colormap](http://matlab.izmiran.ru/help/techdoc/ref/colormap.gif)
 
The matlab code for generating and exporting the colormap file is as follows:

        colormap(_colormap name_);
        cmap=round(colormap*255);
        dlmwrite('_filename_.cmap',cmap); 

For example, to export the summer colormap: 

        colormap(summer);
        cmap=round(colormap*255);
        dlmwrite('summer.cmap',cmap); 

Also, matlab allows one to customize the colormap before exporting them through the matlab `colormapeditor`. A more detailed instructions can be found here: http://www.mathworks.com/help/matlab/ref/colormapeditor.html.

While this format provides compatibility with other tools, it does not provide all options. The color used for NaN values cannot be specified and fixed to black. The value associated to a color is always relative to the range specified in the graph. To have greater customization or precision, the .xml format is recommended.

## .xml
The preferred format for colormaps is the native xml description. The default JET colormap (TODO: link after merge) provides further details. TODO: move much of the description in the JET.xml.

Another file type supported allows more customization is a `.xml` file, which contains information about the colormap such as whether it is using absolute or relative scale, and a list of positions and their color value, way in which it will be specified will be discussed more below. If a relative scale is used, then the _value_ field in <position> _value_ </position> can only contains decimal values ranging from 0.0 to 1.0. If an absolute scale is chosen, then the value can be any number. However, the position value can only be in increasing order. Below is a valid `.xml` colormap file that uses relative scale: 

    <?xml version='1.0' encoding='UTF-8'?>
    <colormap position="relative" colorNaN="#000000">
        <color position="0.0" value="orange"/>
        <color position="0.25" value="rgb(255,102,136)"/>
        <color position="0.50" value="rgb(100%,50%,50%)"/>
        <color position="0.75" value="#f68"/>
        <color position="1.0" value="hsl(240,100%,100%)"/>
    </colormap>

There are many ways to represent a color in the .xml file format. To summarize it supports the following formats:

1. Any standard HTML color name  (which can be found at http://www.w3schools.com/html/html_colornames.asp)
           ` example:blue,orange,aliceblue,aqua,etc`

2. An HTML long or short format hex string with an optional hex alpha channel.Hexadecimal values may be    preceded by either "0x" or "#" and can either be 2 digits in the range 00 to 0xFF or a single digit in the range 0 to F.
          ` example:0xff668840,#f68`

3. An rgb(r,g,b) or rgba(r,g,b,a) format string. Each of the r, g, or b values can be an integer from 0 to 255 or a floating point percentage value from 0.0 to 100.0 followed by the percent (%) character. The alpha component, if present, is a floating point value from 0.0 to 1.0. 
      ` example: rgb(255,102,136), rgb(100%,50%,50%) `

4. An hsl(h,s,l) or hsla(h,s,l,a) format string. The h value is a floating point number from 0.0 to 360.0 representing the hue angle on a color wheel in degrees with 0.0 or 360.0 representing red, 120.0 representing green, and 240.0 representing blue. The s value is the saturation of the desired color represented as a floating point percentage from gray (0.0) to the fully saturated color (100.0) and the l value is the desired lightness or brightness of the desired color represented as a floating point percentage from black (0.0) to the full brightness of the color (100.0). The alpha component, if present, is a floating point value from 0.0 to 1.0. Spaces are allowed before or after the numbers and between the percentage number and its percent sign (%).
          `example: hsl(240,100%,100%), hsla(120,0%,0%,0.25)`
