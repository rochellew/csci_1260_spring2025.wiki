# Digital Tome of Magical Flora & Fauna

> 🧙 "Greetings, intrepid developer! You have been chosen for a task of the utmost importance. A nameless traveling explorer has documented some of their *incredible* discoveries; creatures and plants possessed of great magical abilities. 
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

## Step 1: Create a New Solution and *Blazor* Project

1. Open Visual Studio and navigate to the screen to create a new project. 
2. When selecting the project type, choose *Blazor Web App*, and click 'Next'.

> 🧙 *Wizard Wisdom*: A **Blazor Web App** is a new project type as of .NET 8 that combines the best of Blazor Server and Blazor WebAssembly into a single application type. 

3. On the next screen, we are going to name both the **project** and  the **solution** different things for sake of clarity. Name your project `TomeBlazorProject` and name your solution `TomeSolution`. 
    * Choose a good storage location on your computer for your work in the *Location* field. 
    * Make sure that the checkbox labeled 'Place solution and project in the same directory' is **NOT checked**.
4. The next screen gives us some additional control over how this Blazor project will be created. We can choose the version of .NET, an authentication type, etc. Make sure you're using the latest version of .NET you have installed (likely `.NET 9.0`). Do not change any other field **except** for ensuring the checkbox labeled 'Include sample pages' is **NOT checked**.

## Step 2: Create a *Class Library* Project

Assuming you have followed the instructions so far, you should now see a newly-created project and solution in the Visual Studio workspace. The Solution Explorer, likely located on the right side of your screen, shows you all of the projects inside of whatever solution you have opened. 

> 🧙 *Wizard Wisdom*: Make sure that you're opening the `.sln` file when you're working on these projects (double-click it in File Explorer or open via Visual Studio's interface) as you will not be able to take advantage of the tools Visual Studio offers when working with projects if you fail to do so.

We now want to create a **second project** as part of the solution. This second project will be a class library that will contain all of our model classes used in the Blazor application. 

> 🧙 *Wizard Wisdom*: It is always a good idea to separate your code in ways that make sense for the given scenario; here, we are going to use some object-oriented programming to simulate a virtual book of creatures and plants. As such, it makes sense to put all of the classes and interfaces (known as models) in a separate project to keep our work organized and clean. 


1. Right-click on the solution in the Solution Explorer (should be called `TomeSolution`) and select `Add` -> `New Project...`. This will take you the project creation screen.
2. Choose *Class Library* for the project type and click 'Next'.
3. On the next screen, name this project `TomeLibraryProject` and click 'Next'.
4. On the next screen, make sure the latest .NET version is selected and click 'Create'.

Your solution explorer should now show two projects as part of the `TomeSolution` solution: `TomeBlazorProject` and `TomeLibraryProject`. 

> 🧙 *Wizard Wisdom*: Just because we have created a new class library does NOT mean that our Blazor project can access it. We need to add something called a **project reference** to our Blazor project in order to make that happen. And, as luck would have it, I am going to help you do that next!