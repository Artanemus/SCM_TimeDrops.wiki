# Preferences

![image](https://github.com/user-attachments/assets/b6c61a69-69a9-42fa-93a9-7147023b8f6f) 

Preferences are located in the menu bar under the category **edit**.

## padTime vs Split-Time;

  Checking this box will add the additional option of using TimeDrops' 'padTime'.

  SwimClubMeet calculates split times by searching all 10
  stored splits for each lane, identifying the maximum split time.
  SCM assumes split times are cumulative, and that the maximum
  split time represents the lane’s end time (i.e., the entrant's
  race time).

  There is no official documentation for Time-Drops' 'padTime'.
  However, it is likely that the split count value provided
  when building the TimeDrops 'Meet Program' plays an important
  role in determining the final 'padTime'.

## finalTime vs AutoCalc

  Checking this box will add the additional option of using TimeDrops' 'finalTime'.

  Rules for 'Auto-Calc' are shown below.
  Rules for 'finalTime' are undocumented.

## Methods used by Auto-Calculate

SwimClubMeet offers two methods for auto-calculated race-time.

> METHOD 1 - Standard Practice

- If there is only one watch per lane (a single time-keeper), the swimmer's race-time will be placed in the lane's 'RaceTime' cell.
- If there are two watches for a given lane, the average will be computed and placed in 'RaceTime'.
- If there are three watch times for a given lane, the middle time will be placed in 'RaceTime'.

> METHOD 2 - Enhanced
  
  The average is always used for two or three watch times. Deviation between watch times is always checked. SwimClubMeet may conclude that all watch times should be dropped.

> Other notes:

If the difference between two watch times exceeds the 'Accepted Deviation', the average result time will NOT be computed, and a warning icons will appear for both watch times in the lane. The 'race-time' value will be empty.

If you wish to pick the watch-times to use, then switch to **manual** mode and
make your selection.

### Calculating a Swimmer''s Age in SwimClubMeet

The swimmer's age is a critical factor used to calculate predicted
race times. However, the exact age can vary based on competition
rules. These rules may specify:

- The swimmer's age at the start of the swimming season.
- The swimmer's age on the date of a specific swimming session.
- A designated date, commonly used for club championships, especially when events span multiple club nights.

There are two methods available in SwimClubMeet for determining
  a swimmer's age:

> Method 1: **SwimClubMeet Option**

This method is configured in the application's core options menu,
with two choices:

- Age at the start of the swimming season.
- Age on the date of the swimming session.

>Method 2: **Seed Date**

Choose this option and manually enter a specific date using the 'Date and Time Picker'.

***

# File Paths

![image](https://github.com/user-attachments/assets/c417ffb3-7c18-49de-a0b0-1d75a18bbde3) 

> Notes on folders

The default root folder used TimeDrops System is your %%RootDrive%%\TimeDrops.

The default folder used by the TimeDrops System to store 'Results' and read 'Meet Programs' is sub-folder **'\Meets'**.

Additional features in SCM_TimeDrops use other folders.

- The SCM_TimeDrops project files are stored in the **'\AppData** sub-folder.

- When processing a **session** and converting it's heats into TimeDrops **'Results'** files, the sub-folder **'\ReContstruct'** is used.

***

# Actions

![image](https://github.com/user-attachments/assets/11f1cc79-cc33-4a0f-9bd2-da22e3bebfb9)

When 'Prompt to connect to the SwimClubMeet ...' is checked...

- immediately after application startup you are prompted to connect to the MS SQLEXPRESS database server.
- if connection is successful, the SwimClubMeet grid is populated with heats from the most recent swimming session. If not connected, this grid is empty.

When 'Do an auto-scan of ...' is checked...

- immediately after application startup a 're-scan of the **'Meets'** folder' is performed.
- if the **'Meets'** folder existed and there are **'Results'** files, The TimeDrop's grid is populated with the first available heat.
- Else if this option isn't enabled, the grid is empty and **'Results'** will only appear on the next instance a **'Result'** is pushed to the folder by the TimeDrops System.

> Note: The **'Watch Folder'** function is always set to run at application start.
