Welcome to the MyTutorCalendar wiki!

# Foreword

You'll need the following pre-requisites in order to self host the calendar server. I'm currently working on a system where I can accept cookie files in a secure way without any risks.

# Self hosting
## Pre-requisites
The pre-requisites include:
* Python 3
* Box Account
* MyTutor account

The Python Libraries you'll need:
* numpy
* icalendar
* datetime
* pytz
* requests
* bs4
* re````
* calendar
* boxsdk with JWTAuth
* os
* lxml

## Deployment
Download all files and log into your box account. You'll have to open the [Developer Tab](https://account.box.com/developers/services) and create a new project. Then you'll need to give it full access and generate the private/public keys so the script can log in. Pick the JSON file option and download it on your machine, this is the `json_file` variable at the bottom of the script (you can rename the file or change it in the script).

From here we just need one more thing. Open [MyTutor Website](https://www.mytutor.co.uk/), log in, and open any tab you like. Under Inspect element, select network and refresh the page. The first item (like `marketplace.html`) will have a tab name Cookies. Retrieve the value of a request cookie called `www.mytutor.co.uk`, it should look like `TUTOR-12345678-...`. Save this in notepad in this format:
`Cookie: TUTOR-5fa62eab-0f3a-487f-9f7a-5ec4386190b9` and name the file Cookiie.conf

From here on, the script should run fine, and you'll need to retrieve the link to the icalendar file to put it in your calendar of choice. You'll need to output `res`, the last variable of the script. It will be your box's account share link to the `.ics` file.
