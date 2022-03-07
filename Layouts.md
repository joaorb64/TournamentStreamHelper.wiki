# Included layouts

There are sample overlays located in the `/layout/` directory. In OBS, add a Browser element, select local file, then select one of the `.html` in the subdirectories.

- Make sure to set the window size to 1920x1080 for the overlay samples
- Make sure to set the browser element to hide when inactive and reload on scene change, or else you will get a quick flicker when the scene is changed, or the elements won't animate again on scene change

## Complete overlays 

Note: Not all overlays support doubles/teams or games where you select multiple characters.

### scoreboard

Straightforward scoreboard. Has different HTMLs with differences in the overall layout. You can edit the HTML files to remove icons you don't want displayed, such as country flag, online user avatar, etc.

### scoreboard_simple

Designed for Smash Ultimate, also supports doubles.

### scoreboard_4by3

Designed for 4:3 games, with elements on the sides. You can replace the background image with your own to quickly customize it.

### versus_screen_data

Gets recent sets between players from SmashGG for the currently selected game, and also has a map display. The js can be edited to use different assets, and you can also change the HTML to use the default map widget on the iframe, which contains distance and estimated ping between players. You can replace the background image with your own to quickly customize it.

### versus_screen_square

The js can be edited to use different assets. You can replace the background image with your own to quickly customize it.

### ruleset

This overlay was mostly intended for printing, but you can just screenshot it or even edit the HTML/CSS to use it as a ruleset image generator of sorts.

## Widgets
### stage_strike

Shows the current stage strike state. You may have to either load a set with this data or open the stage strike app for anything to show up. Experiment with different window sizes as the number of rows/columns will adapt to it (i.e. 2000x2000, 1000x1000, 500x500, ...).

### map

Shows a map with each player's location and distance/estimated ping. The ping estimation is made using data from [wondernetwork](https://wondernetwork.com/) along with some distance to ping estimation formula I found on Reddit (lol). This is a very rough estimate, so take it easy.

### character_gallery

For multi-character games, this overlay will alternate between the player's selected characters.

### character_line

For multi-character games, this overlay will show the player's selected characters in a line, adapting to the browser element size.

## Using OBS directly (or integrating with your existing layout)

When you use the program, a directory `out` is created in the program's directory, containing the current program data. In OBS, when you create a `text` element, in its `properties`, there is an option to load the text from a text file. Redirect text elements to the text files and the images from `out` to have your overlay synced with the program's output.

### Tips

- In OBS you can select any element and use `Edit > Transform > Edit Transform (Ctrl+E)`. There you can set up the absolute position and size for your elements. There are alignment options and bounding box options so that when a player's name would overflow your layout the font gets smaller instead. Also works for images, where you can reserve a space, and the image will fit that space independent of image size or proportions