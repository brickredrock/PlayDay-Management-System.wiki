Welcome to the PlayDay-Management-System wiki!  This page will be updated as a user guide for the application.

### How to get it
The program can be compiled from the GitHub page using the Main branch.  Binaries will be compiled and saved to https://drive.google.com/drive/folders/1c79R3G_ZYfEU7ecjSqfKWFVg0_EI09kx?usp=sharing when changes are committed to the Main branch.

This application is still in development and an overview of current functionality can be viewed on the README for the Main branch.

### Series Setup
When opening the application there are two options, "New Series" and "Existing Series".
![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Main%20Window.png?raw=true)

New Series will open a dialog box that will allow you to name the series.  This will create a folder in the _playday-files_ directory with all the necessary data files that are used.  Type a name and click "OK".

![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/New%20Series.png?raw=true)

Existing Series will open a standard directory dialog box where you will open the folder with the Play Day series you wish to use.  Find the folder you created previously, highlight it, and press "Select Folder".
![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Existing%20Series.png?raw=true)

### Rider Entry
When a series is selected or created, your screen will refresh with 4 buttons and text to let you know which Play Day you are working with.  From here click "Rider Entry".

![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Main%20Window%20Updated.png?raw=true)

![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Rider%20Entry%20Blank.png?raw=true)

A new window will appear to allow you to enter a rider one at a time.  At a minimum you must enter; Rider Name, Horse Name, Age Group, and Starting Week.  Once "Starting Week" is selected, individual event checkboxes are made visible to allow you to select the events that the rider will be entering in.  Series Member indicates they are riding for the full series and will be competing for a buckle.  Extra Horse are for exhibition rides and these will not be tallied in the Daily or Final standings.
![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Rider%20Entry%20Filled.png?raw=true)

Click "Add" to save the rider.  This will clear the window and allow you to create more riders.  **Close this window before moving to the next.**

### Participants
When a series is selected or created, your screen will refresh with 4 buttons and text to let you know which Play Day you are working with.  From here click "Participants".

![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Main%20Window%20Updated.png?raw=true)
![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Participants%20Blank.png?raw=true)

A new window will appear with a blank grid.  You may need to maximize or resize this window to see all necessary options.  From here pick the "Day" to signify which week of the series you are working with.  This will populate the grid with all the riders that have been registered for that series.  From here you can ensure that each rider is registered for the events that they will compete in by checking the appropriate checkbox in the event column.  Buckle indicates they are riding for the full series and will be competing for a buckle.  Extra Horse are for exhibition rides and these will not be tallied in the Daily or Final standings.
![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Participants%20Selected.png?raw=true)

You can filter by Age Group in this view to only show riders for each group.  Only the checkboxes here can be modified.  **To save changes, you must click "Save".**

Move will allow you to move a Rider to the end of the run list.  This is helpful if families have more than one rider in a group or multiple groups and need to space rides apart to allow any adjustments to be made between runs.  **Make sure to select the Age Group of the rider you wish to move.**  Click the "Move" button to open a dialog box that allows you to enter the Number.  **This is the grid number on the far left and not the rider number in the white**

![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Move.png?raw=true)

Print will open a browser (your system default browser, like Microsoft Edge) with a run list for each age group.  This can be necessary for announcers or gate workers.  By default it will print in Landscape mode but has worked fine in Portrait mode.

**Close this window before going to another.**

### Time Keeper
When a series is selected or created, your screen will refresh with 4 buttons and text to let you know which Play Day you are working with.  From here click "Time Keeper".  This program will read times from a Farmtek Timer or any timer with a serial connection.  This currently requires the timer to be on Serial Port "COM3".  This can be run manually as well with times entered in Seconds (no restrictions on the number of decimal places at this time) and the format should be ###.### (example: 23.392)
![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Main%20Window%20Updated.png?raw=true)

![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Time%20Keeper%20Blank.png?raw=true)

To check the Serial Port, right click the Start Menu button and select "Device Manager".  Under _Ports (COM & LPT)_ look for the serial device you are connecting the timer to, if it says **(COM3)** next to it, you can close this window and continue on.  If not double click it, click the _Port Settings_ tab and click on "Advanced..."

![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Device%20Manager.png?raw=true)

![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Port%20Settings.png?raw=true)

From here you can change **COM Port Number** to "COM3".
![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/COM%20Port%20Advanced.png?raw=true)

A new window will appear with blank fields.  From here you must select the "Day" of the series, the "Age Group" that is running, and the "Event" that they will run.  Click the "Load" button.  If this event has already run the "Time" field will show the time that the rider made in their attempt. On the right hand side, you will see the Name and Horse of the competitor and how many riders are remaining in this age group.

![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Time%20Keeper%20Selected.png?raw=true)

**Automatic Time Tracking**
With your timer connected, click the "Auto Entry" button before the rider leaves the gate.  A "Cancel" button will appear and a note below the "Load" button saying _Waiting for Timer..._.  When the run finishes and time rider crosses the beam of the timer, a time will appear in the "Time" box (within a second of completing the run).  If the timer sends an invalid time (at this time attributed to connection problems between computer and timer controller or potentially if the program doesn't wait long enough, although this has not been documented as of yet.), you will see an error window and the "Time" field will show error.  From here you can delete the message in the "Time" field and enter the correct time.  For riders that are disqualified per the rules of your event, you will select the "No Time" checkbox and click next, times that you enter for these riders will be overwritten with 999.999 but is required for standings calculation.  _You must adjust for any penalties as required by your rules or regulations.  This is done manually by entering the correct time in the "Time" field._

**Drag**
Clicking "Drag" will bring up a dialog box noting that the arena is being dragged.  This is just a safety measure to help prevent invalid time entries.

**Next and Previous**
After each run, validate that the time has been entered in the "Time" field and click "Next" or "Previous" (normally Next).  This will save the time and move to the next rider.  Always click "Next" through each rider in the Event and Age Group until the system tells you to continue.

![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Next%20Group%20Event.png?raw=true)

### Show Results
When a series is selected or created, your screen will refresh with 4 buttons and text to let you know which Play Day you are working with.  From here click "Show Results".

![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Main%20Window%20Updated.png?raw=true)
![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Participants%20Blank.png?raw=true)

A new window will appear to show results of the day's event and series standings.  Select the "Age Group" that you wish to review results for as well as the day of the "Series" you need.  Click the "Results" button.

![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Show%20Results%20Blank.png?raw=true)

This will also create an HTML document that lists the Series standings for all Buckle entries.  These will be located in the playday-files folder.

You may have to expand or maximize the window to see the results for each group and day.  The top section represents the Buckle standings.  Event Grand Champion represents first place in each of the three events with Event Reserve Champion representing second place.  The grid beneath that will show the point totals for each rider in the event.  Blank boxes indicate that they have not rode in the event.

The bottom section represents the winners/times for each of the riders overall if individual prizes or recognitions are to be awarded.  The times for each rider in that event are listed in each grid below each event with the fastest riders at the top and slowest at the bottom.  Riders with a 999.999 time are riders that received a "No Time" event or were disqualified.

![](https://github.com/brickredrock/PlayDay-Management-System/blob/main/docs/Show%20Results%20Selected.png?raw=true)
