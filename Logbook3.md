# ASP.Net Web Applications
## Task 1 (4 marks) Scaffolding
 
Research and explain what ASP.NET Scaffolding is and why it is useful

ASP.NET Scaffolding is a code generation framework for ASP.NET web applications. You add scaffolding to your project when you want to quickly add code that interacts with data models. The code will generate will be basic CRUD view operations against your database, You can even edit or customise this auto-generated code according to your needs. This is a feature -available in VS2013 and onwards. The Scaffolding framework is a very useful way to quickly add code that interacts with data models, this, in turn, reduces time spent developing standard data operations within your project. 

## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-5.0#overposting)     
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-5.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view

[MVC Code Link](https://github.com/BNU-550/asp-mvc-contoso-LpSymons)

![MVC Screenshot](https://github.com/BNU-550/asp-mvc-contoso-LpSymons/blob/master/ASP-MVC-Contoso/Screenshots/StudentModules.png "Logo Title Text 1") 

[Razor Code Link](https://github.com/BNU-550/asp-razor-contoso-LpSymons/tree/master)

![Razor Screenshot](https://github.com/BNU-550/asp-razor-contoso-LpSymons/blob/master/ASP-RAZORCONTOSO/Screenshots/StudentModules.png "Logo Title Text 2") 

## Task 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.

Overposting is also known as a mass assignment it is an attack that is used on websites that use model-binding. It is used to set values on the server that a developer did not expect to be set. This is a very well known attack. It is used by sending data that was not expected and then the data can modify the state of the server. It occurs during the model binding phase of Razor Pages request. You can protect from this type of attack by adding extra attributes like [Bind], [BindNever] or [ModelMetadataType] to convince the model binder to ignore the field. You could also separate the input and output models so when the view is rendered the input model would only contain the Name property for example so isn't vulnerable to over posting.

## Task 4 (20 marks) – Sort, Filter, Paging and Group

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

-	Sorting students
-	Searching or filtering students
-	Paging the student results
-	Student statistics page

## Sorting Students


 
### Date Sort
![Sorting](https://github.com/BNU-550/asp-mvc-contoso-LpSymons/blob/master/ASP-MVC-Contoso/Screenshots/SortDate.png "Logo Title Text 3") 
![Sorting](https://github.com/BNU-550/asp-mvc-contoso-LpSymons/blob/master/ASP-MVC-Contoso/Screenshots/SortDate2.png "Logo Title Text 4") 
### Name Sort
![Sorting](https://github.com/BNU-550/asp-mvc-contoso-LpSymons/blob/master/ASP-MVC-Contoso/Screenshots/SortName.png "Logo Title Text 5") 
![Sorting](https://github.com/BNU-550/asp-mvc-contoso-LpSymons/blob/master/ASP-MVC-Contoso/Screenshots/Sortname2.png "Logo Title Text 6") 
### Name Search
![Searching Name](https://github.com/BNU-550/asp-mvc-contoso-LpSymons/blob/master/ASP-MVC-Contoso/Screenshots/NameSearch.png "Searching")
![Searching Name](https://github.com/BNU-550/asp-mvc-contoso-LpSymons/blob/master/ASP-MVC-Contoso/Screenshots/NameSearch2.png "Searching2")
### Paging 
![Paging](https://github.com/BNU-550/asp-mvc-contoso-LpSymons/blob/master/ASP-MVC-Contoso/Screenshots/NextPaging.png "Paging")
### Statistics
![Paging](https://github.com/BNU-550/asp-mvc-contoso-LpSymons/blob/master/ASP-MVC-Contoso/Screenshots/StudentStats.png "Stats")
### Code Screenshots
![Code](https://github.com/BNU-550/asp-mvc-contoso-LpSymons/blob/master/ASP-MVC-Contoso/Screenshots/SortCode.png "Stats")
![Code](https://github.com/BNU-550/asp-mvc-contoso-LpSymons/blob/master/ASP-MVC-Contoso/Screenshots/SortCode2.png "Stats")