## Game specific
To update the program for a new game:
1. Use the template to create a scouting sheet that captures the desired data
2. Update the Dictionaries at the top of gamespecific.py with the appropriate field names for each category
3. Use the sheet layout to update the processSheet method in gamespecific.py
4. Use the categories to update the generateTeamText method in gamespecific.py to display the desired text in the table on the team page
5. Update generateChartData to make any necessary mappings between Scout fields and Chart fields
6. Update predictScore to use Scout fields to predict an alliances score and any additional RP earned
7. Update autoFlag to automatically flag any entries with conflicting data. If there are no potential conflicts, simply return 0
8. Update calcTotals to perform any mapping between Scout fields and Average fields