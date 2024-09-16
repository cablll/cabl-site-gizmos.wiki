# About   
This repo is a way to host a image board style page on your site!  
### Includes 
- tagging system   
- tagging groups
- tag auto-propagation on the navigation bar 
- 2 ways to set up the File that the page reads to display all the images.
  - json editor that was built in godot
  - Filename based json file builder using a python script

[[Gallery Editor Executable|Gallery Editor Executable]]


# Json File generation
## Gallery Editor Executable
![image](https://github.com/user-attachments/assets/33f323a3-a620-4c4c-a646-683c17abaeda)
  
Probably the easiest way to generate the json file, 
1) Run `GalleryEditor.exe` and click the `Select Directory` button  
2) navigate to the folder that contains the files that you want to put on the page.
3) once the images have prorogated the left side of the program click on one to open its details in the right panel.
> If you notice that one of the blocks on the left don't have an image preview, that's just because godot couldn't import the file, But it still "indexed" it so don't worry, click on the square with no preview and click the `OPEN FILE` button to open the file using your compouters default file viewer  
4) Use the text boxes to edit any part of the files information  
> Tags should be separated by commas `,` with no spaces.  
> You signify tags are part of groups by adding their group label in front of the tag   
> `[groupLabel]-[Tag]`   
dashes should only be used to set tag groups, use `_` to separate words in tags
5) once You are satisfied with your changes click Save an you should be done setting up the directory.

### Setting up Tag Presets and Tag Groups
click the `Settings` button in the top right of the window.
![image](https://github.com/user-attachments/assets/2dee995f-c1bf-4a3f-ab16-0184c8a9e6d4)

#### Tag Presets
Tag presets have to be formatted as such: 
`[Preset Name]:[Tags][Newline]`  
Example:
`[Preset Name]:tag1,tag2,tag3[Newline]`   
`[Preset Name2]:tag1,tag4,m-tag5`   
> The preset name can have spaces, but the tags in it have to follow the same rules as the normal tag editor.  
> You cannot have duplicate tag names.   
> Tag presets are saved in the `FILES.json` that everyting else is saved in

#### Tag Groups   
Tag groups are to formatted as such:   
`[Group Name]:[Group Label]`   
Example:   
`Character:c`   
`Meta:m`   
> The preset name can have spaces, but the tags in it have to follow the same rules as the normal tag editor.  
> You cannot have duplicate Group Names.   
> You cannot have duplicate Group Labels. 
> Tag presets are saved in the `FILES.json` that everyting else is saved in



***


## Filename Based Python script
I Found it easier to put SettingUpGalleries.py in the base directory of the site so inputting the filepath is easier.  
   
open SettingUpGalleries.py and add the path relative from SettingUpGalleries.py to the directory that you want to display as a gallery, to the dirs Array on line 35.   
![image](https://github.com/user-attachments/assets/796c832a-25e6-449c-8d30-cb615af70120)   
If you do not want a file to be added to the list simply rename the file to have a X_ or x_ infront of it

### File Name format
if you use the python scrypt instead of the editor the files in your directory have to be named a certain way   
for [specifics look at the top of the file itself](https://github.com/cablll/Simple-Html-Image-Gallery/blob/main/Complex/SetingUpGalleries.py)   
the file has to be formated Like this or else the scrypt will not index it:   
"\`[FileName]\`[tags]\`[description].png\`"  (the delimiters are the key when you hold shift and press `~`)   

> Tags should be separated by commas `,` with no spaces.  
> You signify tags are part of groups by adding their group label in front of the tag   
> `[groupLabel]-[Tag]` 

#### Edit Tag Groups   
Edit the `tagGroups` dictionary variable on line 42,  
with the format : `"[Group Name]":"[Group Label]"`   
![image](https://github.com/user-attachments/assets/83ace034-b0fb-4dd2-8b93-6d760ec88f43)
