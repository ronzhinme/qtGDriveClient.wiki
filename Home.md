Welcome to the qtGDriveClient wiki!

# How to get Access Token for tests?  
1. Open https://developers.google.com/oauthplayground/  
1. Find the "Drive API v3" and select the "https://www.googleapis.com/auth/drive" option  
1. Press the "Authorize APIs" button  
1. Authorize by Google  
1. After you authorize with a Google account you will be ready for the next step (Step 2Exchange authorization code for tokens)
1. Press the "Exchange authorization code for tokens" button  
1. Copy the "Access token" field's data and paste it as a string here: https://github.com/ronzhinme/qtGDriveClient/blob/main/gdrivehandler.cpp#L15  
