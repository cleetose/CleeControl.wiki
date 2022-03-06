# Welcome to the CleeControl wiki!


CleeControl is a HTML based controller that is made for controlling all the various overlays made for SpyParty streams. 

![Image of Controller](https://i.ibb.co/hZ81pP5/controller.png)

It is made to be used as a Custom Browser Dock in OBS. Along with the controller, this package includes all the overlays needed for hosting a stream of a SpyParty tournament match.

To use, first download the latest release from this repository. Will be named something like CleeControl.zip.
Unzip the files to any folder on your computer and you will see something like this:

![Folder Image](https://i.ibb.co/NCxpPC6/files.png)

Open OBS, and in the Scene Collection menu, select import. In the path box, hit the three dots, navigate to the CleeControl folder, and select the file called Master_Overlay_Scene_Collection.json. Selecting that file will create a new Scene Collection in OBS that has been setup for hosting the SCL. However, the scene has been designed to be adapted to fit many different SpyParty tournaments. You may need to spend some time relinking some of the Sources, as the exact file path to the sources on your computer will likely be different from my own.

After the Scene Collection has been setup, you can now install the Controller. Under the View menu, navigate to Docks, and select Custom Browser Docks...
Create any name you would like for the dock, and then enter the URL/file path for the master_controller.html file in the CleeControl folder. The easiest way to get the URL is to open the file in a web browser and copy it from the address bar:

![How to get URL](https://i.ibb.co/GkDq0cK/Controller-URL.png)

Once you hit Apply, a window with the controller should pop-up, if it doesn't you can find it under the name used to create it in the View -> Docks menu.
The window can now be docked to any part of the outer edges of OBS, though I made it to be mostly vertical, so it looks best on the left or right sides of the OBS window.

Basic operation of the controller is fairly straight forward. Each panel can be expanded by clicking anywhere in the light colored bar that says Expand+. And by clicking and dragging anywhere on the black title bars, each of the panels can be rearranged however you want. Enter in all the relevant information in the various inputs in the controller, and then hit the big Update button and all the entered information gets sent to the appropriate overlays.

There are currently 3 different controllers with 3 matching sets of overlays. To make it easy to manage in OBS, I created the Master overlay system. By changing the dropdown that is always at the top of the master controller, the controller will change to the selected controller type, and the master overlays will change as well. If you would prefer to have a separate scene for every tournament, all the individual overlays and controllers can be found in their respective folders.


# UPDATE 3/6/2022: 
If using OBS v27.2 or greater, in order for the controller to be able to communicate with the overlays, the overlay sources need to be added as URLs instead of a Local Source. You can get the URL using the same method of opening the html files in a browser and copying the text in the address bar.

It should look something like this:

![fix](https://user-images.githubusercontent.com/46411258/156938540-ff9ab110-7394-45e8-9343-2df5292b18ed.PNG)



 