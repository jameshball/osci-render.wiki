<p align="center">
  <img width="267" height="256" src="https://user-images.githubusercontent.com/38670946/186600572-ccbc7600-86bc-4f3b-bb78-a6b2a0e74766.png" />
</p>

Welcome to osci-render's user documentation!

The goal of this documentation is to describe all aspects of osci-render in detail so that there are no longer any questions about any part of the program. If you read this and still have questions that you think should be answered in the documentation, please [raise an issue](https://github.com/jameshball/osci-render/issues/new) and let me know.

CURRENTLY ALL TODO

## Project select screen

The project select screen is the first thing you'll see when you open osci-render. It's your hub for starting or re-opening projects and for learning about new features in osci-render.

![image](https://user-images.githubusercontent.com/38670946/186842273-1bc27835-e1b2-404c-898d-b8e53635bc2d.png)

Here, you can open any recent projects, look at the changelog for the latest versions, and open log folders for debugging any errors.

The most common thing you'll be doing here is opening a previous project, or starting a new one with the "Start new project" button.

### Changelog

The changelog mirrors the same changelog linked in GitHub releases. It should be an extensive view of any new changes added in recent versions of osci-render. Older versions are not documented here.

Any contributors to specific versions are mentioned, as well as anybody that suggested the feature or raised the issue :)

### Recent files

Any project that you open in osci-render is saved to a list of recent files that will appear here every time you open osci-render. Clicking on any item in the list will open it in osci-render. Items in the list are ordered by how recently they were opened, so if you open a project at the bottom, it will move to the top the next time you look at the recent files.

### Starting muted

The audio from osci-render is very loud on start-up! This is a 'feature' in the sense that the image should ideally be as large as possible when displayed, so we need the volume of the audio to be loud so that it takes up more space.

To mitigate against this, you can start osci-render muted by checking "Start muted" underneath the "Start new project" button. This setting is remembered for when you next open osci-render.

This will have the effect of setting the volume slider in the Effects panel to 0 so that there is no audio. You can then start playing audio by changing the slider value to something above 0. The default volume value is 3 which should create an image that takes up the entire size of the oscilloscope display.

### Error log files

Unfortunately, osci-render is still in very active development and will run into errors! To help fix any bugs or errors, the log files are incredibly useful for me to be able to understand what problems are occurring to isolate the issue to a particular part of the program.

Any error whilst running is saved to these log files, as well as more minor logs to give me extra information whilst debugging.

To open the folder containing error logs, click the "Open log folder" button. This shows you every log created for every time you've run osci-render. There might be a lot in here, and it's fine to delete these if they are taking up space. There is a maximum size of 1MiB for any individual log file, but this is unlikely to ever be reached and most log files are less than 1KiB in size.

When creating an issue for osci-render, always provide a log file to help solve the problem! Please check the log files beforehand if there is any information about your username or machine name or directory structure that you'd like to keep private.

## Supported files

Osci-render supports the following file types: `.obj`, `.txt`, `.svg`, and `.lua`. The default file that opens when you start a new project is a default 3D cube .obj file.

Any file type can be edited when it's opened using the "Edit file" button. This opens a text editor window [LINK NEEDED] that allows you to change anything about the file. This could include changing the position of a cube's corner or changing the text displayed.

### .obj files

.obj files are 3D objects that can be displayed as a wireframe mesh in osci-render. The rotation of the object in each axis can be controlled using the 3D .obj settings panel.

Osci-render supports extremely complex 3D objects if you give it enough time to calculate the most efficient way of traversing the 3D object when drawing it on the screen. This process can take a minute or more for complicated objects. For objects with a lot of vertices, you can enable GPU rendering [LINK NEEDED] if you have a computer with a decent graphics card to render the movement of the object at a higher framerate. This becomes essential when you are also hiding the hidden edges [LINK NEEDED] of an object.

There is a great list of example .obj files available here: https://people.sc.fsu.edu/~jburkardt/data/obj/obj.html

### .txt files

.txt files are the simplest file type. Any text in the file is rendered to the display in the default sans-serif font of your operating system. To change the font being used, as well as the font style (Plain, Bold, or Italic), you can select the different options under "View" [LINK NEEDED] in the menu bar [LINK NEEDED] and then "Text File Font" and "Text File Font Style".

3. .svg files
4. .lua files (Lua live-coding)

## Menu bar
1. File
2. Audio
    1. Changing audio device
    2. Recording audio
    3. Many-channel output
3. MIDI
4. View
    1. GPU rendering
    2. Hiding hidden meshes
5. Sliders
6. Window
    1. Software Oscilloscope (sosci)

## Main interface
1. Main settings panel
2. 3D .obj settings panel
3. Audio effects panel
4. Frequency slider