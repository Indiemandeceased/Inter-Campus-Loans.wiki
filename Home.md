Welcome to the Inter-Campus-Loans wiki!

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons Licence" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.

# Welcome to version number: 1.9.17.0 This is an alpha version.
This is and will remian a work in progress so, please be patient - you may find things don't quite work out, or don't quite work as expected; if this is the case please contact me at the following address and I will try to help:

# Request Help
*  Email: christopher.willson@riseholme.ac.uk
*  Telephone: 01522 895310

## About
This form was written in VB.Net and will work on all Windows based Operating Systems. It requires Microsoft .NET Framework 4.6.1; SQL Server 2012 Express & SQL Server 2012 Express LocalDB. These Frameworks should package with the application and there should be no need to find these packages seperatley. If you get any error messages regarding these specific items when you try to run the application please let me know using the contact details below - you can email directly from this page.

The form has been designed and built to simplify the ordering and collating of 'Inter-Campus Loans' requests. The process is currently heavily paper-based and requires many steps. This will work towards the simplification of this process in steps. The first step is the recording of the data that we are currently capturing only via paper based forms.

This first version of the form introduces the integration of recording requests as they are receieved onto a database which is updated in real time and is available accross campus.

This functionality is intended to increase in time to allow the forwarding of requests at point of service to relevant parties. What that means is a request from one campus will automatically be flagged at the appropriate campus by the form as they are recieved and then updates to the request will be sent back by the recieving party.

Working very much like Library managment software but as a standalone app; it is desinged to operate in the background and flag changes as they are receieved by anybody who has the application open at the time.

### Current Functionality 

Currently the form is capable only of recording requests onto the SQL database and allowing editing and updating of those requests. The other functions mentioned above are 'in the pipeline' and will come to fruition over the next release revisions up to Beta.

It is anticipated that there will be 9 revisions at Alpha stage at whic point the app will become a Beta app. This essentially means that it would be a pre-roll out version which would to all intents and purposes be a stable ready to use application; at this point Users should be able to relyon the application not doing unexpected things and not crashing; most importnantly of all all bugs and unintended problems should be found and fixed. To get to this stage, however, it will require Users working with me. Most important of all is giving me the details of any and all errors experienced during its use, particularly in the early days. 

# How to.
The form opens with a Welcome page which gives the user a number of options. Be advised that some of these options are purposefully not available as yet; buttons that are unavailable will form the the second revision to the form in terms of added functionality.

The Welcome page looks like this:

![](https://github.com/Indiemandeceased/Inter-Campus-Loans/blob/master/Welcome%20Page.png )


There are (currently) five buttons available to choose from. They are as follows:

* View Heritage - Use this button to navigate to the Heritage Online Search page. Particularly useful if more information is required about a specific request, for instance, availability of stock.

* Request Help - this will bring you here, which I hope is why you are reading this! :-)

* Submit New Request - this will record details of new request and at present will save that information to the database, whcih is then viewable by all users. Eventually much more functionality will be added to this menu, including the ability to notify relevant members of the team of the request, as previously pointed out this is work in the pipe line and will become available with each new revised release.

* View Previous Requests - this will enable a user to view already stored information on the database and edit or update that data.

* Exit Application - Does exactly what you would expect!

Two other buttons on the form but currently unavailable are Register and Log in. These will become avaialble in the next released revision and will be the next step towards the notification functionality.

As each button is pressed a new form will take the place of the Welcome form. Pressing Exit from any form opened that isn't the Welcome Form will take a User back to the Welcome page. It is only from the Welcome page that the application can be exited.

1. Heritage Button
![](https://github.com/Indiemandeceased/Inter-Campus-Loans/blob/master/Heritage%20Page.png)
Clicking this button will bring up a new form which will, after a short pause, load the familiar Heritage On-line catalogue screen. This works like any other browser screen; note however that the normal 'Back', 'Refresh' and 'Exit' buttons are not included in the browser page but instead are available above it on the right hand side of the page. To help these have been labelled as 'Browser Buttons' 
At the top of the page but on the left-hand side there is also an exit button, this will take a user back to the Welcome form from where the application can be exited.

2. Request Help Button
This form works in exactly the same way as the Heritage button but replaces the Heritage site with this Wiki page.
Contact details to request help can be found at the top of this page under contacts.
This Wiki will be regularly updated with each revision to the application, please remember to revist.
Again, included in this form is an Exit button which will return a User to the Welcome screen.

3. Submit New Request & View Previous Requests
![](https://github.com/Indiemandeceased/Inter-Campus-Loans/blob/master/Previous%20Requests%20Page.png)
These forms are for all intents and purposes identical. A User should however get into the habit of using the correct button for the correct purpose. 

Although it is possible to click 'View Previous Request' and then add a new request to the database this is not advised as the 'Submit New Request' button will continue to change and evolve over time with added functionality which will not be available from the 'View Previous Requests' button.

When a user clicks on either button they are greeted by a seemingly blank form with a number of buttons at the top.
With _every_ use of the form a user must click the Load Data button. Until this is done the connection to the database via SQl Server is not instigated. Once clicked, a User is then able to utilise various buttons to edit, update or create a New Request.

Clicking the New Request button from within the 'Previous Request Form' will redirect a User to the 'New Request' form.

Clicking the Update  button from within the 'Previous Request Form' will allow a user to edit the chosen data line from the displayed database. Once the User has made the changes required the 'Commit' button should be pressed and the changes will be saved. A message box will display to inform the User that the changes were succesful, this will then automatically reload the form to display these changes. The form will display the form in two halves with the top half showing all edits carried out on the data during that session and the second half showing the actual data contained on the server, including changes. 
Although it might look like it, there are not duplicate entries on the database the top set will not remain in the dataset, only what is shown below. These can be differentiated by the ID column which will have a populated number for data held and will be blank for edited lines.


















