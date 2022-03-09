# Included layouts

There are sample overlays located in the `/layout/` directory. In OBS, add a Browser element, select local file, then select one of the `.html` in the subdirectories.

- Make sure to set the window size to 1920x1080 for the overlay samples
- Make sure to set the browser element to hide when inactive and reload on scene change, or else you will get a quick flicker when the scene is changed, or the elements won't animate again on scene change

## Complete overlays 

Note: Not all overlays support doubles/teams or games where you select multiple characters.

### scoreboard

<details><summary>SSBU</summary>

![Screenshot 2022-03-09 16-59-57](https://user-images.githubusercontent.com/7636440/157530914-dcbb1232-a946-45ed-94b2-cef8992f56d7.png)

</details>

<details><summary>SFV</summary>

![Screenshot 2022-03-09 17-03-59](https://user-images.githubusercontent.com/7636440/157530950-516242e4-3ea3-4077-9683-bd288b977a52.png)

</details>

<details><summary>KOF XV</summary>

![Screenshot 2022-03-09 17-04-15](https://user-images.githubusercontent.com/7636440/157530966-f2e6ca69-ec81-4142-b4d8-d989173ae48d.png)

</details>

Straightforward scoreboard. Has different HTMLs with differences in the overall layout. You can edit the HTML files to remove icons you don't want displayed, such as country flag, online user avatar, etc.

### scoreboard_simple

Designed for Smash Ultimate, also supports doubles.

<details><summary>Singles</summary>

![Screenshot 2022-03-09 17-05-03](https://user-images.githubusercontent.com/7636440/157532482-7b9a37fb-556a-4d2a-b557-e4377d77b80c.png)

</details>

<details><summary>Doubles</summary>

![Screenshot 2022-03-09 17-04-47](https://user-images.githubusercontent.com/7636440/157532461-c0b8f6ed-48c3-4259-9211-10e91ced0656.png)

</details>

### scoreboard_4by3

Designed for 4:3 games, with elements on the sides. You can replace the background image with your own to quickly customize it.

<details><summary>Example</summary>

![Screenshot 2022-03-09 17-00-49](https://user-images.githubusercontent.com/7636440/157532610-68275dd1-7ca2-49d6-ac19-0a9809d80372.png)

</details>

### versus_screen_data

Gets recent sets between players from SmashGG for the currently selected game, and also has a map display. The js can be edited to use different assets, and you can also change the HTML to use the default map widget on the iframe, which contains distance and estimated ping between players. You can replace the background image with your own to quickly customize it.

<details><summary>Example</summary>

![Screenshot 2022-03-09 16-59-28](https://user-images.githubusercontent.com/7636440/157532758-256bbe15-060c-4816-96ac-fac5cf0c57e3.png)

</details>

### versus_screen_square

The js can be edited to use different assets. You can replace the background image with your own to quickly customize it.

<details><summary>Example 1 - Smash Ultimate mural arts</summary>

![Screenshot 2022-03-09 17-11-34](https://user-images.githubusercontent.com/7636440/157532848-830e1650-1151-4a3a-ab25-033029d851a7.png)

</details>

<details><summary>Example 2 - Smash Ultimate webms</summary>

![Screenshot 2022-03-09 17-11-14](https://user-images.githubusercontent.com/7636440/157532920-417b3af5-5b2e-4879-a7d8-88a372f9374a.png)

</details>

<details><summary>Example 3 - multiple characters</summary>

![Screenshot 2022-03-09 17-13-11](https://user-images.githubusercontent.com/7636440/157532979-71146321-695a-4ca5-b9c7-dd0dc456a2d0.png)

</details>

### ruleset

This overlay was mostly intended for printing, but you can just screenshot it or even edit the HTML/CSS to use it as a ruleset image generator of sorts.

<details><summary>Example</summary>

![Captura de tela de 2022-03-07 15-09-31](https://user-images.githubusercontent.com/7636440/157533061-78143327-2517-4a54-998a-58ebcf4cbb0d.png)

</details>

## Widgets
### stage_strike

Shows the current stage strike state. You may have to either load a set with this data or open the stage strike app for anything to show up. Experiment with different window sizes as the number of rows/columns will adapt to it (i.e. 2000x2000, 1000x1000, 500x500, ...).

<details><summary>Example</summary>

![Screenshot 2022-03-07 15-44-49](https://user-images.githubusercontent.com/7636440/157533129-885d29f2-a926-49cf-ae27-c52b8ad2f2cf.png)

</details>

### map

Shows a map with each player's location and distance/estimated ping. The ping estimation is made using data from [wondernetwork](https://wondernetwork.com/) along with some distance to ping estimation formula I found on Reddit (lol). This is a very rough estimate, so take it easy.

<details><summary>Example</summary>

![Screenshot 2022-03-07 16-04-21](https://user-images.githubusercontent.com/7636440/157533158-06499eb0-c37d-411b-807a-9016bf25cb03.png)

</details>

### character_gallery

For multi-character games, this overlay will alternate between the player's selected characters.

### character_line

For multi-character games, this overlay will show the player's selected characters in a line, adapting to the browser element size.

## Using OBS directly (or integrating with your existing layout)

When you use the program, a directory `out` is created in the program's directory, containing the current program data. In OBS, when you create a `text` element, in its `properties`, there is an option to load the text from a text file. Redirect text elements to the text files and the images from `out` to have your overlay synced with the program's output.

### Tips

- In OBS you can select any element and use `Edit > Transform > Edit Transform (Ctrl+E)`. There you can set up the absolute position and size for your elements. There are alignment options and bounding box options so that when a player's name would overflow your layout the font gets smaller instead. Also works for images, where you can reserve a space, and the image will fit that space independent of image size or proportions