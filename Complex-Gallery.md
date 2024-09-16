# About   
This repo is a way to host a image board style page on your site!  
### Includes 
- tagging system   
- tagging groups
- tag auto-propagation on the navigation bar 
- 2 ways to set up the File that the page reads to display all the images.
  - json editor that was built in godot
  - Filename based json file builder using a python script


# Json File generation
## Gallery Editor Executable  
Probably the easiest way to generate the json file, 
1) Run `GalleryEditor.exe` and click the `Select Directory` button  
2) navigate to the folder that contains the files that you want to put on the page.
3) once the images have prorogated the left side of the program click on one to open its details in the right panel.
> If you notice that one of the blocks on the left don't have an image preview, that's just because godot couldn't import the file, But it still "indexed" it so don't worry, click on the square with no preview and click the `OPEN FILE` button to open the file using your compouters default file viewer

## Filename Based Python script