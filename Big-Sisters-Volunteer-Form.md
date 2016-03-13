#Welcome to the TeamRocket wiki!
## Basic Layout of Form


## Multi-Page Implementation 


## Temporary Session Data in Browser (If not using Login)
We would like for the browser to store completed fields in a temporary form session even if the browser is closed. 

* Each time the form is opened in a new browser or new IP address, a new form is instantiated

* Returning to the same browser or IP address will display the last session, UNLESS user submitted the form

* If form has been submitted, a new form is instantiated

* Include a button to instantiate new form whenever the user chooses (pop up warning will ask whether user wants to remove previous session data)

**PROS:** There are a lot of pages and fields; and this eliminates the risk of losing all the work if browser is accidentally closed

**CONS:** If many users are using the same device to sign up (ex. at a fair), then they may have access to a previous user's data (if the previous session is not submitted)