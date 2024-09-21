# About   
This repo is a way to host a image board style page on your site!  
### Includes 
- tagging system   
- tagging groups
- tag auto-propagation on the navigation bar 
- 2 ways to set up the File that the page reads to display all the images.
  - json editor that was built in godot
  - Filename based json file builder using a python script
### ToDo
- file sorting options 
  - no tags, no title, no description, ect.
  - Auto tagging for file aspects (file type)

# Json File generation
The instructions for actuall making the json file are kinda long so if u want to use the Gallery Editor Executable click below
[[Gallery Editor Executable|Gallery Editor Executable]]  
and if you want to use the Python script click below    
[[Filename Based Python script|Filename Based Python script]]

# Setting up the page
1) Put Gallery.css and Gallery.js wherever you want to put them for your particular website
2) In the page you want to put the Gallery, put ```<link href="[Path to Gallery.css]" rel="stylesheet" type="text/css" media="all">``` in the header section of the page and put ```<script type = "text/javascript" src="[Path to Gallery.js]" ></script>``` in the script section of the header.
3) There put the following elements on your page somewhere, style dosent matter just maters that their there.  

```
<!-- Contains non dinamicly created navigation elements -->
<div id="SearchArea">
  <p>Gallery</p>
  Tag Search<br>
  <input type="text" id="tags"><br> <!-- This has to be here unless you rewrite the thing to store the tags searched for internally but whatever -->
  <input type="submit" value="Search" onclick="loadImgs()">
  <input type="submit" value="Clear" onclick="ClearTags()">
</div>

<hr>

<!-- Where the tags will be loaded -->
  <div id="TagList"></div>
<!-- This div actually displays the images -->
  <div class="grid-container" id="ImgDisplayer"></div>
<!-- this script actually calls the function that sets up everything, make shure its at the bottom of the page-->
  <script> displayFiles('/Complex/Art') </script>

```

- The tags input will be where you put the tags to search, and thats where there go when you click them on the sidebar    
- the TagList div will be where the tags from the json file will propogate    
- The ImgDisplayer div will be where your images are actually being displayed.       


You can style the Tag groups by creating a css class with the name of the tag group and that style will be applied to the tab group.   
![image](https://github.com/user-attachments/assets/222bd146-e9bf-4f74-a7ca-202b425c56db)

