# ASP.Net Software Tools

## Question 1 (12 marks) – Explain Git
1. What is it?
2. What is commit, push and pull
3. What is a clone
4. What is branching
5. What is a pull request
6. What is an Issue

Answer)
1. Git is a version control system that lets you manage and keep track of your source code history, Git basically takes a picture of what all your files look like at that moment and stores a reference to that snapshot, if files have not changed, Git doesn’t store the file again, just a link to the previous identical file it has already stored.

2. The git commit command captures a snapshot of the projects currently staged changes. Committed snapshots can be thought of as safe versions of a project. Git will never change them unless you explicitly ask it to. Once git has been commanded to commit it will ask for a commit message to identify that particular commit which will be shown next to that particular commit for reference.

3. Git clone is a Git command-line utility that is used to target an existing repository and create a clone, or copy of the target repository. This allows you to find a repository that you would like to clone locally for example and take a copy of it and save it locally on your system so you can run/edit the repository.

4. Branching creates a pointer for that branch to a specific commit so when you save your code it will be pointed to that branch for example "Test" this will ensure that the code sits in that branch. You can have multiple branches for one repository so you may have your "Test" branch then when you're happy with your code you can then push it to your "Main" branch for example.

5. The git pull command is used to fetch and download content from a remote repository and immediately update the local repository to match the content. This will allow you to update your project locally from a remote service. To do this you must have already linked a local repository to a remote repository in order to be able to pull down a project.

6. GitHub Issues is a tracking tool that is integrated with your GitHub repository. This allows you to track your work by putting issues on specific areas of a project or commit and flag an issue for later reference or other users of the repository. This will clearly show at what point someone has identified an area and allow them to type a message explaining the issue or any points they wish to raise. This is a clear way to provide feedback.

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

Minification is the process of minimizing code and markup in your web pages and script files. It is useful as it reduces load times and bandwidth usage on websites it does this by removing whitespace and renaming variables to their shortest possible name, thereby removing the excess. But doing this it reduces the file size taking less time to download therefore speeding up the process.

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Bootstrap is a free and open-source front end development framework for the creation of websites and web apps. it is useful as it's very easy to use with a basic knowledge of HTML and CSS, it also facilitates users to develop responsive websites allowing them to be viewed on mobile and desktop for example. It's also versatile being compatible on most browsers. It has loads of documentation and design templates you can copy into your projects like buttons, tables, image carousels and many more. The Bootstrap Grid System is used for layout, specifically Responsive Layouts, this is based on 12 columns.

## Question 4 (2 mark) – User Sign Up and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

It would not be advantageous to create your own login system as Microsoft provide this for you when you create a project you can select authentication and individual user accounts. All the documentation is already online to follow as well, so you could even add authentication as well to the project. As this is already provided and is very high quality it wouldn't make sense to spend a lot of time developing your own login system.

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

It is a C# laugnaue element, Details can be created with a nullable integer as well as a normal integer value. This simply allows the flexibility of details to contain nothing or Null.

## Question 6 (8 marks) – demonstrate your understanding of MVC

a) Explain the different roles of Models, Views, and Controllers in the MVC paradigm. 
b) Where should your business logic predominantly reside (Models, Views, or Controllers)?
c) Can you use C# code in your Views? (yes/no – and then explain)
d) Explain the MVVM design pattern used by Razor Pages


a) 
1. An MVC model contains all of your application logic that is not contained in a view or a controller. The model should contain all of your application business logic, validation logic, and database access logic. 

2. A view contains the HTML markup and content that is sent to the browser. A view is the equivalent of a page. A view should contain only logic related to generating the user interface.

3. A controller is responsible for controlling the way that a user interacts with an MVC application. A controller contains the flow control logic for an MVC application. A controller determines what response to send back to a user when a user makes a browser request.

b) Business Logic goes to the Model part in MVC. The role of the Model is to contain data and business logic.

c) Yes you can write C# in views as the razor views support C# code. 

d) TheModel-View-ViewModel pattern is a simple and effective set of guidelines for designing and implementing an application. It allows you to create a strong separation between data, behaviour, and presentation, making it easier to control.