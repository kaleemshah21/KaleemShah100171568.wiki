# Design

features of the program:

1. Add a song
2. Remove a song
3. Print all songs
4. Print all songs above a given number of plays
5. update the plays of a song
6. Print all songs by a given artist
7. Print a random song
8. Quit



-The first feature, Add a song, once selected prompts the user to enter the song title, artist, and plays. This is then used to create an object which is then added to a playlist so that there is a list of all the objects(songs), the menu is then shown again on screen.

-The remove a song feature prompts a user to enter the title of the song they would like to remove, this is then used to search through the playlist to see if there is a song that matches the string, if so, the song is then removed from the playlist. If the song title does not match, an error message will be displayed and the menu will be shown again.

-The print all songs feature loops through each song object in the playlist and prints the title, artist and plays

-The print all songs above a given number of plays feature allows the user to enter an integer number of minimum plays for the songs, this will then be used to search through each item/object in the playlist and check if the number of plays is below or above the given number. The songs that have a higher number of plays than the number will then be printed (song title, artist , plays)

-The update the plays of a song feature will allow the user to enter the title of the song they would like to update the plays for, it will then ask for the new number of plays. The program will check the inputs for wrong data types and error check them and search through the playlist for the song title, if found, it will update the number of plays, if not found, it will output a message saying the song isn't present in the playlist

-The print all songs by a given artist will ask the user for an artist, it will then search through the playlist for the artist and print all the songs by the artist

-The print a random song feature will randomly select a song in the playlist and display its information (song title, artist, plays)

-The quit option is used to stop the loop when the user is done with the program.



UML Diagram version 1:

![](https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/uml%20diagram%20v1.PNG)

| UML Diagram (v1) | Use Case Diagram (v2) |
|:----------------:|:----------------------:|
| ![UML Diagram](https://github.com/kaleemshah21/KaleemShah100171568/raw/main/wiki_images/uml%20diagram%20v1_resized.png) | ![Use Case Diagram](https://github.com/kaleemshah21/KaleemShah100171568/raw/main/wiki_images/use%20case%20diagram%20v1_resized.png) |



| Use Case Diagram (v2) |
|:----------------------:|
| ![Use Case Diagram](https://github.com/kaleemshah21/KaleemShah100171568/raw/main/wiki_images/use%20case%20diagram%20v1.PNG) |


Use Case Diagram version 2:

![](https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/use%20case%20diagram%20v1.PNG)     


| Name | Flow Chart        |
|-----------|------------------|
| Add a Song Feature | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/Add%20a%20song%20feature%20flowchart.png"> |
| Remove a Song Feature | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/Remove%20a%20program%20feature%20flowchart.png"> |
| Print all Songs Feature | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/print%20all%20songs%20flowchart.png"> |
| Print all Songs above certain Plays Feature | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/print%20all%20songs%20above%20flowchart.png"> |

    