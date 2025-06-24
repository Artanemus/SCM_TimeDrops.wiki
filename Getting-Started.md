## Step-by-Step.

### 1. Launching the application

Upon starting SCM_TimeDrops, the **Directory Watcher** immediately begins monitoring for TimeDrops 'result' files entering the 'meets' folder.

### 2. Getting connected.

![image](https://github.com/user-attachments/assets/0995b71a-ce2d-45a2-ab7e-f39cc0fd8f0c)   

If this feature is not enabled, manually connect to the SwimClubMeet database server using: 
    
>`MENU: SCM >> Connect to SCM database...`   

![image](https://github.com/user-attachments/assets/7750d651-8d8b-4b1e-896b-74e49fab315a)

### 3. Selecting the correct session.

Ensure you have the correct session loaded. 
       
>`MENU: SCM >> Select SCM Session...`

![image](https://github.com/user-attachments/assets/c2dc0a02-2c06-4282-84fa-7ab0b675ad36)

### 4. Exporting a TimeDrops Meet Program

Export a TimeDrops meet program. 

>`MENU: SCM >> Export >> Export TimeDrops Meet Program...`

The file exported, named meet_program.json, is based on the currently loaded session. The folder used to save the file is assigned in the options menu. (Default folder is c:\TimeDrops\Meets.)

This file is essential for initializing the TimeDrops timing system. See your TimeDrops manual to find out how to import this file.

### 5. Waiting for TimeDrops Result Files
    
Once the meet program is set up, SCM-TimeDrops will detect incoming TimeDrops result files within the meets folder.

## Additional Notes. 

- If the session changes, such as a new event being added, **refresh** the session and **export** another 'updated' meet program.
- **Manual Folder Scan:** The Directory Watcher does all the heavy lifting, but manually scanning the meets folder ensures files are up to date. This process is non-destructive and helps verify correctness.
- **Handling Multiple Sessions:** SCM-TimeDrops can manage multiple meet programs stored in the meets folder. Use the **tree-view navigation tool** to quickly locate the correct session, events, heats, and results.

![image](https://github.com/user-attachments/assets/508867bf-9bd7-4e32-87ff-ec1642829ca4)


