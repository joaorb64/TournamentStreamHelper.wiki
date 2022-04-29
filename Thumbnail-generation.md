![Dr  Doom-vs-Deadpool-2022-04-02-12-44-35](https://user-images.githubusercontent.com/1964201/161384387-b2916c0e-6fe0-4405-9659-800e4784613c.png)

*Example of thumbnail for Ultimate Marvel VS Capcom 3*

TournamentStreamHelper 4.3 and later versions come with an option to generate thumbnails for your various VODs using the information currently loaded into the software.

# Using the thumbnail generator

Using the thumbnail generator is very straightforward. To do so, open TournamentStreamHelper, load a game and input data for the two players' names and characters, as well as phase and round names, as shown below:

![Screenshot_697](https://user-images.githubusercontent.com/1964201/161384398-ab80e963-9139-400f-a4f2-597f66345abe.png)

*Note: Teams are also supported by the generator*

Once this is done, you just need to click the ![Screenshot_699](https://user-images.githubusercontent.com/1964201/161384478-ce901d92-fa36-4067-9fb6-0701711ef76e.png) button which is displayed at the top right of the scoreboard tab. After a short wait, your thumbnail should be available in the `out/thumbnails` folder in both JPG and PNG formats.

Please note that the thumbnail generation feature is capable of using eyesight data in order to position the assets in the thumbnail

# Customizing the generated thumbnail

## Thumbnail Settings tab

The thumbnail generator can be customized in various ways using the options in the Thumbnail Settings tab. This tab will also allow you to preview your changes

![Screenshot_712](https://user-images.githubusercontent.com/1964201/162973680-70dd0fd3-e4da-4c59-87ee-bf8fb73ce90b.png)

### Image

| Setting name | Description |
| :--: | :-- |
| Foreground | Select a foreground template (Should be a PNG file) |
| Background | Select a background image (Should be a PNG or JPG file) |

*NB: Foreground and Background templates are available as PSD files in [`assets/thumbnail_base`](https://github.com/joaorb64/TournamentStreamHelper/tree/main/assets/thumbnail_base), feel free to use those to get started*

### Custom Icon

| Setting name | Description |
| :--: | :-- |
| Main | Select an icon to display at the top middle of the thumbnail (Should be a PNG file) |
| Top left | Select an icon to display at the top left of the thumbnail (Should be a PNG file) |
| Top right | Select an icon to display at the top left of the thumbnail (Should be a PNG file) |

### Separators

| Setting name | Description |
| :--: | :-- |
| Width | Sets the width of the separators used for team/multi-character scenarios |
| Color | Sets the color of the separators used for team/multi-character scenarios |

### Display

| Setting name | Description |
| :--: | :-- |
| Phase name? | If enabled, the phase name will be displayed in the bottom middle section of the thumbnail |
| Team names? | If enabled, the thumbnails will display team names instead of character names |
| Sponsors? | If enabled, the player names will be accompanied by their respective sponsors (Ignored if "Team names?" is on) |
| Flip P1 assets? | If enabled, the character assets for the Player 1 side will be flipped horizontally |
| Flip P2 assets? | If enabled, the character assets for the Player 2 side will be flipped horizontally |
| Zoom | Sets the level of zoom to be used for the assets (This setting is game-dependent) |

### Fonts

| Setting name | Description |
| :--: | :-- |
| Tag font | Sets the font for player tags |
| Phase font | Sets the font for phase/match display in the bottom middle section of the thumbnail |
| *Font name* | *Sets the font* |
| *Font type* | *Sets which variant of the font should be used* |
| *Font color* | *Sets the text color* |
| *Font outline* | *Enables/Disables the outline and sets its color* |

### Asset Pack

| Setting name | Description |
| :--: | :-- |
| Asset Pack | Sets the asset pack to be used for the thumbnails (This setting is game-dependent) |

### UI options

| Setting name | Description |
| :--: | :-- |
| Open File Explorer after generation? | If enabled, the software will open the `out/thumbnails` folder in your File Explorer after generating a thumbnail. If disabled, a simple message window notifying the user is opened instead. |

### Other

| Setting name | Description |
| :--: | :-- |
| Reset to defaults | Resets all of the thumbnail generator settings back to default |
| Update preview | Updates the thumbnail preview manually using the data provided in the scoreboard tab |

## Editing the templates

Included with the TournamentStreamHelper are templates for the foreground and background elements of the thumbnail. While the PNG files are used by the software itself, feel free to use the PSD files as a base to get an idea of the position and size of the various elements of the thumbnail and create your own design.

Here are a few tips we can give you to help you with creating your own templates:
- We recommend using a 16/9 aspect ratio for both your foreground and background designs in order to match standard UI elements from various websites
- We recommend keeping the same aspect ratio for the foreground and the background
- The foreground needs to be a transparent PNG file.

# Thumbnail examples
![thumb-2022-03-09-10-56-50](https://user-images.githubusercontent.com/1964201/157500400-05c59545-4ee8-471c-abb5-41447a5e474e.png)

*Example of thumbnail for Doubles in Rivals of Aether*

![thumb-2022-03-09-17-51-11](https://user-images.githubusercontent.com/1964201/157501355-1dedb46f-d914-4ffc-b5a7-c903c93fe196.png)

*Example of thumbnail for a Crew Battle scenario in ARMS. Notice how the generator uses team names instead.*

![thumb-2022-03-14-22-05-03](https://user-images.githubusercontent.com/1964201/158268996-cbbdb0e4-c949-40c3-924c-bd91c341129a.png)
*Example of thumbnail for Tekken Tag Tournament 2, a team-based game with ratio systems*

![Ky-vs-Kliff-2022-03-20-22-45-07](https://user-images.githubusercontent.com/1964201/159189508-6956c9f9-c7b5-4fee-b8f4-84780afff8da.png)
*Example of thumbnail for Guilty Gear -STRIVE-, where we are using a different font and disabling phase display*