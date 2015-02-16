# Built-in Colormaps 
When constructing an intensity graph, Graphene supports a default sets of colormap--"JET", "GRAY","BONE","HOT" and "HSV." Theses are the more commonly seen colormaps and can be used when a customized colormap is not needed. Note that when a colormap is not specified. The default colormap is "JET".

# Customized Colormaps 
Additionally, Graphene supports imported colormap files.There are two types of colormap files that Graphene recognizes. 
## .cmap
The first file type is a `.cmap` file, which contains a list of comma separated RGB values. One can generate this file through Matlab. Picture below shows a list of supported colormap.  
![matlab colormap](http://matlab.izmiran.ru/help/techdoc/ref/colormap.gif)

The matlab code for generating and exporting the colormap file is as followed: 

        colormap(_colormap name_);
        cmap=round(colormap*255);
        dlmwrite('_filename_.cmap',cmap); 

For example, to export the summer colormap: 

        colormap(summer);
        cmap=round(colormap*255);
        dlmwrite('summer.cmap',cmap); 

Also, matlab allows one to customize the colormap before exporting them through the matlab `colormapeditor`. A more detailed instructions can be found here: http://www.mathworks.com/help/matlab/ref/colormapeditor.html. 

## .xml
The second file type supported is a `.xml` file, which contains information about the colormap such as whether it is using absolute or relative scale, and a list of positions and their corresponding RGB value. 

    <colormap positionType="_relative/absolute_"> 
        <color>
          <position> _value_ </position>
          <R> _value_ </R>
          <G>_value_ </G> 
          <B>_value_ </B> 
        </color>
    </colormap> 
If a relative scale is used, then the _value_ field in <position> _value_ </position> can only contains decimal values ranging from 0.0 to 1.0. If an absolute scale is chosen, then the value can be any number. However, the position value can only be in increasing order. Below is a valid `.xml` colormap file that uses relative scale: 

    <colormap position="relative" colorNaN="#000000">
	    <color position="0.0" value="#450000">
	    <color position="0.1" value="rgb(94,0,0)">
	    <color position="0.2" value="#400">

	    <color>
		   <position>0.25</position>
		   <R>195</R>
		   <G>9</G>
		   <B>9</B>
	    </color>

	    <color>
		   <position>0.5</position>
		   <R>201</R>
		   <G>201</G>
		   <B>242</B>
	   </color>

	    <color>
	   	   <position>0.75</position>
		   <R>13</R>
		   <G>13</G>
		   <B>198</B>
	    </color>

	    <color>
		   <position>1.0</position>
		   <R>0</R>
		   <G>0</G>
		   <B>95</B>
	    </color>
    </colormap>

