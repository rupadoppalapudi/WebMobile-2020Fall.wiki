## Name: Rupa Sri Doppalapudi
## Mobile_Lesson5: Working with SQLite and Firebase
### Lesson Overview:
In this lesson, we are going to discuss SQLite and Firebase databases.
### Programming elements:
SQLite, Firebase,and CRUD operations in both databases
### In Class Programming (ICP):
### SQLite: 
1. Open the use case SQLite provided in the source code and understand how the control flows from source code to UI
2. Add the following functionality to the app:
* deleting employee or employer details
* Updating employee details
### Firebase:
1. Open the use case 'Firebase'provided in source code and understand how the control flows from source code to UI
2. Add  the following functionalities to the app:
* Log out
* Delete feature

### Source code:
### Task_1: SQLite:
Created an SQLite application to display employee and employer details. Added the functionalities of deleting employee or employer details and Updating employee details to the application. The source code is as follows,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Code1_3.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Code1_4.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Code1_5.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Code1_6.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Code1_7.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Code1_8.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Code1_9.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Code1_10.png)

### Output:
The output is as follows,

The home screen of the application is as shown below,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Output1_1.png)

On selecting the employer button on the home screen, it navigates to the following screen where user can enter the employer details,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Output1_3.png)

The record is saved by clicking on the 'SAVE' button and displayed to the user upon clicking the 'SEARCH' button.

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Output1_4.png)

The record details entered can be updated by clicking on the 'UPDATE' button.

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Output1_5.png)

Once the record is updated, the success message can be shown as mentioned below,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Output1_6.png)

The record can be deleted upon clicking the 'DELETE' button. Once the record is deleted, the success message can be shown as mentioned below,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Output1_7.png)

On selecting the employee button on the home screen, it navigates to the following screen where user can enter the employee details,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Output1_8.png)

The record details entered can be updated by clicking on the 'UPDATE' button. Once the record is updated, the success message can be shown as mentioned below,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Output1_9.png)

The employee record can be deleted upon clicking the 'DELETE' button. Once the record is deleted, the success message can be shown as mentioned below,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Output1_10.png)

### Task_2: Firebase:
Created an Firebase application to signup or sign-in the user. Added the functionalities of logout and delete the user account to the application. The source code is as follows,

Created Firebase project ICP5. Downloaded and updated the respective JSON file (google-services) in the application as mentioned below,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/code2_0.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/code2_1.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/code2_2.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/code2_3.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/code2_4.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/code2_5.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/code2_6.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/code2_7.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/code2_8.png)

In the firebase, for the authentication sign-in method, Email/password is enabled as shown below,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/code2_9.png)

### Output:
The output is as follows,

The home screen of the application is as shown below,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Output2_1.png)

On selecting the sign up option on home screen, it navigates to the following screen where user can enter the details and click on 'CREATE ACCOUNT' button. The user gets updated in the Firebase Authentication users upon refreshing.

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Output2_2.png)

Upon clicking the 'SIGN IN' button on home screen, it navigates to the following screen where user can enter the details and click on 'SIGN IN OR REGISTER' button.

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Output2_3.png)

Enter the name and phone and click on 'SAVE' button.

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Output2_4.png)

The user details gets updated in the Firebase Realtime database and also in the mobile application as shown below,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Output2_5.png)

 Upon clicking the 'LOGOUT' button, the user will be logged out and navigated to the sign in screen. The success message can be seen as mentioned below,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Output2_6.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Output2_7.png)

Upon clicking the 'DELETE USER' button, the user will be deleted and navigated to the home screen. The success message can be seen as mentioned below,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Output2_8.png)

The user gets deleted in the Firebase Authentication users also ( can be seen upon reloading the users) as shown below,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Mobile_ICP5/Documentation/Output2_9.png)
