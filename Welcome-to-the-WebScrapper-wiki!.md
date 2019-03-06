**Objective**: Being part of Alexa 3p Skills Certification Team, we wanted to have a mechanism to keep a watch on top technology websites which will contain information about the Alexa echo-system, so that in case any articles contain any information on Alexa services we monitor in a reactive manner to call out and action upon it accordingly.

**Scope of Version-1 of the Web Scrapper Script:** - By brsri@
* Navigates to Verge website.
* Look for keyword "Alexa" and filter the results according to date.
* If the article contains the keyword "Alexa" corresponding to the current date, the article will be flagged.
* Once all the articles are flagged with the current date, initiate and send email to set of people in the list or any alias.
* This is a scheduled cron job, which is capable to run after every particular interval of time.

**Scope of Version-2 of the Web Scrapper Script:** - By iliyash@
* Navigates through multiple websites namely - Verge, TechCrunch, The Next Web and First Post.
* Look for keyword "Alexa", "Fire TV", "Echo", "Amazon" etc.
* If the article contains the flagged keywords with respect to current date, the article will be flagged.
* Once all the articles are flagged with the current date, initiate and send email to set of people in the list of specified alias.
* Flag the article for multiple keywords such as - "Amazon", "Echo". 
* Create the same instance for other top technology sites.
* Plan to run the scheduled cron job from either Cloud machine or DJS. - ETA - 8/31.

**Consumer's of this report:**
The email report which will be generated periodically will be used by IN Managed team who supports Marketing skills for US locale to see if the articles contain an reviews and needs attention on the skills.