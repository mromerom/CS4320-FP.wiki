#Testing
* We will test inserting a user into the user table. The success scenario is that the user gets put into the table with the information they entered, the password gets salted and stored, and the user can access the rest of the website. The failure scenario is that he or she does not get inserted into the table.
* Login
    * We will test logging in to the database with an existing user. The success scenario is that the database identifies the proper user, decrypts the password and, if the entered password matches, lets the user through to the rest of the site. The failure scenario is that even with the proper password, the user cannot access the site.
    * We will test that a user can not manually access pages without logging in.
* We will test uploading a manifest into the database. The user can add a description and hit upload. In the success scenario, the manifest shows up on the website and can be viewed by everyone. The failure scenario is that anything else happens.
* We will test making a change to a manifest, which is constituted in a reupload of the file. If successful, the new manifest will be displayed and the log of the change will be added to that database table. In a failure scenario, one or both of those things does not occur.
* For searching the database for a manifest, we will test it by running a search query and displaying the result(s). In a success scenario, the database returns the proper manifests or accurately says that the searched for manifest does not exist. In a failure scenario, the results do not reflect what is in the database.
* We will test downloading a manifest. In a success scenario, the browser will handle a file download to the user’s machine and the correct file is downloaded. In a failure scenario, an incorrect file or no file at all is downloaded.
* Testing all input locations for SQL injections.
* For searching on a manifest, we will test it by running a search query and displaying the result(s).  In a success scenario, the database returns the proper data sets or other associated files or accurately says that the searched for manifest does not exist.  In a failure scenario, the results do not reflect what is in the database.
* Testing to verify that all links direct the user to the correct pages as dictated in the information architecture.
* Testing to verify that the site displays correctly at all window sizes.  This can be accomplished by manually adjusting the web browser window size while viewing the webpages.  
* Verify that any and all forms used collect and store data correctly.  This can be tested by printing forms after completing a form.
* Testing to verify that permissions correctly limit and grant abilities in reference to uploaded files.  This can be tested by creating users with different permissions and trying manipulate aspects of files that they are not supposed to be able to.
* Create custom page to display upon 404 errors
* Testing to verify accessibility.  This entails ensuring that all important aspects of webpage have titles that can be read by a speech program for visual impaired users.
* Testing to validate that all css aspects of site work as planned.  This entails manually visiting the site and checking all attributes such as on:hover etc.