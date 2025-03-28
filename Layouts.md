# Included layouts

There are sample overlays located in the `/layout/` directory. In OBS, add a Browser element, select local file, then select one of the `.html` in the subdirectories.

- Make sure to set the window size to 1920x1080 for the overlay samples
- Make sure to set the browser element to hide when inactive and reload on scene change, or else you will get a quick flicker when the scene is changed, or the elements won't animate again on scene change

### Editing settings

You can find the global overlay settings in `/layout/settings.json`. Inside each layout directory, there can also be a local `settings.json`, which will override the global values.

|Key|Description|Example|
|---|---|---|
|assets|Maps settings to game codes, or `default` if the game config doesn't exist. For all the options, see [settings](https://github.com/joaorb64/TournamentStreamHelper/wiki/Layout-Javascript-editing#characterdisplayelement-settings-event)|`{"ssbu": { "asset_key": "mural_art" }}` will have it load the asset "mural_art" for the game Super Smash Bros Ultimate (ssbu)|
|automatic_theme|Sets the layout colors based on your `/layout/logo.png`||
|japanese_transcription|Settings related to Japanese transcription. For more information see [Kuroshiro](https://kuroshiro.org/).||

#### Debugging tips

- Always make sure the `settings.json` file is valid before trying to debug. You can do so in most IDEs, or using an online tool such as https://jsonformatter.curiousconcept.com/ or [DuckDuckGo's embedded validator](https://duckduckgo.com/?t=ffab&q=json+formatter)

### Theming

All overlays access the CSS variables in `/layout/main.css`. It defines things like font, border-radius, background colors, text color, player colors, etc. When theming, you might wanna start from this one. There are also some alternative themes commented out, so you can just uncomment them to apply these themes.

## Complete overlays 

Note: Not all overlays support doubles/teams or games where you select multiple characters.

### scoreboard

![Screenshot 2022-04-28 20-17-10](https://user-images.githubusercontent.com/7636440/167516975-d0ac35d8-fefa-4345-9f95-2ec23fdfa348.png)

<details><summary>Other examples for multiple games</summary>

![Screenshot 2022-04-28 20-13-03](https://user-images.githubusercontent.com/7636440/167516941-d232ff0c-f583-4fec-bb4c-8f43d65438ef.png)
![Screenshot 2022-04-28 20-17-26](https://user-images.githubusercontent.com/7636440/167516972-5b939029-9b85-470e-91c3-4fafd183c783.png)
![Screenshot 2022-04-28 20-13-38](https://user-images.githubusercontent.com/7636440/167516981-e5ffb835-d5e9-4303-ab1b-734311efcdb7.png)
![Screenshot 2022-04-28 20-13-21](https://user-images.githubusercontent.com/7636440/167516990-7e6fdfd1-1848-4f60-920e-54312d615884.png)


</details>

Straightforward scoreboard. Has different HTMLs with differences in the overall layout. You can edit the HTML files to remove icons you don't want displayed, such as country flag, online user avatar, etc.

### scoreboard_simple

![Screenshot 2022-04-28 20-13-51](https://user-images.githubusercontent.com/7636440/167517051-60e2ab4b-5c91-4469-b18b-36ba61c1149c.png)

<details><summary>More previews</summary>

![Screenshot 2022-04-28 20-31-15](https://user-images.githubusercontent.com/7636440/167517090-ff6aac2b-59ec-4b00-b8d6-07197ee2636a.png)


</details>

Designed for Smash Ultimate, also supports doubles.


### scoreboard_4by3

![Screenshot 2022-04-28 20-15-19](https://user-images.githubusercontent.com/7636440/167517151-ebe390c5-916e-4fda-9241-974a01b136ff.png)

Designed for 4:3 games, with elements on the sides. Has variations for adding player cameras instead of characters on the sides.

### versus_screen

![Screenshot 2022-04-28 20-22-22](https://user-images.githubusercontent.com/7636440/167524706-3222ba0d-1e0b-49a1-b28f-4d1efe9f643d.png)

Shows characters and player data on both sides.

Ideally used together with other widgets, such as `recent_sets`, `stage_strike`, `map` (add each one as a separate element in OBS and arrange them as you like)

### ruleset

![Screenshot 2022-04-28 20-20-35](https://user-images.githubusercontent.com/7636440/167524988-59e0e079-68d0-40c7-9c9b-a7928cb96922.png)

<details><summary>More previews</summary>

![Captura de tela de 2022-03-07 15-09-31](https://user-images.githubusercontent.com/7636440/157533061-78143327-2517-4a54-998a-58ebcf4cbb0d.png)

</details>

Shows the current ruleset configuration. Has a separate simpler HTML, intended for printing.

## Widgets
### stage_strike

![Screenshot 2022-03-07 15-44-49](https://user-images.githubusercontent.com/7636440/157533129-885d29f2-a926-49cf-ae27-c52b8ad2f2cf.png)

Shows the current stage strike state. You may have to either load a set with this data or open the stage strike app once for anything to show up. Experiment with different window sizes as the number of rows/columns will adapt to it (i.e. 2000x2000, 1000x1000, 500x500, ...).


### map

![Screenshot 2022-03-07 16-04-21](https://user-images.githubusercontent.com/7636440/157533158-06499eb0-c37d-411b-807a-9016bf25cb03.png)

Shows a map with each player's location and distance/estimated ping. The ping estimation is made using data from [wondernetwork](https://wondernetwork.com/) along with some distance to ping estimation formula I found on Reddit (lol). This is a very rough estimate, so take it easy.

### character_gallery

For multi-character games, this overlay will alternate between the player's selected characters. Can also be used on OBS to show character images centered on their eyes when the asset supports it.

### character_line

For multi-character games, this overlay will show the player's selected characters in a line, adapting to the browser element size. Can also be used on OBS to show character images centered on their eyes when the asset supports it.

## Acessing the layouts through the stage striking web server
*Recommended for Vmix users*

As of version 5.62, it is now possible to access the layouts through the stage striking web server using the followihg process:

1. Find the IP address and port of the stage strike app at the bottom of the "Ruleset" tab  
![Screenshot_1297](https://github.com/joaorb64/TournamentStreamHelper/assets/1964201/ae314f73-6746-4de8-98be-876b748e3c3d)
2. Find the relative path to the layout you want to use, e.g. `layout/scoreboard/ssbultimate.html`
3. The URL to your layout is `http://{ip}:{port}/{path}`. For instance: `http://192.168.1.100:5000/layout/scoreboard/ssbultimate.html`

## Using OBS directly (or integrating with your existing image-based layout)

![Screenshot_1110](https://user-images.githubusercontent.com/1964201/213875511-61cf509e-7dbc-46a2-8f43-2906768db0e6.png)

When you use the program, a directory `out` is created in the program's directory, containing the current program data. In OBS, when you create a `text` element, in its `properties`, there is an option to load the text from a text file. Redirect text elements to the text files and the images from `out` to have your overlay synced with the program's output.


### Tips

- In OBS you can select any element and use `Edit > Transform > Edit Transform (Ctrl+E)`. There you can set up the absolute position and size for your elements. There are alignment options and bounding box options so that when a player's name would overflow your layout the font gets smaller instead. Also works for images, where you can reserve a space, and the image will fit that space independent of image size or proportions

<details><summary>Example</summary>

![Screenshot_1001](https://user-images.githubusercontent.com/1964201/202926756-4e45c198-4ae3-4ce2-b9cd-ff270aaf2fdd.png)

</details>

- Furthermore, text sources themselves can have their own bounding boxes for text alignment. Those can be activated by checking the "Use Custom Text Extents" option in the text source's properties panel

<details><summary>Example</summary>

![Screenshot_1002](https://user-images.githubusercontent.com/1964201/202926911-51bb5a34-9d8d-4206-8cc9-c9bad8731329.png)

</details>

- We recommend not using OBS image sources in order to display character assets in your overlay. Instead, we recommend using one of the specialized widgets, e.g. `character_line` or `character_gallery`, in order to be able to use all of the features of the software. Those widgets can be customized by editing the properties in the associated `index.js` file