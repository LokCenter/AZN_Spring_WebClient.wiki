## CONTENTS

  <ol>
    <li><a href="#axios">Axios</a></li>
    <li><a href="#momentjs">MomentJS</a></li>
    <li><a href="#jquery">jQuery</a></li>
    <li><a href="#timepicker.js">timepicker.js</a></li>
    <li><a href="#sweetalert2">sweetalert2</a></li>
    <li><a href="#daypilot">Daypilot</a>
      <ul>
        <li><a href="#changes">Changes</a></li>
      </ul>
    </li>
  </ol>

## Axios
[Axios](https://axios-http.com/docs/intro) is a popular JavaScript library that provides a simple and efficient way to make HTTP requests from a web browser. It is commonly used in modern web development for performing AJAX (Asynchronous JavaScript and XML) requests, which allows for updating parts of a web page without requiring a full page refresh.

Axios is built around a Promise-based API, which makes it easy to handle asynchronous requests and manage responses in a clean and concise manner. When making a request with Axios, you can use the .then() method to handle the response or the .catch() method to handle errors.

#### Example:

```javascript
axios.get('https://jsonplaceholder.typicode.com/posts/1')
  .then(function (response) {
    // handle success
    console.log(response.data);
  })
  .catch(function (error) {
    // handle error
    console.log(error);
  });
```
In this example, the .then() method is used to handle the success case, and any errors that occur during the request will be caught by the .catch() method at the end of the chain.

## MomentJS

[MomentJS](https://momentjs.com/) is a JavaScript library that provides a simple and efficient way to work with dates and times in JavaScript. It offers a variety of methods for parsing, validating, manipulating, and formatting dates and times in a consistent and easy-to-use API. MomentJS can simplify and streamline your JavaScript code when working with dates and times, and help you avoid common pitfalls and edge cases that can arise when working with these types of data.

## jQuery

[jQuery](https://jquery.com/) is a fast, small, and feature-rich JavaScript library designed to simplify client-side scripting of HTML. jQuery simplifies the process of manipulating HTML documents, handling events, animating elements, and communicating with a server.

## timepicker.js
https://github.com/jonataswalker/timepicker.js/

## sweetalert2
https://sweetalert2.github.io/

## Daypilot
[DayPilot](https://javascript.daypilot.org/open-source/) Lite is a free and open-source version of DayPilot - a library of calendar/scheduler UI components. It can help you build calendar, scheduling, project management and resource booking applications.

### Information
Version: 2022.2.384-lite
License: [Apache Software License 2.0](http://www.apache.org/licenses/LICENSE-2.0)

### Changes:
* Added the functionality to change the barcolor on events displayed in the calendar.