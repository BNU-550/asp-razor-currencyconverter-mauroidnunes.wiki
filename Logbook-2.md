# ASP.net Web Apps Logbook 2

## Task 1 Razor Pages Movies (8 Marks)

Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:

ASP.NET Core 5.0 Razor Pages Movies Tutorial

Provide suitable evidence in the form of screenshots that you have:

1. Successfully created a Razor Pages App
2. Added a model
3. Scaffolded the model 
4. Added your 3 favourite movies

Screenshot your code and working UI where appropriate

https://github.com/BNU-550/asp-razor-movies-mauroidnunes

[Images]

https://github.com/BNU-550/asp-razor-movies-mauroidnunes/blob/main/razorpagesapp.png

https://github.com/BNU-550/asp-razor-movies-mauroidnunes/blob/main/model.png

https://github.com/BNU-550/asp-razor-movies-mauroidnunes/blob/main/scaffolded.png

https://github.com/BNU-550/asp-razor-movies-mauroidnunes/blob/main/favoritemovies.png

 
## Task 2 MVC Movies (8 Marks)

Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:

ASP.NET Core 5.0 MVC Movies Tutorial

Provide suitable evidence in the form of screenshots that you have:
1. Created an MVC App
2. Added a model
3. Scaffolded a model
4. Added your three favourite movies

Screenshot your code and working UI where appropriate

https://github.com/BNU-550/asp-mvc-movies-mauroidnunes

[Images]

https://github.com/BNU-550/asp-mvc-movies-mauroidnunes/blob/main/webapp.png

https://github.com/BNU-550/asp-mvc-movies-mauroidnunes/blob/main/model.png

https://github.com/BNU-550/asp-mvc-movies-mauroidnunes/blob/main/scaffold.png

https://github.com/BNU-550/asp-mvc-movies-mauroidnunes/blob/main/movies.png

## Task 3 Razor Pages Contoso (10 marks)

Complete Step 1 of the ASP.NET Core Razor Pages tutorial here:

ASP.NET Core 5.0 Razor Pages Contoso Tutorial 

Provide suitable evidence in the form of screenshots that you have:

5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

https://github.com/BNU-550/asp-razor-contoso-mauroidnunes

[Images]

https://github.com/BNU-550/asp-razor-contoso-mauroidnunes/blob/main/webapp.png

https://github.com/BNU-550/asp-razor-contoso-mauroidnunes/blob/main/model.png

https://github.com/BNU-550/asp-razor-contoso-mauroidnunes/blob/main/scaffold.png

https://github.com/BNU-550/asp-razor-contoso-mauroidnunes/blob/main/database.png

## Task 4 MVC Contoso (10 marks)

Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:

ASP.NET Core 5.0 MVC Contoso Tutorial 

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database 

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

[INSERT A LINK TO YOUR GITHUB CODE HERE]
[INSERT SCREENSHOTS HERE WHICH INCLUDE YOUR NAME]

## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

[The Entity Framework approach reduces the amount of maintenance needed for data-oriented applications, as it allows developers to program in an application model instead of directly into a relational storage framework.]

## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 
- Database First
[It is an approach which allows the Entity Framework that is built into Visual Studio toto automatically generate a data model consisting of properties and classes that correspond to usual database items such as columns and tables. This only happens if a database is already available. Furthermore, EF provides a display that is used to edit where the XML is saved.]
- Model First
[If no database is found, a model can be created by using the embedded EF. Once said model is completed, new data defition language statements can be created in order to generate a database, with its models and mapping being stored in the same way that Database First is stored.]
- Code First
[If there is an existing database, Entity Framework tools can will create classes and attributes that correspond to the tables and columns that already exist. If there is no database, classes and attributes that act like tables and columns may be created. Furthermore, if this approach is used, Code First Migrations can be used to automate the process of transfering the database schema to the production side.]

(Reference: https://msdn.microsoft.com/en-us/library/ms178359.aspx#dbfmfcf)

## Question 7 (2 mark): 

Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?

[In reality, we are using both approaches, as ASP.NET is about building web applications (client-side) while inserting data to enable error messages to be displayed (server-side). In this case, both HTML and C# are used.]