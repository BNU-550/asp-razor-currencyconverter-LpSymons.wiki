# ASP.NET Web Applications
Logbook 1 (Unit 2)


### Task 1 (4 marks)

Create a simple Razor Pages script that lets a user enter their name and email address into input fields, press a button, and then a message which displays their name should appear. See Unit 2 slides for the relevant walkthrough. 

Make sure that your form can only accept a valid email address, and displays a suitable error message if no name
is entered. 

## Code Link
(https://github.com/BNU-550/asp-razor-currencyconverter-LpSymons/blob/master/Pages/Index.cshtml)  
## Code Link
(https://github.com/BNU-550/asp-razor-currencyconverter-LpSymons/blob/master/Pages/Index.cshtml.cs)

## ScreenShot 1
<img src ="https://github.com/BNU-550/asp-razor-currencyconverter-LpSymons/blob/master/ScreenShots/App01%20Email%20Screenshot.png"/>
##ScreenShot 2
<img src ="https://github.com/BNU-550/asp-razor-currencyconverter-LpSymons/blob/master/ScreenShots/App01%20Email%20Screenshot%202.png"/>

### Task 2 (4 marks)

Implement a simple currency convertor script using Razor Pages.  You may hard-code the exchange rate into the script. 

## Code Link
(https://github.com/BNU-550/asp-razor-currencyconverter-LpSymons/blob/master/Pages/CurrencyConverter.cshtml

## Code Link
(https://github.com/BNU-550/asp-razor-currencyconverter-LpSymons/blob/master/Pages/CurrencyConverter.cshtml.cs)

## ScreenShot 1 
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-LpSymons/blob/master/ScreenShots/App01%20Converter%201.png"/>

## ScreenShot 2
<img src="https://github.com/BNU-550/asp-razor-currencyconverter-LpSymons/blob/master/ScreenShots/App%2001%20Converter%202.png"/>

## Question 3 (2 markS)

Explain the difference between client-side code and server-side code?

Client-Side code is what the users see when they interact with a website page, this code is executed on the client's web browser. Client-side refers to where the processes run (client-side).

Server-Side Code is executed on a server, this provides connectivity to databases and allows for the exchange of data from databases to provide you with services. This information has to be requested from the server and database then the response is sent to the user. 


## Question 4 (2 marks)
What is the purpose of a database in a web application?

A database would be able to sort, filter, search and present information based on the request from the Web application and user. This also allows data access to authorized users.


## Question 5 (4 marks)
Discuss the differences and similarities between ASP.NET Web Forms and ASP.NET Core Razor pages and explain why Razor Pages is more appropriate for modern web application development compared to Web Forms (Include at least 2 references and write at least 200 words)

Web Forms was released nearly two decades ago (2002) this at the time enables developers to code against a model of web controls consistent encapsulated objects. This was a big step in web development at the time. Currently, Microsoft support policy updates do not include web forms at all so new tools development won't support it and new programmers will not be studying it. Any new features will not be implemented either therefore not making it a viable option for future web development. (Matthew Macdonald, 2020)

The major difference in Web forms compared to Razor is that Razor is multi-platform making it much more accessible than Web forms which is Microsoft only, Microsoft launched the .net lighter-weight framework designed to have no dependencies on Windows so that it can work on other platforms.  (Seng, 2020) When 2.0 ASP.NET launched this included a new page centric development model called razor pages. This makes use of the easy to learn Razor templating syntax, you don't need to know everything about MVC in order to work with Razor pages. Razor Pages is the natural successor to web forms. (Mike Brind, 2019)

The disadvantage of Web Forms is each control has a view state which is a hidden control on the webform that remembers the controls state and executes the control events on the server-side, this is a major hit on performance in some cases. The concept is server-driven which does not align very well with today's paradigm, where developers want to perform much of their code on the client side. (Okta, 2016)

Due to the lightweight framework of Razor and the modular advantage and is easy to learn to use. Compared to Web forms Razor pages maintain a strict separation between the markup and page model. This lack of separation in Web forms made unit testing difficult and in many violated the separation of concerns principle. (Jrob5756, 2020)

References
Jrob5756, 2020. Comparing ASP.NET Core Razor Pages with MVC. [Online] 
Available at: https://espressocoder.com/2020/09/01/comparing-asp-net-core-razor-pages-with-mvc/
[Accessed 11 10 2021].
Matthew Macdonald, 2020. Did ASP.NET Web Forms Need to Die?. [Online] 
Available at: https://medium.com/young-coder/did-asp-net-web-forms-need-to-die-4b7bce958aaa
[Accessed 11 10 2021].
Mike Brind, 2019. Razor Pages: the Natural Successor to Web Forms. [Online] 
Available at: https://www.telerik.com/blogs/razor-pages-the-natural-successor-to-web-forms
[Accessed 11 10 2021].
Okta, 2016. Has ASP.NET Core Killed Web Forms?. [Online] 
Available at: https://stormpath.com/blog/dotnet-core-killed-web-forms
[Accessed 11 10 2021].
Seng, E., 2020. Web Forms in the Age of .NET 5+: Planning for the Long Term. [Online] 
Available at: https://blog.inedo.com/dotnet/net5-web-forms
[Accessed 11 10 2021].





