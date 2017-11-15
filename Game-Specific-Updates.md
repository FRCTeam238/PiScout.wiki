# Updating PiScout for a new game

## Define the data
1. Determine what data you want scouts to capture and what statistical data you want to store (e.g. in 2017, we had scouts capture High Fuel and Low Fuel, but the statistical data simply represented Fuel Points)

## Creating the scouting sheet
2. Use Google Sheets to create a scouting sheet that captures the desired data. A template can be found [here](https://docs.google.com/spreadsheets/d/1OpDZIP1_s6ELRQH812t6ALD6F5lq4LxjT3PGPMmEvRo/edit?usp=sharing). While the Team Number and Match info fields are in the template, you may move them and update the software accordingly when updating the rest of the sheet data.

**Note: Make sure to copy any changes down to the second and third sections of the form!**

## Update field names and sheet processing
3. Update the Dictionaries at the top of gamespecific.py with the appropriate field names for the scouting data, statistical data, and chart data
4. Use the sheet layout to update the processSheet method in gamespecific.py
5. Use the categories to update the generateTeamText method in gamespecific.py to display the desired text in the table on the team page
6. Update autoFlag to automatically flag any entries with conflicting data. If there are no potential conflicts, simply return 0

## Map between Scout data and Statistical data
7. Update calcTotals to perform any mapping between Scout fields and Average fields
8. Update generateChartData to make any necessary mappings between Scout fields and Chart fields

## Update scoring calculations
9. Update predictScore to use Scout fields to predict an alliances score and any additional RP earned

# Update Events
In web/static/index.html search for **Set Event** to locate the drop-down menu for events. Update to match the events you plan to go to using the event codes from The Blue Alliance (these are the year followed by the FIRST event code which can be found on this page: https://frc-events.firstinspires.org/2018/events). If you add events during the season, simply come back and add a new item.

Update event.py to set the default event to your first event. Then during the season, to prep for each event, set event.py to the new event on both the local (so the data ends up in the correct event) and remote (so the webpage defaults to the desired events) servers.