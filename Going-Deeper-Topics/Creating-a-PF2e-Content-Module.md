# Making a content module for the PF2E system on Foundry VTT

With Pathfinder Infinite's release many game designers are starting to put content out, and putting that content into a VTT can be daunting. But game designers, both professional and amateur, can see the benefit of making their content readily available to VTT users. This was the idea that motivated the PF2e Wayfinder and PF2e Expansion Pack modules, allowing users to add their content to the game easily with a direct link back to the store pages to support the talent making that material. This guide aims to take you from a passing familiarity with Foundry to releasing your own content module. It will go over the data entry tools that we use to save time for the system, as well as best practices for organizing and future proofing your module.

While this guide is written to help even someone new to Foundry succeed, it can't cover every eventuality and I don't want to write 5 pages on every small detail. If something is unclear please reach out on the Foundry discord in the `#module-development` channel, they are the experts in this and this guide is meant to only give the basic information. It will help to have some knowledge of HTML (very little is needed, just enough to use a few tags and close them properly) or at least a willingness to experiment.

This guide can also be useful for those wanting to do data entry for the system.

## Helpful tools

This guide can be followed without installing anything extra and just using notepad, Foundry, and your browser. However, that doesn't mean that it is ideal to only use those things.

Three modules in particular will be quite helpful in speeding things up for you: The PF2e Rule Element Generator by Bolt, PF2e Persistent Damage, and Quick Insert. The first adds a convenient way to make rule elements inside Foundry. The second is how we handle automating persistent damage and changes persistent damage inline rolls into draggable links, enabling it allows you to verify that your roll formats will work for people using the module (they will work for people not using it as long as the module can parse the roll). The last allows you to control-f search every compendium (The default keybind is control-space but this can be changed in module settings).

You will in all likelihood want a better text editor than notepad. Heavy duty editors like Word won't work for this task as they are set up to write human readable documents and we want to make things readable by a computer instead. Developers will all have their favorite editor for this task, I personally use Sublime Text but it is likely overkill for this purpose, but Notepad++ will serve most users perfectly (both can be downloaded for free, Sublime has a free trial of unlimited length. Sublime text is notably more complex because it can do more). No matter what editor you decide on it will be helpful to have a json linter in them. These typically are available as add-ons. For Sublime text this add on is JsFormat, and for Notepad++ the JSTool plug in is what you want.

Next, we maintain a script to aid with data entry. Using that script is explained later but it is written in python, and the optimal way to run it is locally using something like Spyder. You can run the script remotely through Binder (explained later) but this doesn't handle some parts of the script the same. If you want to install Spyder and a python environment in one go Anaconda is a single install that will set you up with plenty of python tools and the only thing you will want to do in addition is install pyperclip.

Two monitors. Not a joke, flipping from window to window can eat up a ton of time, might be worth a $10 cable to connect that old monitor to your laptop to have the extra screen space.

Multiple clipboards can also help. Being able to recover the thing you copied last can be a huge time save, on Windows you can enable this in the system clipboard settings and use it with windows-v.

One more tool that I find very helpful for big data entry tasks is Auto Hot Key (AHK). AHK lets you make your own macros, to perform routines with a key command. This simple script below can be saved as a .ahk file and after installing AHK and running the file hitting `control-g` on your keyboard will send the text after `Send,` out. This can save time if you constantly have to type the same text over and over on a huge project.

```plaintext
^g::
Send, <div data-visibility="gm">
return
```

## Step 1: Preparing the module

We want to set up the skeleton of the module first, so that we can add content to the module and link items as we go. To start we will make a new folder to hold the module. We'll call our example module `PF2e Example` and name the folder `pf2e-example`, put this folder directly in the Foundry module folder as shown below.

![module_1](uploads/a8ffebfe15621b7cfd296a280b5649c1/module_1.PNG)

Next we will open that folder and add a new subfolder called `packs`, this is where all the database files will live. If you have art you will be including you can also make an `art` folder (make sure you can distribute it on VTT, not all licenses extend to all uses of media). These folders don't have to be named this way, but this is the standard format for modules so most of the advice you'll find will use these names. Now we need to make our `module.json` file.

![module_2](uploads/655743eefa4826173cedc56f16b6ac5f/module_2.PNG)

This **must** be there to be seen by Foundry. It is what tells Foundry what the module is and how to load the content from it. Once made lets paste this into the file:

```json
{
  "name": "pf2e-example",
  "title": "PF2e Example",
  "description": "An example module.",
  "author": "Tikael",
  "version": "1.0",
  "minimumCoreVersion": "0.8.9",
  "compatibleCoreVersion": "0.8.9",
  "packs": [],
  "system": [
    "pf2e"
  ],
  "minimumSystemVersion": "2.16"
}
```

If you are not familiar with JSON format this serves as a way to see how they work before using them to provide some of the automation for the module. Change the author name to your name and the minimumSystemVersion to the current PF2e version. While you do not have to set minimum system or core versions it is a good idea to set them to the version you built the module on. This is because the actors and items will be using the schema of that version and are not guaranteed to be backwards compatible. There's a lot of other attributes to the `module.json` that we are not including. Most notably there is no manifest, url, or download attribute. These can be added later to allow the module to be dowloaded through the Foundry interface and updated from a repo. For now let's just concern ourselves with making sure the module appears in Foundry. Launch (or relaunch, not refresh) Foundry and you should see the module in your installed modules list.

<span dir="">Now that our module is registering with Foundry let's add some packs so we can start filling them. Make some new files in the </span>`packs`<span dir=""> folder, one for each compendium you want to include. These will all be </span>`.db`<span dir=""> files, and can be made by just making a new (empty) text file and renaming it including the file extension.</span>

![module_3](uploads/6eee59074f622cc3806558d3c663a6cf/module_3.PNG)

<span dir="">The file names should be descriptive of what is in them. How many you need will depend on your module. If your module is a single ancestry then one compendium that has all the ancestry, heritages, and feats in it is probably prefereable to a compendium for each of those types since the total number of items is not likely to be large in any of them individually. If your module contains dozens of pieces of equipment, new feats, etc then you will likely want to split them up. Look at the how the Expansion Pack and Wayfinder modules have been organized. Note that if your OS hides the file extensions from you you will need to enable them to change these empty files to </span>`.db`<span dir="">. Once these db files have content in them you will not want to edit them directly, make all changes inside Foundry to avoid the db files becoming damaged.</span>

Once the database files are made we can tell `module.json` where they are.

Edit `module.json` and find the line `"packs": [],`. We are going to fill that in with all the details of each pack

```json
"packs": [
    {
      "label": "Example - Bestiary",
      "type": "Actor",
      "name": "example-bestiary",
      "path": "./packs/example-bestiary.db",
      "system": "pf2e",
      "package": "pf2e-example",
      "private": false
    },
    {
      "label": "Example - Feats",
      "type": "Item",
      "name": "example-feats",
      "path": "./packs/example-feats.db",
      "system": "pf2e",
      "package": "pf2e-example",
      "private": false
    },
    {
      "label": "Example - Spells",
      "type": "Item",
      "name": "example-spells",
      "path": "./packs/example-spells.db",
      "system": "pf2e",
      "package": "pf2e-example",
      "private": false
    },
    {
      "label": "Example - Maps",
      "type": "Scene",
      "name": "example-maps",
      "path": "./packs/example-maps.db",
      "system": "pf2e",
      "package": "pf2e-example",
      "private": false
    },
    {
      "label": "Example - Wrath of the Mitflits",
      "type": "JournalEntry",
      "name": "example-wrath-of-the-mitflits",
      "path": "./packs/example-wrath-of-the-mitflits.db",
      "system": "pf2e",
      "package": "pf2e-example",
      "private": false
    }
]
```

Here I've included examples of packs of several different types. Packs can only contain one type of thing, an `Actor` compendium cannot contain items for example. It is worth noting that in Foundry terms an item is something that goes onto an actor. So equipment, feats, spells, ancestries, classes, effect, etc are all types of "item". This list would add a compendium that contains actors, two different item compendiums (feats and spells), maps, and journal entries for an adventure. Now that the compendiums are made and linked in the module.json we can verify that the compendiums appear in Foundry (make sure to enable the example module in your world).

### Setting up Traits

As of PF2e 2.20.0 you can pre-register traits in the system inside your `module.json` by adding a structure for flags.  If you will be heavily relying on custom traits this will prevent you from having to shove multiple traits into the custom field on items, it will also make the items work nicely and give fancy descriptions.

```json
"flags": {
  "pf2e-expansion-pack": {
    "pf2e-homebrew": {
      "baseWeapons": {
        "nashi-bomblobber": "Nashi Bomblobber",
        "nashi-flamebelcher": "Nashi Flamebelcher"
      },
      "creatureTraits": {
        "bugbear": "Bugbear",
        "dragonkin": "Dragonkin"
      },
      "equipmentTraits": {
        "body-paint": {
          "label": "Body Paint",
          "description": "<p>A body paint is...</p><p>Second Paragraph...</p>"
        },
        "cartridge": {
          "label": "Cartridge",
          "description": "Alchemical cartridges are..."
        }
      },
      "featTraits": {
        "bugbear": "Bugbear",
        "yroometji": "Yroometji"
      },
      "spellTraits": {
        "tanuki": "Tanuki"
      },
      "weaponTraits": {
        "capacity-2": {
          "label": "Capacity 2",
          "description": "PF2E.TraitDescriptionCapacity"
        },
        "return": {
          "label": "Return",
          "description": "A weapon with this trait..."
        }
      }
    }
  }
}
```

Notice that you can simply use `"trait-slug": "Trait Name"` to register the trait, but you can also use an object structure to provide a description.  These descriptions show up on strikes, items, feats, etc when moused over on a sheet.  This lets you give descriptions to new traits inside the system in a very sleek way.

![image](uploads/467097e7937ae013a2af1c7bc33ee57a/image.png)

Notice that you can use the system translation keys (or even your own if your module supports that, though that is outside the scope of this document). The above example registers capacity 2 to use the system's capacity trait description at a number that doesn't exist in the system. These traits will not have automatic function however, for example you could register `Fatal d20` but this will not automatically add a d20 on critical hits.  For things like that rule elements would be needed on the items to mimic a working trait.

The full list of registerable traits and items are as follows:

```json
[
        "creatureTraits",
        "featTraits",
        "languages",
        "magicSchools",
        "spellTraits",
        "weaponCategories",
        "weaponGroups",
        "baseWeapons",
        "weaponTraits",
        "equipmentTraits",
]
```

For a full example of how this is used see the module.json of the PF2e Expansion Pack module version 2.0 (coming soon).

## Step 2: Inputting the content

This will be the longest step, while making a module work in Foundry the first time can be a daunting task especially if you've never worked with computers at this level it usually doesn't take longer than actually entering the data into foundry itself. This will be the section that details the use of the data entry script(s), but first I want to give some general advice.

**Take Breaks** If you sit down to enter your 2 classes, 10 ancestries, and 75 monsters into Foundry understand that it is going to take a substantial amount of time. Even when you are rather quick at data entry it can easily take an hour to put in 4 or 5 NPCs, and more complicated one can take an hour in and of themselves. You don't want to sit hunched over a keyboard for 16 hours on a weekend to rush something out. Do work in batches and set goals.

**Make Backups!** if you spend 30 hours setting up a complex module brimming with content nothing is worse than your computer crashing, getting stolen, or even you just messing up the last steps of the module and overwriting the completed module with a blank copy from the online repository. Do yourself a favor and make backups, while your foundry world should also have the data you don't want to have to do the last steps again.

You will be making new content in Foundry itself, directly in the world by clicking the new item button in the item directory sidebar. To that end it will help to organize yourself first. You don't have to do data entry this way, but the idea is to set yourself up to do at little repetitive work as possible. When I sit down to do a large amount of data entry I first pre make all of the items/actors as blank entries. For example, when inputting a new ancestry or class we are going to be adding potentially dozens of feats. So I make a single feat, name it `1` set the level to 1, give it the traits of the ancestry or class, set the feat type to ancestry/class/etc feat as appropriate then change the feat image to `feats.webp` (the book image) from the default feat image (it's not this by default because the 'feat' item handles more than just pf2e feats, it's also ancestry and class features, etc). Once this feat is set up I count out the feats I need: 5 level 1, 4 level 2, .... I then make 5 copies of the feat by right clicking and copying, change the feat's name to 2 and level to 2 then make 4 copies of that, change the name and level to 4, .... This gives me all the feats I need with numerical names so the empty feats are sorted.

For actors make a blank actor with the right name, level, and traits and put them in a folder for unfinished NPCs. Once this base is set up you can go from the top to the bottom moving actors out into a different folder for finished NPC. If you have a lot of NPCs try breaking them into subfolder of 10 or so to reduce scrolling.

Whatever rhythm you find that works for you try to find ways to improve it.

Lastly, as you enter data keep a notepad, Foundry journal, sticky note, etc nearby and make notes about what needs linked or finished. If you create a spell or feat and need to link a new action or effect to them in the description you cannot do this correctly until the items are in the module compendium, if you create the link beforehand then the link points to the item in your world which will be a broken link in any other Foundry world.

### Common Abilities

When entering NPCs you will find many common NPC abilities in the compendiums already. In the Bestiary Ability Glossary compendium you can find things like negative healing, +1 status bonus to saves vs magic, improved grab, frightful presence, etc. In the Bestiary Familiy Ability Compendium you will find abilties associated with creature families like ghost rejuvination or golem anti-magic. These abilities are pre set up for you with blank data that you can edit to change the DCs, ranges, and damage rolls. You will also notice that if you edit these the text is provided with `@Localize`, this pulls the textof this ability from the language files of the system, meaning that these abilities will be auto translated for users of other languages. Vastly cutting down on translation overhead, but also allowing us to immediately correct typos in the text by editing the source text stored in the system's `en.json` file. Please use these abilties when making NPCs instead of making your own copies with identical text.

Note that PC feats cannot be put on NPCs, if an NPC has a PC ability or feat you can copy the text from that feat but do not drag the feat to the NPC actor. The feat will not be added, this stems from NPCs simply being simpler actors and the rules of PF2e being such that NPCs may mimick PCs but they are not built with the same guidelines or rules.

### Action and Feat Categories

On the details tab of actions and feats you will find different options to select. You can select the action type and number of actions, set the action category, and set traits.The sidebar on feats lets you pick the type of feat (skill, class, ancestry, class feature, etc) as well as setting the level of the feat. Make sure these details are correct, if the feat is an action then setting it as such autmatically creates the action on the actions tab for the character. The thing that normally trips up people here is the action category. An action that adds +2 to AC seems defensive but note that we define the action category by the region of the NPC statblock the ability appears in.

![module_7](uploads/1445311ca9c6fb6ba69b03448d86c886/module_7.PNG)

This diagram shows the 3 regions of the NPC sheet, and how the actions on them are categorized. If we implement a "Paizo Style" NPC sheet the organization will use this data to sort itself.

### The Data Entry Script

<https://github.com/TikaelSol/PF2e-Foundry-Data-Entry>

To speed up our lives we have a script to do the heavy lifting for us. This does not copy an entire actor into Foundry, rather it takes the raw text from their abilities and makes the formatting nicer to be displayed. There are three ways to run this script: The standalone program, using the python script, or a Jupyter notebook (like Binder). The standalone program requires no installation and is simply the python version of the script with a UI applied and wrapped in an exe file using pyinstaller. Simply download dataEntry.exe from the github link above and run it.

![image](uploads/412e882f9f1971b4d2521f014c8b1991/image.png)

Pastr the text on the left side and click reformat text. The input text can be cleaned up or altered as you want before reformatting it. There are options to handle more specific content, such as some font elements used in certain third party PDFs, animal companion or eidolon stat blocks, or ancestry descriptions (for detecting the "You might..." and similar text). These may not work on every PDF and can stay unchecked if you aren't sure or are getting bad results from them.

If you want to modify the script to handle your specific content faster the .py file is available and can be run in any python environment, however because the script uses new line characters to do some detection and many python IDEs strip those characters out when pasting the preferred IDE for the python script is Spyder.

#### Spyder

It will help immensely to use pyperclip, after installing Spyder install the pyperclip library (Assuming you installed Spyder through Anaconda, open anaconda prompt and run `conda install -c conda-forge pyperclip`. If you installed python manually it can be installed through pip as normal for a python package). Pyperclip lets you automatically place the processed text on your clipboard after the script finishes. If you do not want to install pyperclip then omment out the two lines calling pyperclip (add a `#` at the start of the line), the lines are the `import pyperclip as cl` at the top and the `cl.copy(string)` near the bottom.

Running the script on spyder means downloading the latest `pf2e_data` folder from the repo (both files in there, the folder name should stay the same). Open the file `DataEntry.py` file in Spyder and run it (F5, or press run at the top of the UI). In the console in the lower right it will be waiting for input. In the PDF or text source for your data highlight the entire text of the ability (from just after traits for an action or pre-requisistes for a feat, all the way down to the end of the block including any heightening or special text), copy it and paste it into the waiting console in Spyder. The console will send back the formatted text.

![image](uploads/320d734914d20782fc7ff924a24fe988/image.png)

If enabled pyperclip will send this directly to your clipboard so you can immediately paste it into Foundry.

### Binder

Binder is a free service that lets you run ipython notebook files online in your browser. On the main github page you'll see a button that says `launch binder`, click that and a new tab will open and begin launching the notebook environment. Depending on if the environment has been built lately this could take a couple minutes just be patient on launch. On the left you will see `DataEntry.i...` (the name will likely be cut off but it should be the file at the top). Double click this file to open the script in the notebook file.

![module_5](uploads/282ab6bc5fe35ac36fc3e2c8021cc649/module_5.PNG)

Run the script (play button at the top or click in the block of code and use shift-enter). An input box will appear. In the PDF or text source for your data highlight the entire text of the ability (from just after traits for an action or pre-requisistes for a feat, all the way down to the end of the block including any heightening or special text), copy it and paste it into the waiting input box. The formatted text will appear and you can select it and copy it.

![module_6](uploads/d29d3a526d3e7f5b39100ce0b0166173/module_6.PNG)

The downsides of using Binder is that it cannot run pyperclip (even telling Binder to include the package will not work, Binder's servers simply will not cooperate with it). Second, Binder (and bafflingly every Python environment I've tried except Spyder), strips out newlines. The newlines are a pain when copy and pasting but we can use them as cues in the script for the context of some words to improve accuracy. These two reasons alone are enough to recommend using the standalone program or a local install of Spyder, but Binder also has the issue of the kernel that runs it shutting down after several minutes of inactivity. Binder is a good choice if you do not wish to (or cannot) install or download an executable file however, as it runs entirely online.

### Using the formatted text

Now that you have the formatted text open the feat/ability/etc and edit the description, then open the HTML source with the `<>` button. Past the formatted text in and audit it. Make sure the script got all the inline rolls, look at our style guide and follow the best practices laid out in that. If there are inline saves that need traits added add them, if an effect is a basic saving throw the script knows to add the `damaging-effect` trait but for non basic save damaging effects it will need to be added. The script does what it can with lists, but unordered lists lack a close `</li></ul>` set of tags, find where these go and place them. It will also help to add appropriate `<strong></strong>` tags around bolded words.

### Spell entry

For spellcasters grabbing links for a dozen spells can be tedious. To help reduce this a macro exists to help speed things up a bit by attempting to fetch the links and outputting them to chat. It's available at this gitlab snippet https://gitlab.com/-/snippets/2147203 and can be ran from inside Foundry like any macro. To use it copy the entire spell block, from the `arcane prepared spell` to the last cantrip. Then paste that into the macro window. The macro will attempt to find links to as many spells as it can and output them to chat. They can be dragged from there onto the spellcasting entry like any spell link.

### Automating the content.

The script adds most of the inline automation for you, but rule elements need to be added to automate things. This guide cannot possibly go into depths on how to automate things. Rule elements will be the main tool of automation, see the rule element guide on this wiki, and look to similar abilities or items for guidance on automation. If all else fails feel free to ask in the PF2e Foundry discord for help. I suggest using the rule element generator and keeping a scratch notepad full of rule elements you can quickly alter and copy.

## Step 3: Finishing the Module

Once you have created the content you can send it to your new compendiums. Unlock the module compendiums for editing (right click and unlock in the compendiums tab). If the content is in a folder you can right click that folder and export to compendium (be careful that you select the correct compendium). Otherwise you can drag it from the items sidebar into the open compendium window.

Once your items and actors are in compendiums you can open your to do list and begin making the links to items. Once these are all complete add any art you are using to your module and you are almost ready to make the module available.

Before sending the module off remember that you need to include the OGL license for your module, if you have licensed art you may need another license file with the correct licensing and sourcing for that. Create those files, using the files from the system or other modules as a guide (note in the OGL license how it lists each source book used and the authors).

**Now is a great time to make a backup of your module data!**

Once you have this done you can make a repo for your module. I prefer working with github, but this obviously makes the module freely available. For information about making your module premium I suggest reaching out to Foundry, this is something I don't have any experience in. The rest of this guide assumes you are using github.

Create a new github repository then open `module.json`. We are going to add some lines (remember the `,` at the end of every line except the last)

```json
  "url": "https://github.com/YourName/PF2e-Example",
  "manifest": "https://raw.githubusercontent.com/YourName/PF2e-Example/master/module.json",
  "download": "https://github.com/YourName/PF2e-Example/archive/refs/heads/main.zip"
```

Replace the `YourName` and `PF2e-Example` with your github user name and repo name respectively. This will point your module.json at the repo. Now add all your module files directly to the root of your github (you can just drag them into the repo on your browser).

Once on github move the module's folder out of the Foundry data structure, reboot Foundry and use the manifest url to install your module manually in Foundry as a test. If the module installs check that the content loads in a world. If it did you are done with all the hard work and congratulations!

The final step is to get the module listed on Foundry so anyone can install it without needing the manifest URL. Fill out this form <https://foundryvtt.com/packages/submit> on the Foundry site, it can take a few days to get back to you once submitted so at this point take a break and be patient.