This page describes the different pages and functionality present in the PiScout webserver

# Home
The PiScout homepage shows a table of the selected statistical data from the currently selected event. The default event is defined in event.py and the default statistic is defined at the top of server.py.
* Clicking on any team number in the table will take you to that team's individual page (as will searching for the team using the search box)
* The statistic being displayed can be changed using the **Set Display** drop-down. This setting is session persistent, but will revert to the default when the browser session ends.
* The event being displayed can be changed using the **Set Event** drop-down. This setting is session persistent, but will revert to the default when the browser session ends.
* The remaining menu items access the other pages detailed below

# Team page
The individual team page displays all of the data about a team for the current event
* The box near the top of the page provides a summary of the team using average data
     * If there are less than 4 matches of data for the current event, the program will check for (and display if available) data from the last event where this team was scouted as well.
* The chart plots the teams performance over their matches in the defined chart categories
* The table displays the data about each of the teams matches. The flag button can be used to flag any suspect match and remove that data from charts and statistical calculations. The edit button can be used to jump to the Edit page with this match pulled up.
* If the server is connected to the internet, a robot image will be retrieved from The Blue Alliance if available.
* Finally comments will be displayed near the bottom of the page along with a box to submit new comments.

# Rankings page
This page attempts to use the most recently available rankings combined with statistical average data to predict the final rankings. In order to run, the server must either be currently connected to the internet, or have fetched the match schedule by opening this page or any match schedule page while it was connected to the internet. If internet is available it will fetch the latest current rankings as the starting point for prediction.

# Compare Teams
The compare teams button pulls up a page to enter up to 4 teams to compare. The compare page will show each teams statistical summary and a chart where up to 2 categories can be plotted.

# Compare Alliances
The compare alliances button pulls up a page where you can enter two alliances to compare. The alliance comparison can also be reached by clicking on a match number from the match schedule. The alliance comparison page will show a statistical summary of each of the 6 teams in the match as well as a predicted score for each alliance. This page is designed to print on a single sheet for convenience.

# Match Schedule
Currently there are only links to access your team's schedule and the full match schedule, though a more flexible filter is on the list of possible future development. Other team's schedules can be accessed by using the ?n=#### parameter after the matches URL to specify the team number. If an internet connection is available, the scores of completed matches will be populated in the table. Clicking on the match number of any match will bring up an Alliance Compare for that match.
    
**For this page to work either this page, or the Rankings page, must have been opened at least once with an internet connection after the match schedule for the event was published**

# Edit
The Edit page can be used to edit match data. The drop-down at the top is used to select which match to edit and is populated with flagged matches prepended with an asterisk and sorted to the top. Edits are only saved when the Submit button on the bottom is pressed.

# Recalculate
This button forces a recalculation of all statistical categories for all teams.