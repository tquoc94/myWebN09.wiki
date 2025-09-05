# story 1 
PHP starts with an opening tag and ends with a closing tag to separate PHP code from HTML.

Variables in PHP are declared using a dollar sign and do not require explicit data types.

Constants are declared to store fixed values that do not change during program execution.

PHP supports various basic data types such as strings, integers, floats, booleans, arrays, objects, and null values.

To display output in the browser, PHP uses simple commands to print text or variables.

PHP provides operators to perform arithmetic operations, value assignment, comparisons, and logical expressions.

Conditional statements in PHP are used to evaluate conditions and execute different logic based on the result.

Loops are used to repeatedly execute a block of code as long as a condition is true.

Functions in PHP allow grouping of reusable code that performs a specific task.

Arrays are used to store multiple values in a single variable and can be indexed or associative.

PHP supports object-oriented programming with concepts like classes, objects, properties, and methods.

External files can be included in a PHP page to reuse code and structure the program more efficiently.

# story 2 
Conditional statements in PHP, such as if, else, and elseif, are used to make decisions based on whether a condition is true or false.

Switch statements are used when there are multiple possible values for a variable, allowing for cleaner multi-condition checks.

Loops help repeat blocks of code multiple times. Common loops in PHP include for, while, do-while, and foreach.

The for loop is used when the number of iterations is known or controlled with a counter.

The while loop continues to execute a block of code as long as a specified condition remains true.

The do-while loop runs the block at least once before checking the condition, making it slightly different from a regular while loop.

The foreach loop is specifically used to iterate through each element in an array, especially associative arrays.

Break statements are used to exit a loop or switch statement early when a condition is met.

Continue statements skip the current iteration of a loop and move to the next one.

Control structures help organize program logic, reduce code repetition, and increase readability and efficiency.

# story 3
Methods in PHP are functions defined inside a class and are used to define behaviors or actions for objects created from that class.

A method is called using the object name followed by the arrow operator and the method name.

Public methods can be accessed from anywhere in the program.

Private methods can only be accessed from within the class itself.

Protected methods can be accessed within the class and by child classes (inheritance).

Methods can accept parameters and return values, just like regular functions.

The __construct() method is a special method known as a constructor, which is automatically called when an object is created.

Methods help in organizing code, promoting code reuse, and supporting the object-oriented structure of applications.

Inheritance allows a child class to inherit methods from a parent class, promoting extensibility.

Method Overriding occurs when a child class defines a method with the same name as one in the parent class to change its behavior.

# story 4
PHP (Hypertext Preprocessor) is a popular server-side scripting language used to build dynamic and interactive web applications.

It runs on the server, processes user requests, and generates HTML content that is sent to the client’s browser.

PHP is especially known for its easy integration with databases like MySQL, making it ideal for applications that require storing and retrieving data.

It allows developers to create user login systems, forms, shopping carts, dashboards, and more.

PHP supports session management and cookies, which are essential for tracking user activity and maintaining login states.

It works seamlessly with HTML, CSS, and JavaScript, enabling full-stack web development.

PHP frameworks like Laravel, Symfony, and CodeIgniter provide structure, security, and efficiency for larger projects.

It is open-source, widely supported, and has a large community with plenty of resources, libraries, and tools.

PHP enables rapid development due to its simplicity and a wide range of built-in functions.
 ![download](https://github.com/user-attachments/assets/a398c370-ab05-48b6-92bf-8a12e8b8d59c)

With continuous updates, modern PHP (especially when combined with frameworks) supports secure, scalable, and robust web applications.
# the 3rd sprint task
## user story 4 : route
Route::get('/hienthiSinhvien', 'App\Http\Controllers\SinhvienController@hienthiSinhvien');
Điều khiển / định tuyến bộ điều khiển (controller) thực hiện gửi dữ liệu (mdel) ra bộ hiển thị ( vierw )
## user story 5 : controller
### nội dung 
xử lí logic công việc giữa dữ liệu ( model ) và giao diện (view)

code : 
sinhviencontroller
Path: App\Http\Controllers\SinhvienController
php artisan make:controller SinhvienController

<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class SinhvienController extends Controller
{
    public function hienthiSinhvien(){

        return(view('', compact('')));
    }
}

## user story 6 : view
View là thành phần giao diện người dùng (UI) của ứng dụng web – nơi hiển thị dữ liệu cho người dùng, thường là dưới dạng HTML, có thể kết hợp với CSS, JavaScript 
code : 
.. 
..