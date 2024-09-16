if u want to use the Gallery Editor Executable click below   
[[Gallery Editor Executable|Gallery Editor Executable]]  

# Filename Based Python script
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
> The Group name can have spaces, but the tags in it have to follow the same rules as the normal tag editor.  
>    !Group Names with spaces cannot be styled with css, Names with `_` instead of spaces will be able to be styled with css.!    
>
> You cannot have duplicate Group Names.   
> You cannot have duplicate Group Labels. 
> Tag presets are saved in the `FILES.json` that everyting else is saved in