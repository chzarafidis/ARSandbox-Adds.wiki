Χρήσιμο:
https://github-wiki-see.page/m/maphew/SARndbox/wiki/SARndbox-Command-Line-Options

***

Οδηγίες για αλλαγή του color map file
Create an alternate color map file. Find “HeightColorMap.cpt” and copy it, in the same folder, to “HeightColorMap-lava.cpt”. 

The four columns in cpt files are (left to right): elevation, red, green, and blue. 

Edit “HeightColorMap-lava.cpt” to swap the red and blue values for all elevations below sea level. 
For example, the first line (“-40.0 0 0 80”) becomes “-40.0 80 0 0”.

$echo "**colorMap** HeightColorMap-lava.cpt" > SARndbox.fifo 
to change to the lava color map. 

$echo "**colorMap** HeightColorMap.cpt" > SARndbox.fifo 
to change to the default color map.

$echo "colorMap <color map file>" > SARndbox.fifo 
to the “switch” scripts to match the color map to the texture.


