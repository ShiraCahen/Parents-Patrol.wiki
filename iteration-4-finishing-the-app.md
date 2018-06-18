## iteration 4 finishing the app
### At this iteration we will do:
* Export the files Data from application to excel.
* adding option for the user to add pictures to mail
* making icons for loading application to google play &app store
* Explanation document for user- how to use the firebase.
* Loading the app to google play & app store 
* add option for admin to add and delete gardens and places

## Team Roals:
* Lilach:making icons for loading application to google play &app store and the optiong to download the data reports (excel file).
* Noa: write wiki page for iteration 4 & Change the format of fetching information from the database & add logout button.
* Efi: Loading the app to google play & app store.
* Ori: making statistics from the report(via excel).
* Shira: Create an explanation form for the manager & handle all customer change requests.

## Meeting with our costumer:
During the iteration we set up a meeting with our client to coordinate expectations so far. 
In order to express his opinion on the application, and to the final requests if necessary.
We met with the principal and several other coordinators.
They expressed an impression of the application, asked questions and received a detailed explanation of the operation of the application.
They also had small change requests:
1. Sending a report is concentrated at the end of filling all the places in the same activity, instead of sending a report on each place separately.
2. Change the title to "סיירות הורים ירושלים"
3. On the Administration page: instead of "הוספת איזור" change to "הוספת סיירת".

In addition, we agreed with the client on the following:
1. Pay only for advertising the app in the Android store.
2. Application logo.

## Product review summary:
The product at this point include:
* All the features from the previous iteration
* button that send all the reports together.
* more changes of the design for the final product.
* new page to watch reports.
* logout button.

The product can be seen in our [live deployment](https://parents-patrol.firebaseapp.com/)

## Testing:
* Check that the client is able to use the app easily.
* Check that the users understand the attached form and are able to implement it.
* Check that the add and delete buttons of the areas do work by adding cruisers and gardens in several variations.
* Check that the Insert image button works and that the option to take a picture opens.
* Check that the data is sent to FairBase as required.
* Check that the data extraction from the database is working properly and that the watch button on the intended page works.
* Check that the logout button is working, and does disconnect from the current user and returns to the login page.

## Development and work progress:
The work process through the project was done in Agile. each iteration was 2 weeks. 
<br/>
Commits were done to master branch to avoid big merges across the team and because of that some extreme programming principles were applied in the way of continuous integrations and frequent commits. This work process was perfect for the team n the way that it both set a boundary for features development time and gave us a feedback from the client every two weeks. 
<br/>
At first we had a bit of difficulty getting everything done in the given time period, and we felt that it was not bad if some of the missions continued on with us to the next round. 
<br/>
But already in the second iteration we realized that this method of action is not good because we do not finish the conditions we set for ourselves and we may be dragged with tasks until after the completion of the project.
So we learned how to divide the work to exactly fit for two weeks and from the second iteration we learned to finish everything that was needed. If we did not finish one of our tasks we put it aside and kept this task for the end of the last iteration, where we left a few days to return to the completion of previous tasks.
<br/>
Of course, these are smaller tasks, such as design and images, and not in critical tasks, which of course we ended with the appropriate iteration.
<br/>
In addition, over time, we learned about the strengths of each team member and knew how to divide the tasks more in a more deliberate way so that everything would be done in time and in the best possible way.

## How the system is delivered to the client:
1. Document to the Director:
We have created a guide to using the Admin app.
The document is attached:
2. Create an APK:
Since this is an internal organization that only they have a permission to access the application, we decided to create an APK file so users can transfer the file (through the WhatsApp or Emile), so by clicking the file you can install the app on the device.
This can disable all other users who have no premission to have access to the app.
In addition it's save an annual payment to an app store.

## Lessons and conclusions:

### Project-wide retrospective
* implementaion -
After the first meeting, we were sure that we should use Angular, because the practitioner of the course taught us this language as the programming language of the course, but after about three weeks of developing the code we realized that Angular did not meet our requirements , And that we must switch to another language - IONIC.
In this language, the creation of a website and an app that is supported on different platforms is much more convenient and efficient.
In his case, this lesson is very important because it has been stolen from us for a long time, which was significant during the overall development.
* Requirements -
 During our first meeting with the client, it was made clear to us what she expected the app to have.
 We did meet our requirements, but at the second meeting we showed her the product, she decided that the structure she chose was less "friendly" to the user, and that we had to change it (although it was made clear to her at the meeting that it might happen but she still insisted).
So we had to change the structure of the appellation again, which took a long time and energy from us.
* After talking to Eran at the presentation stage of iteration 3, it was explained to us that the tasks we set for ourselves in the finished etrations did not attract the next iteration, even if we did not finish the task (unlike the way we worked).
Although we have not experienced any problems, we understand that what can be achieved is failure to meet the customer's basic requirements (for example, continuing to design the app from iteration to iteration ,and leaving little time for its functionality).

### Data Security:
In our system the subject of information security is expressed in the login page (Validation of the user name and password) and the different permissions of each user type - accordingly each of the three types (manager, coordinator and explorer) a different page open, ans this according to customer requirements.
That is to say, in our case - the desired are also found.

### A general reference to the processes, methods and tools that you have worked on:
As we said earlier, we first wrote in the programming language - Angular and then, following the team's decision, we switched to an ionic programming language that is more efficient, convenient and user-friendly.
We also used Android Studio to add features that can not be implemented through the ionic, and to create an APK file through which the app can be installed on all devices.

### Discussion of the main topic of your choice of course content and how it is reflected in the project:
Staff:
Throughout the life of the project, we have been careful to maintain the values ​​of the team - to respect each other, without quarrels and disputes, 
and to always give a feeling and a comfortable atmosphere to each other.
On two main things that we learned in the course, we have best implemented ourselves:
A. Mutual help - At any time, when one of the staff members could not solve the problem and so on,
the team would always help him and help him overcome the obstacles.
B. Involvement - Throughout the project, all the members of the team knew each other - in what field they were involved, 
how they implemented the code (functionalism, algorithm selection, etc.).

## Team values
As a team, we managed to collaborate very well throughout the entire project.
For us, an important values were also respect and the ability to express yourself.
Overall we managed to maintain our work together in these ways.

