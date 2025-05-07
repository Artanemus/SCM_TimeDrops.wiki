# Settings

![image](https://github.com/user-attachments/assets/b6c61a69-69a9-42fa-93a9-7147023b8f6f) 

## padTime vs Split-Time;

  Checking this box will use TimeDrops' 'padTime' instead
  of SwimClubMeet's calculated split time.' +
                 '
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

  Checking this box results in TimeDrops' 'finalTime',
  being used as the lane's race-time instead of SwimClubMeet's
  auto-calculated race-time.

  Rules for 'Auto-Calc' are shown below in the info hint.
  Rules for 'finalTime' are undocumented.

## Methods used by Auto-Calculate.

  SwimClubMeet offers two methods for auto-calculated race-time.

  > ### METHOD 1 - Standard Practice:
  - If there is one watch per lane, that time will also be
      placed in 'raceTime'.
  - If there are two watches for a given lane, the average
      will be computed and placed in 'race-time'.
  - If there are three watch times for a given lane,
      the middle time will be placed in 'race-time'.

  > ### METHOD 2 - Enhanced:
  The average is always used for two or three watch times.
  Deviation between three watch times is always checked, and
  SwimClubMeet may conclude that all watch times should be dropped.

  > ### NOTES:
  If the difference between the two watch times exceeds the
  'Accepted Deviation', the average result time will NOT be computed,
  and warning icons will appear for both watch times in this lane.
  The 'race-time' value will be empty.

  If you wish to use the watch times, then switch to manual mode and
  make your selection.

## Calculating a Swimmer''s Age in SwimClubMeet
 
  The swimmer's age is a critical factor used to calculate predicted
  race times. However, the exact age can vary based on competition
  rules. These rules may specify:
  - The swimmer's age at the start of the swimming season.
  - The swimmer's age on the date of a specific swimming session.
  - A designated date, commonly used for club championships,
    especially when events span multiple club nights.

  There are two methods available in SwimClubMeet for determining
  a swimmer's age:

  ### Method 1: SwimClubMeet Option**
  This method is configured in the application's core options menu,
  with two choices:
  - Age at the start of the swimming season.
  - Age on the date of the swimming session.

  ### Method 2: Seed Date**
  Choose this option and manually enter a specific date using
  the 'Date and Time Picker'.

***

# File Paths

![image](https://github.com/user-attachments/assets/c417ffb3-7c18-49de-a0b0-1d75a18bbde3)  

***

# Actions
![image](https://github.com/user-attachments/assets/1f1c744b-f73e-452f-9231-9b14c0eaf410)

