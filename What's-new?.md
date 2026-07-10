## version 3.0.0

Adapted to changes to the Coursera website (2026.07)

## version 2.2.0

Adapted to changes to the Coursera website (2024.01)

Fixed the automatic translation of subtitles.

Language code has been added to the file name of subtitles and texts.

The language is determined only by the language of the entire portal, not by the selected language in the video menu.

To change the language of subtitles that are different from the portal language, turn off the subtitle storage in the settings, and select the option to store additional subtitles and define your own list of additional languages.

## version 2.1.3
Adapted to Coursera site changes (2023.10)

## version 2.1.0

The integration of the video subtitle translation module (CST) into the automatic mode has been implemented.

![зображення](https://github.com/lexxai/CourseraSaveAssist/assets/3278842/a5cade03-05d2-44cd-b41b-6a21512760be)

![зображення](https://github.com/lexxai/CourseraSaveAssist/assets/3278842/90774909-d212-47fd-a833-a08e605b3d78)



## version 2.0.2

https://youtu.be/iCNct3OhuIY

## version 1.9.0
- New option to add a video duration in minutes to the file name. The duration is rounded to the nearest whole number.
- If the video search function is enabled, a color mark is added to the list of videos in the left pane to indicate whether the file has already been downloaded.
  This mark changes when the page is loaded, analyzing the status of the file (new - green, existing - red).
  It also changes at the beginning of file download (yellow) and after all files are downloaded (red).
  The status of whether the file has been downloaded or not is calculated only on the basis of the previously saved video file.

   https://youtu.be/Lp2w2ZuI1x8

## version 1.8:
- Search for videos in a list. Find the name of the video in the list in the left pane. And scroll through the list to the name of the current video. It is useful when the module has a large number of sections and you need to take the course again, but in a different language.  https://youtu.be/ajOcopEuxGI

## version 1.7:
- For compatibility with some browsers, an alternative file download method has been added to the settings section. This can solve the problem of saving on some operating systems, such as earlier versions of macOS.
- The mechanism for counting saved files has been redesigned.
- Added information about a previously saved file when you hover over the name of this extension.
- Added an indicator that this is a new object to be saved. Green or red dot as a prefix to the title name.

## version 1.6:
- The mechanism for saving files has been redesigned, now it is done through the browser API.
- Added a background process to control notifications from processes about saving files.
- Added a counter of stored files and its decrease after the actual saving of these files.
- Control of saved files by yourself/others.
- Added a prefix with the course name to the file name 
- Added automatic change to dark and light theme according to browser themes

## version 1.5:
- Displays information about all available additional languages for the current video when you hover over the video title.
- Added the option to store additional video description and subtitles in other languages. The list is separated by commas.
- Saves additional media files in all selected languages.
- Information about the generated file name is displayed when you hover over the save button. 

## version 1.4:
- Using Coursera API to get media information
- Added automatic file numbering within a single module
- Added a choice of video image quality
- Added a choice to store additional video transcript in another language

## version 0.0.1:
- Pilot version for Google Web Store
- parsing the HTML code of a video page and generating the same file name for all saved files of different types
