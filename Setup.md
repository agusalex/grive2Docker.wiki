Please follow these steps before starting:

1. Go to [https://github.com/sabeechen/hassio-google-drive-backup/blob/master/LOCAL_AUTH.md](https://github.com/sabeechen/hassio-google-drive-backup/blob/master/LOCAL_AUTH.md) and follow the Google Drive auth setup guide from **sabeechen**
2. Append your **CLIENT_ID** and then go to this URL _https://accounts.google.com/o/oauth2/auth/oauthchooseaccount?scope=https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fdrive&redirect_uri=urn%3Aietf%3Awg%3Aoauth%3A2.0%3Aoob&response_type=code&client_id= **FILL_HERE_YOUR_CLIENT_ID**_
3. Give permission to the app and copy the **CODE** provided 
4. Fill in the Parameters with **CLIENT_ID**, **SECRET**, and **CODE** 
5. Run it the first time and let it start Sync 
6. Once it starts you can now remove the CODE variable from this template to be safe 
7. Enjoy Grive2!! 
8. Set GRIVE_PARAMS to for example -s my_drive_folder to sync that specific folder on Google Drive 
9. Leaving this field blank will sync your whole Google Drive.
10. Set up a crontab on **CRON** https://crontab.guru/