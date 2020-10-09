### Name: Rupa Sri Doppalapudi
### Lesson7: MEAN Stack
### Lesson Overview:In this lesson, learned about MongoDB, Express.js, NodeJS, and MEAN stack.
### Programming elements:MongoDB, Express.js, Node.js,and MEAN stack

### In Class Programming (ICP):
In the above use case, implement update and delete functionality (user should able to update the book details and delete the book from the database)

First, downloaded mongo db and as the version is greater than v12 used command npm 'install node-sass' and then installed node modules using command 'npm install'. From the source code, downloaded the angular script for library management system. In books.js router, implemented update and delete functionality for the books by using the index as reference. Started node server using command: 'npm run start' and navigated to localhost (http://localhost:3000/) to display and interact with the application. The code and oupute for update and delete functionality is as follows,

### **Code:**
**npm run start --> package.json(./bin/www) --> app.js --> book.js**

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP7/documentation/1_code.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP7/documentation/2_code.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP7/documentation/3_code.png)

app.js --> dist/mean-angular6 --> index.html --> main.ts --> app.module.ts --> from here it navigates to the respective components 
when click on edit button, navigates to book-edit.component

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP7/documentation/5_code.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP7/documentation/6_code.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP7/documentation/7_code.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP7/documentation/8_1css.png)

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP7/documentation/8_2css.png)

### Output:
The output is as follows,

Click on 'ADD BOOK' button,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP7/documentation/9_output.png)

Click on 'save' button,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP7/documentation/10_output.png)

Click on 'edit' button,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP7/documentation/11_output.png)

Do the respective changes to the record and click on 'UPDATE' button,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP7/documentation/12_output.png)

The recorded is updated,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP7/documentation/13_output.png)

Go to home/book list screen,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP7/documentation/14_output.png)

Select a record and click on delete button,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP7/documentation/15_output.png)

The respective record is deleted from the book list,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP7/documentation/16_output.png)

The respective record is also deleted from the database,

![](https://github.com/rupadoppalapudi/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_ICP7/documentation/17_output.png)
