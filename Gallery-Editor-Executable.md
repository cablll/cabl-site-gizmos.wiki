if you want to use the Python script click below    
[[Filename Based Python script|Filename Based Python script]]

## Gallery Editor Executable
![image](https://github.com/user-attachments/assets/3f72df23-80ba-42b7-9768-9a1d635a6fa3)
  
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

Clicking the `Show` Drop down menu will let you select which files you display,
- all files 
- files with no name set
- files with no tags set
- files with no description set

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
> The Group name can have spaces, but the tags in it have to follow the same rules as the normal tag editor.  
>    !Group Names with spaces cannot be styled with css, Names with `_` instead of spaces will be able to be styled with css.!    
>
> You cannot have duplicate Group Names.   
> You cannot have duplicate Group Labels. 
> Tag presets are saved in the `FILES.json` that everyting else is saved in