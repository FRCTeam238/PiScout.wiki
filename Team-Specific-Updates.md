# Tailoring PiScout for your team

## Server
You will need to update the server info to match your remote server. 
* Set the **AUTH** value in serverinfo.py to any desired string. This is used to authenticate data submitted to the server by your scanning instance (like a password). 
* Set the **SERVER** value in serverinfo.py to the web address of your server (e.g. "http://scout.frc238.org" or "http://123.123.123.123")

## Theme (optional)
To change the theme to match your team, edit the following locations:
* The top section (see comments) of the site.css file in web/static/css
* Most of the images (exceptions are updown.gif, desc.gif and asc.gif) in web/static/img
* The header text in each of the html files in the web folder
