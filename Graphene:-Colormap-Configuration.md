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
The preferred format for colormaps is the native xml description. The default [Jet colormap](https://github.com/mjchao/diirt/blob/5f822208e4ce9befdddb24c2455a8d6794b818a3/graphene/graphene/src/main/resources/org/diirt/graphene/JET.xml) provides further details.



