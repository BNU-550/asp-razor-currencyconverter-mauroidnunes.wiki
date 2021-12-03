# ASP.Net Web Applications
## Task 1 (4 marks) Scaffolding
 
Research and explain what ASP.NET Scaffolding is and why it is useful

[INSERT ANSWER HERE]

## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-5.0#overposting)     
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-5.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view

[INSERT LINKT TO YOUR CODE REPOSITORY HERE] [INSERT YOUR SCREENSHOT HERE]

## Task 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.

[Over posting refers to an attack used on websites that involve some sort of model-binding to a request. It is used to set values on the server that a developer did not expect to be set. It typically occurs during model binding as part of MVC. Different ways to protect against it are: using BindAttribute on the action method, as it allows us to whitelist only those properties which should be bound from the incoming request; using Editable or BindNever on the model, as these data annotations are often used to provide additional metadata on a model for both generating appropriate markup and for validation; using two different models, instead of trying to retroactively fit safety to our models; or by simply using a base class, as there may be common properties. This approach keeps the models safe from mass assignment attacks by using different models for model binding and for View generation.]

## Task 4 (20 marks) – Sort, Filter, Paging and Group

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

-	Sorting students
-	Searching or filtering students
-	Paging the student results
-	Student statistics page

[INSERT LINKT TO YOUR CODE REPOSITORY HERE] [INSERT SCREENSHOTS HERE]