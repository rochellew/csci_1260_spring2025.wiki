# Digital Tome of Magical Flora & Fauna

> "Greetings, intrepid developer! You have been chosen for a task of the utmost importance. A nameless traveling explorer has documented some of their *incredible* discoveries; creatures and plants possessed of great magical abilities. 
> 
> Through these hallowed tutorials, you will create a digital application using the fabled Microsoft Blazor framework to catalogue these organisms. Consult these guides as your knowledge grows over the next few weeks, as new tasks will be laid before you. 
>
>Best of luck!"

<p align = "center">
<img src="https://github.com/user-attachments/assets/73ef002b-aa6b-4a07-a9da-c4d317e1900e" width = 100 alt="NPC art by William H. Rochelle">
</p>

# Task 1 - Setting Up the Project

For your first task, we will be performing a simple setup of a blank Blazor application. The steps below will describe what you should do, as well as explain what the various components of a .NET project are. 

Before you begin, take some time to familiarize yourself with the information listed below. 

* A `.sln` file (the **solution** file) is used by Visual Studio. Its purpose is to hold several projects together, not unlike a 3-ring binder can hold several writing projects or notes. 
    * You open the `.sln` file when you want to work on the whole application in Visual Studio.
    * In this walkthrough, your solution will include:
        * The Blazor project
        * A class library
* A `.csproj` file (the **C# project** file) is essentially a blueprint for a specific project inside the solution. Metadata about the project(s) are located in this file. 
    * Visual Studio can use the `.csproj` file to build the project. 
        * What files to include
        * Which NuGet (external) packages to use
        * Which .NET version to use
    * Each project in a given solution will have its own `.csproj` file. For example, in this walkthrough, your solution will have two projects:
        * The Blazor project
        * A class library


