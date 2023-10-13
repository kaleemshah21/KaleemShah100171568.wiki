# Testing

| Test Number | Test Number Part | Test Purpose                                          | Test Data            | Data Type        | Expected Outcome                                                                                                   |
|------------ | ---------------- | ---------------------------------------------------- | -------------------- | ----------------- | -------------------------------------------------------------------------------------------------------------------- |
| 1. Menu     | a                | Test whether the "Add a Song" menu option works      | 1                    | int               | When 1 is entered, the user should be asked to enter the song details.                                            |
|            | b                | Test whether the "Remove a Song" choice is shown when entered | 2              | int               | When 2 is entered, the user should be asked to enter the name of the song they want to be removed.                |
|            | c                | Test whether the "Print a List of All Songs" choice works | 3              | int               | When 3 is entered, all the songs currently stored should be outputted, and the menu should then be redisplayed. |
|            | d                | Test whether the "Print All Songs Above a Set Amount of Plays" choice works | 4 | int               | When 4 is entered, the user should be asked to enter the minimum number of plays for the songs to be displayed. |
|            | e                | Test whether the "Update a Song's Number of Plays" menu option works | 5             | int               | When 5 is entered, the user should be asked for the title of the song they want to change the plays for.       |
|            | f                | Test whether the "Print All Songs by a Given Artist" menu option works | 6             | int               | The user should be prompted to enter the artist's name when 6 is entered.                                          |
|            | g                | Test whether the "Print a Random Song" menu option works | 7                | int               | The program should select a random song in the playlist and display the song details when 7 is entered.         |
|            | h                | Test whether the "Quit" menu option works | 0                    | int               | The program should display a goodbye message and quit.                                                             |
|            | i                | Test what happens when the user enters a number above 7 and or a string | 9, "not a choice" | int, String | The program should not crash and should display a suitable error message, and the menu should then reopen.   |
| 2. Features | a                | Test whether the "Add a New Song" feature works properly | "Test title","test artist",45<br>"Test title","test artist","not an integer" | String, int | The first test data should be accepted, and the song should be added. The second data set should be rejected as the last variable should be an integer, not a string, and an error message should show. The "Print All Songs" feature will be used to show this. |
|            | b                | Test whether the "Remove a Song" feature works properly | "Electric Dreams at Midnight"<br>"Electric dreams at midnight"<br>"Not a song" | String, int | The first set of data should be accepted and remove the song. The second set should also be accepted to show that it isn't case-sensitive. The third set of data should show a message, e.g., "song not found," as the song isn't in the playlist. The "Print All Songs" feature will be used to show this. |
|            | c                | Test whether the "Print All Songs" feature works | none                | none              | This has already been tested when testing the menu features in Test 1.c.                                           |
|            | d                | Test whether the "Print All Songs Above a Given Number of Plays" feature works | 97<br>120 | int | The first set of data entered should only return the song "Echoes of Tomorrow." The second set of data should output a message saying no songs above the entered amount of plays as none of the songs have plays above 120. |
|            | e                | Test whether the "Update a Song's Number of Plays" feature works | "Electric Dreams at Midnight", 102<br>"Not a song", 102 | String, int | The first test should provide a success message and update the plays. The second set of data should be rejected, and a message should be displayed as the song doesn't exist. |
|            | f                | Test whether the "Print All Songs by a Given Artist" feature works | "Luna Aurora"<br>"Not an artist" | String | The first test should be accepted as it's a valid artist and should display the song "Electric Dreams at Midnight." The second set of data should return a message saying "no songs by this artist." |
|            | g                | Test whether the "Print a Random Song" feature works | None                | none              | The test should show a random song chosen from all the songs in the playlist. This test will be done numerous times to show this. |


## Testing Screen Prints

| Test Number | Screen Print |
| -------- | -------- |
| 1.a | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/1.a%20test.png"> |
| 1.b | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/1.b%20test.png"> |
| 1.c | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/1.c%20test.png"> |
| 1.d | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/1.d%20test.png"> |
| 1.e | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/1.e%20test.png"> |
| 1.f | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/1.f%20test.png"> |
| 1.g | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/1.g%20test.png"> |
| 1.h | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/1.h%20test.png"> |
| 1.i | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/1.i%20test.png"> |
| 2.a | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/2.a%20test.png"> |
| 2.ai | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/2.ai.png"> |
| 2.b | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/2.b.png"> |
| 2.bi | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/2.bi.png"> |
| 2.bii | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/2.bii.png"> |
| 2.c | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/2.c.png"> |
| 2.d | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/2.d.png"> |
| 2.di | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/2.di.png"> |
| 2.e | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/2.e.png"> |
| 2.ei | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/2.ei.png"> |
| 2.f | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/2.f.png"> |
| 2.fi | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/2.fi.png"> |
| 2.g | <img src="https://github.com/kaleemshah21/KaleemShah100171568/blob/main/wiki_images/testing_images/2.g.png"> |


