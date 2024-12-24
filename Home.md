# Welcome to the googleformtoemailcarboncopy wiki!
# Steps to Activate the Script and Set Up a Trigger
## Open the Google Spreadsheet
### Open the Google Spreadsheet associated with your script or create a new one.
## Open the Script Editor
### Click on Extensions > Apps Script in the menu bar to open the Google Apps Script editor.
### Paste the Script
### Copy the provided script and paste it into the script editor.
### Save the script by clicking the floppy disk icon or pressing Ctrl + S (Windows) / Cmd + S (Mac).
### Provide a name for your project (e.g., "Email Notification Script").
## Authorize the Script
### Click the Run button (▶) at the top and select the onFormSubmitAlternativeCC function from the dropdown.
### A pop-up will appear asking for authorization. Follow these steps:
### 1. Click Review Permissions.
### 2. Choose your Google account.
### 3. Click Allow to grant the necessary permissions.
## Set Up a Trigger
### Go to the Triggers tab in the left-hand sidebar (clock icon).
### Click the + Add Trigger button in the bottom-right corner.
### Configure the trigger as follows:
### 1. Choose which function to run: Select onFormSubmitAlternativeCC.
### 2. Select event source: Choose From form.
### 3. Select type of event: Choose On form submit.
### Click Save.
## Test the Script
### Submit a response to the associated Google Form (if linked) or manually modify the spreadsheet to simulate a form submission.
### Check the email inbox for the notification.
## Monitor Logs
### Open the Apps Script editor and click View > Logs to monitor the script's activity and debug any issues.