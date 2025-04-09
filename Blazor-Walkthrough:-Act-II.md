# Digital Tome of Magical Flora & Fauna - Chapter II

> 🧙 "Oh hello, intrepid developer! I see you have met my brother and already started on this project! It's wonderful to have you here.
>
> In this section of the tutorial, you will learn to create a JSON file and populate a new view with the data. Are you ready? If so, let's get started!
>
> Good luck!

<p align = "center">
<img src="https://github.com/user-attachments/assets/a9750553-3701-498e-bc87-ce9238b9ccad" width = 100 alt="NPC art by William H. Rochelle">
</p>

# Task 1: Creating a JSON File for Creatures
In `TomeBlazorProject`, you should have a folder called `wwwroot`. This is intended to contain your `.css` files, images, and other resources. We are going to add a `.json` file here that contains some creatures. 

Assuming you have followed the instructions in the previous guide, this should be a relatively simple process. 

1. Create a new file in `/wwwroot` called `creatures.json`.
2. In this file, you will add at least five creatures; though, feel free to add more if you'd like.
    - Use the empty JSON below as a template for creating a list of JSON objects. 

```json
[
  {
    "Name": "",
    "ImageUrl": "",
    "Description": "",
    "Rarity": "",
    "Habitat": "",
    "IsHostile": true
  },
  {
    "Name": "",
    "ImageUrl": "",
    "Description": "",
    "Rarity": "",
    "Habitat": "",
    "IsHostile": true
  },
  {
    "Name": "",
    "ImageUrl": "",
    "Description": "",
    "Rarity": "",
    "Habitat": "",
    "IsHostile": true
  },
  {
    "Name": "",
    "ImageUrl": "",
    "Description": "",
    "Rarity": "",
    "Habitat": "",
    "IsHostile": true
  },
  {
    "Name": "",
    "ImageUrl": "",
    "Description": "",
    "Rarity": "",
    "Habitat": "",
    "IsHostile": true
  }
]
```

> 🧙 *Wizard Wisdom*: You will need to change the value of `IsHostile` to `true` or `false` depending on what kind of creature you create. Also, recall that in class on Monday, we said that `enum` values needed to be stored in JSON as their numerical counterparts -- this is not necessarily true, as we'll see later in the tutorial. Use the name of the `Rarity` `enum` (e.g., "Common", "Mythical", etc.) rather than a number. 

