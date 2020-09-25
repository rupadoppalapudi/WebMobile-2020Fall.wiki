### Name: Rupa Sri Doppalapudi

### Lesson Overview:
Importance of Angular and elements of Angular (components, string interpolation, property binding, event, and two-way data binding, NgModules, and directives)

Programming elements:Angular (components, string interpolation, property binding, event,and two-way data binding, NgModules,and directives)

### In Class Programming (ICP):
### 1.To-do application:
**Develop a basic to-do listapplication using Angular (not AngularJS)elements which are discussed and used in Use Case**
### 2.Countdown Timer:
**Develop a basic countdown timerapplication using Angular (not AngularJS)elements discussed and used in Use Case. The objective of the Countdown Timer is to provide a continuously decrementing display of the months, days, hours, minutes, and seconds to a user-entered event.**
**If possible, combine both the To-do and Countdown Timer in a single application.**

In this ICP, I have have combined both the tasks(1 and 2) into a single application. 
First I have created a new directory named todo_timer in app module and then in side it created an component named todo_timer. In HTML, TS and CSS files of todo_timer component, I have written the logic to get the to-do list combined with countdown timer.

Used HTML for designing the web page, CSS for styling and typescript to determine the behavior of the app. In the typescript I have written the code to start (when Save Todo button clicked) and stop (when selected the checkbox) the countdown timer and given inputs to the todo list and delete them.

### Code:

### TypeScript Code:

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP5/documentation/1_1code.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP5/documentation/1_1code.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP5/documentation/1_2code.png)

### HTML Code:

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP5/documentation/1_3code.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP5/documentation/1_4code.png)

### CSS Code:

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP5/documentation/1_5code.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP5/documentation/1_6code.png)

### Output:

When we run application using the command ng serve, we will get the following output,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP5/documentation/1_7output.png)

When we enter text for to-do in the input field provided and select the due date and time and click on Save Todo button, the countdown timer on the page provides a continuously decrementing display of the months, days, hours, minutes, and seconds for each user-entered to-do task individually.The output is as follows,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP5/documentation/1_8output.png)

When the user clicks on delete button of the task, the respective task will get deleted as follows,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP5/documentation/1_9output.png)

When the user selects the checkbox once the task is done, the task status is shown as Done and counter time will be freezed as follows,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP5/documentation/1_10output.png)