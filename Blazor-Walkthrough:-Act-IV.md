# Digital Tome of Magical Flora & Fauna

> 😈 "You've finally made it through the wizards' challenges and met me, the `MYSTERIOUS TRAVELER`. I have seen many wondrous things, and thank you for helping me to catalogue them in this digital tome. 
>
> In this final tutorial, you will craft one more view that uses a `Dictionary` structure to render all of the compiled data from the previous tutorials into one sortable page. 
>
> Best of luck, developer..."

<p align = "center">
<img src="https://github.com/user-attachments/assets/ab0fbb79-3a39-4276-9ed2-7bcb82f7ff07" width = 300 alt="NPC art by William H. Rochelle">
</p>

# Task 1: Updating `OrganismService`

> 😈 "Unlike those benevolent wizards, I'm not going to give you as much code for free. It will be up to you to fill in the blanks (denoted by comments in the provided code) to make what I want. Let's get started by updating the `OrganismService` class in `TomeBlazorProject`".

## Step 1: Adding a new Method

1. In `TomeBlazorProject`, navigate to `OrganismService.cs`.
2. Copy the following method, and paste it into `OrganismService.cs` somewhere below the constructor.

```cs
public async Task<Dictionary<Rarity, List<IOrganism>>> GetOrganismsGroupedByRarity()
{
    // TODO: asynchronously get the List<Plant> from the appropriate method and store the reference in a variable called 'plants'
    // TODO: asynchronously get the List<Creature> from the appropriate method and store the reference in a variable called 'creatures'

    // TODO: Combine both the List<Plant> and List<Creature> into one List<IOrganism> called 'organisms'

    return organisms
        .GroupBy(o => o.Rarity)
        .ToDictionary(group => group.Key, group => group.ToList());
}
```

> 😈 *__Infernal Insight__: Make sure that you're naming your `List` objects as specified in the instructions to make sure the provided code works as intended.*
>
> *The provided code converts the `organisms` `List` to a `Dictionary<Rarity, List<IOrganism>>`. Take a moment to look at how LINQ and lambda expressions are being used to do this.*  