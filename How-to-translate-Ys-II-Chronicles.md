# What you need before starting
To translate the game you need:
- The game (Ys II Chronicles)
- [This set of tools: YCTT](https://github.com/TwnKey/YCTT/releases/download/v1.0/YCTT.v1.0.zip)
- [OpenOffice Calc](https://www.openoffice.org/download/index.html)
# Generalities
Most of the game files are contained within `Ys II/release/data_ys2.na`.
You need "ysext" to extract it (see inside YCTT). The archive contains a modified version of ysext written by Luigi Auriemma for Ys I/II/Origin.
The script (scenario, NPC names, etc) is contained in `Ys II/release/ys2_libre.ys2` and is extractable/reinsertable using "YsIIScenaTool".
The font used by the game is located at `data_ys2.na/INIT/FONT_16.SKI`. "YsIFontConverter" is used to convert a .ttf file (TrueType font file) into FONT_16.SKI (or any .SKI file).
Finally, I provide a "as generic as possible" dll file called `dinput8.dll` that is used to translate as many strings in the game code as possible (for example, the "NEW GAME" that appears on the title screen)

# Unpacking the .na/.ni archives using ysext
This is done very simply. Navigate inside the YCTT "bin" folder. In bin/ysext, you have this:
<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/c4748d9a-cdb4-42d5-ac66-d08b42d8c277" width="500" height=auto>
</p>
Create a "data" folder, and run "1 - extract_files.bat". It is possible that you need to change the location of "data_ys2.na" specified in the .bat file, if so, edit the file using notepad.

<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/58d1a5b5-d1a9-433d-bf79-c418000b8c8d" width="400" height=auto>
</p>

# Changing the font
Now you have access to the font file `data/INIT/FONT_16.SKI`. Find it and copy it inside "bin/YsFontConverter". In this folder, you also have `config_font.ini` which is used to change the size of the font, the name of the font, as well as adding new characters to the font. To add new characters, add them at the end of this file.

<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/919b782e-a40d-45b9-a880-ddb572f7069b" width="400" height=auto>
</p>

You also have another .ini file called `characters_kept.ini`. It looks similar but lists the characters that you **absolutely** want to keep in the original font of the game, for example, special characters that are not in your .ttf file.

<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/f8422595-7893-4403-ba46-9f5509c43675" width="400" height=auto>
</p>

Now, to generate a new font, place your .ttf file inside the `fonts` folder, fill config_font.ini, then drag your FONT_16.SKI onto `YsIFontConverter.exe` 
<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/8559bbd3-e875-4cc1-b8fd-fe7a28c1f91d" width="400" height=auto>
</p>
After some time, it should generate two files inside the `outputs` folder: 
<p align="center">
  <img src="https://github.com/TwnKey/YCTT/assets/69110695/c112d4dd-f452-4c8d-95b1-5134bf7d3a10" width="600" height=auto>
</p>
First, `FONT_16.SKI` is, unsurprisingly, the new font that needs to be put inside the data_ys2.na archive, in its original place at INIT/FONT_16.SKI. 
`text.ini`contains the mapping between your new character's unicode and their new custom encoding (shift-jis). It is an extremely important file. You will need to copy it to two different places: in `bin/YsIIScenaTool/` and in `ExeTranslateDLL/translation/`. The first folder so that the script is correctly encoded according to the new font, and the second one so that the DLL that translates the strings inside the game code knows the new encoding as well.

Please take care of these file transfers before doing anything else.
