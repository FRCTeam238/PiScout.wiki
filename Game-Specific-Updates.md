# Updating PiScout for a new game

## Define the data
1. Determine what data you want scouts to capture and what statistical data you want to store (e.g. in 2017, we had scouts capture High Fuel and Low Fuel, but the statistical data simply represented Fuel Points)

## Creating the scouting sheet
2. Use the template to create a scouting sheet that captures the desired data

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

