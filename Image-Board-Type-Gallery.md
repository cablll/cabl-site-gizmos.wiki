# About   
This repo is a way to host a image board style page on your site!  
### Includes 
- tagging system   
- tagging groups
- tag auto-propagation on the navigation bar 
- optional Image Viewer thing
- 2 ways to set up the File that the page reads to display all the images.
  - json editor that was built in godot
  - Filename based json file builder using a python script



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
  <script> displayFiles('/Complex/Art',0) </script>

```

- The tags input will be where you put the tags to search, and thats where there go when you click them on the sidebar    
- the TagList div will be where the tags from the json file will propogate    
- the CurrentPage span where the current batch(page) of images your looking at will be displayed
- The ImgDisplayer div will be where your images are actually being displayed.  


### Setting the OnClick interaction for the images     
All you need to do to change the interaction type for the images is to change the seccond value thats being passed into the `displayFiles` function,   
    
The default value interaction parings are:   
0: nothing will happen on click   
1: Open image in new tab on click   
2: show the clicked inmage in the file viewer   
3: calls an example function on click    

You can style the Tag groups by creating a css class with the name of the tag group and that style will be applied to the tab group.   
![image](https://github.com/user-attachments/assets/222bd146-e9bf-4f74-a7ca-202b425c56db)

# the image viewer or whatever you call it   
The image viewer is a optional sub-window on you gallery page that you can have show up when the user clicks on the images in the gallery.   
![image](https://github.com/user-attachments/assets/e6def131-6658-4536-bfd3-7913ec728d2d)
It Displays the Image, Name, Description, and tags of the image that the user clicked on.

In order to enable the image viewer you need the following chunk of code or at least elements with the following ID's on your html document somewhere
```

<!-- this div will be what shows up when you click on images and you have it set to 2 in the display files function call -->
        <div class="displayer" style="display: none;" id="displayer" > 
          <input type="submit" value="Close" onclick="closeViewer()"><br> <!--Closes the viwer -->
          <img id="Image" style="max-width: 95%; max-height: 85%; margin-left: 2.5%;" src=""> <!-- displays the image-->
        <hr>
          <h2 id="Name">Name</h2> <!-- displays the name of the file -->
          <h3 id="Desc">DESC</h3> <!-- displays the description of the file -->
          <h3 id="Tags">tags</h3> <!-- displays the tags of the file -->

        </div>

```
