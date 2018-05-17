For this unit, you will learn how to create a Google Firebase database, set it up with a web-based project, and learn to post to and read from the database.

## Task 1
### Understanding Firebase
For this task, watch the two videos below and get acquainted with how Firebase works. Then complete the 
[Introduction to Firebase](https://www.youtube.com/watch?v=O17OWyx08Cg)
[Watch coders explain and use firebase](https://www.youtube.com/watch?v=VTkM5BbnslU)
[Firebase Realtime Databases](https://www.youtube.com/watch?v=U5aeM5dvUpA)

[Click here](https://goo.gl/forms/UBOJuxwMmSAsNBdF3) to take this task's assessment

## Task 2
### Setting up your first Firebase Realtime Database
For this task:
1. Follow the instructions in [this video](https://www.youtube.com/watch?v=k1D0_wFlXgo) to set up your first Firebase database.
2. Make sure you select a Realtime database
3. Create a database that organizes contacts by Name, Last Name, and Phone Number. It should look like this: [CLICK HERE](https://ibb.co/mo8Wyn)
4. Create at least 5 contacts
5. Take a screenshot of your database, upload it to [imgbb](https://imgbb.com/), and submit it through the following [Google Form](https://docs.google.com/forms/d/e/1FAIpQLSfdwzYUMYaob6-Aj6dfRn3uvY3bC_IQdlmNHwlrXEhfcqkAkA/viewform?usp=sf_link). Make sure that you expand at least one of your contacts is expanded fully the structure of your database can be seen.

## Task 3
### Making requests to the database
For this task:
1. Create a new Github project. Run that project locally from your htdocs.
2. Click on "Project Overview" and then on "Add Firebase to your web App" to get the code to set up your firebase in codepen.
3. Make sure you place the script with the src="" at the bottom of your HTML
4. Place the firebase config variable and initialize code (inside of the <script></script> tags) into your JS section of your codepen. 
5. Use the [following video](https://www.youtube.com/watch?v=noB98K6A0TY) to figure out how to get the database's contents into your program. You only need to be able to log all of your requested data to the console.
6. Upload your project to Github when you are done. Submit the Github link through [the following form](https://docs.google.com/forms/d/e/1FAIpQLScQQzJkk8ugSngkum3ReeVOteapJ58QSXC533ilVc-bSYxNdQ/viewform?usp=sf_link)

## Task 4
### Displaying information to your page
For this task:
1. Fork your Github project from before.
2. Instead of logging your information to the console, parse the objects returned from your database and display all of the contacts from your database onto a Bootstrap-styled table. [This video](https://www.youtube.com/watch?v=HdFYtHJDGd8) will help refresh your memory on how to do this.
3. Once the information is displayed, copy the link of your Github project into [this form](https://docs.google.com/forms/d/e/1FAIpQLSf-L6lM_NctdKqaUh-9K65B8_Kvu_A-IeoC-908hPYegalwNQ/viewform?usp=sf_link).

## Task 5
### Posting information to Firebase
For this task:
1. Fork your the project from Task 4 into a new branch on Github.
2. Create three input boxes (one for first name, last name, and phone number respectively) on the page and give them id's.
3. Make sure to create a button that stores all of the information from the input boxes into a variable
4. Watch the following tutorial about how to post information to the database. Create a function that posts information to the database and then call that function within the submit button to post to the database. Here is some reference code for how to post to a database:

`function writeNewMessage(fName,lName,phone) {`
  `firebase.database().ref('/'+contacts.length).set({`
    `firstName: fName,`
    `lastName: lName,`
    `phone: phone,`
  `});}`

5. Check to make sure that any contact information you enter into your page actually posts to your database. Once it works, submit the link to the Github Project in [this form](https://docs.google.com/forms/d/e/1FAIpQLSd1dw60ZStLMhT8fjmnhMM2nk8q664FbdMYh1XiCiMFmx-tCQ/viewform?usp=sf_link)

## Task 6
### Updating a current contact
1. Fork your the Github project from Task 5 into a new branch.
2. Let's imagine someone's phone number changed. Create a way for people to select a contact from the database, change their name or change their phone number. 
3. For this task, you'll first need to create a dropdown of all of the contacts in your database.
4. Populate that dropdown with the names of people in your database. You'll need a loop to cycle through the data from your database to find the index of the person your user selected.
5. Create an option for the user to choose whether to update their name, last name, or phone number. 
6. Create a function that updates the database with the information selected by the user. Use [this documentation](https://firebase.google.com/docs/database/web/read-and-write?authuser=1#update_specific_fields) as your guide.
7. When you have finished, turn in the Github link to your finished product [here](https://docs.google.com/forms/d/e/1FAIpQLSfwnUGLjogaQsOluI724vCnt7R2aAW0GBxLM4SFVm9IX961lA/viewform?usp=sf_link).

# Project 1
### Create a dictionary
For this project, we want you to create a dictionary of at least 20 terms with their definitions or a dictionary that translates at least 20 terms and their translations in a foreign language. Make sure there is a search option for terms in English and in the foreign language if you make a foreign language dictionary. If it is a regular dictionary, just be able to search the regular word. 

Also create input field for users to contribute to the database.

As a bonus, figure out how to do automatic completion with terms.

# Project 2
### Create a chat app
For this project, create a project where students are able to send messages from one user to another. The application must:
1. Be able to choose which user you send a message to
2. Display the chat between you and the user you've chosen

As a bonus, figure out how to edit chats in the chat list.