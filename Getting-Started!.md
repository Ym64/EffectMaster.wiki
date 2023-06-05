![Getting Started Banner](https://imgur.com/SamFwIF.png)

***

# Creating a show
There are 2 ways to create and edit a show. 
* Writing the effects in the show configuration 
* Working with the in-game editor menu. 

You can choose the one you prefer and get started with it! **I do suggest the in-game editor though.**

## Using config files

### Step 1
To create your first show, use `/em create <category> <name>`. The category is just the folder that your show will be placed in. This makes it easier for you to manage and sort your shows.

### Step 2
**Now let's add some effects!** You can view the current list of effects [here](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect). Choose the effect you like and copy all the text.

### Step 3
Now head to your server files, go to plugins -> EffectMaster -> shows -> Your Category -> Your Show. 
You will find a file that looks like this: 

![image](https://user-images.githubusercontent.com/59317305/211157866-72061c43-5414-4fd3-902c-c74aa75645e9.png)

### Step 4
Remove the `{}` and paste your effect in there. You see that every effect has a lot of parameters that will have to be set. Fill them in how you would like. The info about each parameter is also [here](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#parameters).

### Step 5
When you're done, head back to Minecraft and run `/em play <category> <name>` and the show will start!
**Good job, you just made your first show!**

### Extra
If you want to add more effects then just add them underneath your last effect. Don't forget to change the ID!
![Scherm­afbeelding 2023-01-07 om 16 23 42](https://user-images.githubusercontent.com/59317305/211158136-ef468945-c0cb-47a7-a6a8-39b8b49f7aeb.png)

If you're still struggling then take a look at the [examples](https://github.com/M64DiamondStar/EffectMaster/wiki/Examples)!

***

## Using the in-game editor
### Step 1
To create your first show, use `/em create <category> <name>`. The category is just the folder that your show will be placed in. This makes it easier for you to manage and sort your shows.

### Step 2
Open the editor by using `/em editor <category> <name>`. And click `New Effect`:

<img src="https://user-images.githubusercontent.com/59317305/212951773-eeae592d-4afb-444c-b222-28d63ed9321a.png" data-canonical-src="https://gyazo.com/eb5c5741b6a9a16c692170a41a49c858.png" width="250"/>

And choose one of the effects. In this tutorial, I will choose Particle.

### Step 3
The effect should now be added to your show. You can see all the parameters by hovering over the effect, but as you can see, the parameters aren't set right yet. Click on the effect to start editing it.

<img src="https://user-images.githubusercontent.com/59317305/212952852-6f9aed8a-36bf-44db-8759-4cc713308ccf.png" data-canonical-src="https://gyazo.com/eb5c5741b6a9a16c692170a41a49c858.png" width="250"/>

### Step 4
Select one of the parameters you would like to change. I am going to change the location first.
You'll get a message that looks like this, which also contains all the information needed:

<img src="https://user-images.githubusercontent.com/59317305/212953535-bd94d0bb-5fbc-4a02-91e3-c518051eef43.png" data-canonical-src="https://gyazo.com/eb5c5741b6a9a16c692170a41a49c858.png" width="250"/>

### Step 5
You will have to edit the parameter by typing the new value in chat. For the location you can use the command `/em location` to get all your locations. Click the location you would like to get and paste it in chat.

![ezgif-3-020510cc5c](https://user-images.githubusercontent.com/59317305/212954536-4f6693f8-dc9c-4b93-9b6f-3e033ac41b6d.gif)

### Step 6
When you've edited your effect(s), click `Play` in the effect editor to only play that effect (mostly used for testing), or when you want to play the whole show, click `Back` and then click `Play` in the show editor.

![ezgif-2-9701c56580](https://user-images.githubusercontent.com/59317305/212958411-d4dfe77b-126a-45d1-8b23-44b408b4e2b1.gif)


You can also use:
* `/em play <category> <name>`
* `/em play <category> <name> only <id>`
* `/em play <category> <name> from <id>`