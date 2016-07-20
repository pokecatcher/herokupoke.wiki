**Setup:**

Create a heroku account at www.heroku.com
The account is free, and can run 550 hrs/month (you can raise this to 1000hrs if you add a credit card #, they wont charge you anything though if you follow these instruction)

Create a new pokemongo account and get through the tutorial + catch your starter
(I do this through an android emulator called bluestacks, so they don't have the fake account tied to my mobile device)

Create a new github account and login. Go to https://github.com/pokecatcher/herokupoke and press fork in the top right.

**Deployment:**

On heroku, create a new app and under deploy/deployment method, select github. Sign into your github account, and 
type in herokupoke as the app. Then press deploy branch under manual deploy.

**Configuration:**

Click Settings, and under Config Variables click Reveal Config Vars.

Then fill in the following fields

key: USERNAME, value: {YOUR FAKE POKEMON ACCOUNTS USERNAME}

key: PASSWORD, value: {YOUR FAKE POKEMON ACCOUNTS PASSWORD}

key: AUTH, value: "google" if you used a gmail account, "ptc" otherwise

key: LOCATION, value: {FULL ADDRESS OF PLACE TO MAP}


Next, get a google maps key:

Navigate to this [page](https://console.developers.google.com/flows/enableapi?apiid=maps_backend,geocoding_backend,directions_backend,distance_matrix_backend,elevation_backend,places_backend&keyType=CLIENT_SIDE&reusekey=true)

Select 'Create a project' in the dropdown menu.

Wait an eternity.

Click 'Create' on the next page (optionally, fill out the info)

Copy the API key that appears.

Go to heroku config and set GMAPS_KEY = YOUR_KEY_HERE

You should now be able to see your app at: APPNAME.heroku.com

IF SOMETHING ISNT WORKING, GO BACK AND CHECK ALL YOUR CONFIG SETTINGS

**MANAGEMENT:**

Download nezumi for your iphone/android and log into your heroku account. There are only 2 or 3 things to worry about here.

Under CONFIG, you can change and of the config settings you set earlier. Here you can use a new fake account and most importantly change the current location of the map.

Under PS, you can start and stop the app. 

To stop the app, under process types it should say web, 1. tap that, then scale, and reduce it down to 0 dynos, then confirm. This should remove web,1 under process types.

To start the app press + in the lower right, and enter web.
You're going to want to stop it whenever you're not using it, so you stay within the 550hr/month quota. If you want to leave it running 24/7, you can add a credit card on heroku and they'll bump you up to 1000hrs/month

Under LOGS, you can see if what the app is currently doing. If it's working, the logs should be filled with "Searching for pokemon" and "completed %". If the Pokemon go servers couldn't be reached, you'll see messages about retrying and errors. Stop and start the app, or hit restart under PS to try to connect again.