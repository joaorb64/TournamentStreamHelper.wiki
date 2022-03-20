![thumb-2022-03-09-17-45-23](https://user-images.githubusercontent.com/1964201/157500269-ad9fb146-7f61-4087-876e-f1da71c45846.png)

*Example of thumbnail for The King of Fighters XV*

TournamentStreamHelper 4.0 comes with a script capable of automatically generating thumbnails for your various VODs using the information currently loaded into the software.

# Pre-requisites

The script itself currently is not part of the TournamentStreamHelper UI, and therefore requires you to do a few things before being able to be used:
1. Install Python 3 on your computer (Python 3.9 is recommended)
    - On Windows: [Click this link to access the Python 3.9.7 install page](https://www.python.org/downloads/release/python-397/)
    - On Ubuntu: Open a terminal and run the command `sudo apt install python3.9`
2. Navigate to the install directory of TournamentStreamHelper and open the `dependencies` folder
1. Install the script's dependencies
    - On Windows: Run the `install_requirements.bat` file
    - On Linux: Run the following command in a terminal based in the `dependencies` folder: `python -m pip install -r requirements.txt`
4. Install an asset pack in TounamentStreamHelper. We recommend downloading at least one `full` asset pack (Full art, renders, etc.) as this is the asset pack used by default by the thumbnail generator script

# Using the thumbnail generator script

Once the prerequisites are met, you can now run start using the thumbnail generator script. To do so, open TournamentStreamHelper, load an asset pack and input data for the two players' names and characters, as well as phase and round names, as shown below:

![Screenshot_677](https://user-images.githubusercontent.com/1964201/157496200-00a6e28f-50ce-4383-8937-cc062a24cdf4.png)

*Note: Teams are also supported by the script*

In order to generate a thumbnail from this data, you can then navigate to the install directory of TournamentStreamHelper and open the `scripts` folder, then follow the instructions below:
- On Windows: Run the `generate_thumbnail.bat` file
- On Linux: Run the following command in a terminal based in the `scripts` folder: `python3 ./generate_thumbnail.py`
Once you've done this, your thumbnail should be available in the `out/thumbnails` folder in both JPG and PNG formats.

Please note that the thumbnail generation script is capable of using eyesight data in order to position the assets in the thumbnail

# Customizing the generated thumbnail

**WARNING: Any change on the contents of the `scripts` folder may be overwritten when updating TournamentStreamHelper**

## Script options

You can change the behavior of the thumbnail generator by editing the following values present at the begining of the script:

| Variable | Type | Default value | Description |
| :------: | :------: | :------: | :------ |
| `display_phase` | `bool` | `True` | If set to `False`, the script will no longer display the current phase in the thumbnail |
| `use_team_names` | `bool` | `False` | If set to `True`, the script will forgo using player names for the thumbnail, instead opting for team names |
| `use_sponsors` | `bool` | `True` | If set to `False`, the script will no longer display the sponsor next to the player name (Ignored if `use_team_names` is set to `True` |
| `used_assets` | `str` | `full` | Type of assets used for the thumbnail (Eyesight data will be used to reposition the asset if available) |
| `foreground_path` | `str` | `./thumbnail_base/foreground.png` | Path to the image used as a foreground template (Should be a transparent PNG file) |
| `background_path` | `str` | `./thumbnail_base/background.png` | Path to the image used as a foreground template |
| `separator_color_code` | `tuple(int)` or `str` | `(127, 127, 127)` | Color of the separators used for team battles and multi-character games |
| `separator_width` | `int` | `5` | Width of the separators used for team battles and multi-character games |
| `main_icon_path` | `str` | `../assets/icons/icon.png` | Path to the tournament's logo or icon (Should be a transparent PNG file). This icon is displayed in the top middle of the thumbnail. |
| `side_icon_list` | `list(str)` | `["", ""]` | Path to additional icons to be displayed respectively on the top left and top right corners of the thumbnail (Should be transparent PNG files) |
| `font_list` | `list(str)` | `["../assets/font/OpenSans/OpenSans-Bold.ttf",` `"../assets/font/OpenSans/OpenSans-Semibold.ttf"]` | Path to fonts used by the script. The first value in the list refers to the font used for the player names, while the second refers to the font used for match text.  *Note: You can use either local fonts or direct URLs to remote fonts* |

## Editing the templates

Included with the TournamentStreamHelper are templates for the foreground and background elements of the thumbnail, as well as an horizontal separator and a vertical separator. While the PNG files are used by the script itself, feel free to use the PSD files as a base to get an idea of the position and size of the various elements of the thumbnail and create your own design.

Here are a few tips we can give you to help you with creating your own templates:
- We recommend using a 16/9 aspect ratio for both your foreground and background designs in order to match standard UI elements from various websites
- We recommend keeping the same aspect ratio for the foreground and the background
- The foreground, horizontal separator and vertical separator need to be transparent PNG files

# Thumbnail examples
![thumb-2022-03-09-10-56-50](https://user-images.githubusercontent.com/1964201/157500400-05c59545-4ee8-471c-abb5-41447a5e474e.png)

*Example of thumbnail for Doubles in Rivals of Aether*

![thumb-2022-03-09-17-51-11](https://user-images.githubusercontent.com/1964201/157501355-1dedb46f-d914-4ffc-b5a7-c903c93fe196.png)

*Example of thumbnail for a Crew Battle scenario in ARMS. Notice how the generator uses team names instead.*

![thumb-2022-03-14-22-05-03](https://user-images.githubusercontent.com/1964201/158268996-cbbdb0e4-c949-40c3-924c-bd91c341129a.png)
*Example of thumbnail for Tekken Tag Tournament 2, a team-based game with ratio systems*

![Ky-vs-Kliff-2022-03-20-22-45-07](https://user-images.githubusercontent.com/1964201/159189508-6956c9f9-c7b5-4fee-b8f4-84780afff8da.png)
*Example of thumbnail for Guilty Gear -STRIVE-, where we are using a different font and disabling phase display*