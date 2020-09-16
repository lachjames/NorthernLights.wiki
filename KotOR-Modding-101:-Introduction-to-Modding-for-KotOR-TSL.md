**Note: This guide is written for those who have never modded KotOR/TSL before. I do assume enough familiarity that you will understand when I talk about things like dialog, combat, inventory, etc. I will endeavor to avoid spoilers, but please finish the games before modding them (mainly because they're great, but also because you'll be able to better understand how the various systems work).**

## Introduction
KotOR/TSL both use (almost) the same game engine: the Odyssey engine, developed by BioWare. This engine is an extension of the Aurora engine used for the Neverwinter Nights games, and is very similar to Aurora in a lot of ways (so much so that I named this project after Aurora). Similarities include file structure, most file types (although there are new fields for the KotOR games), and the general control flow and 

## File structure
The KotOR games use custom archive formats (as many games do) to compress/simplify the file structure behind each game. We will consider the contents of these archives later on, in the formats section - for now, 

### The override folder
The utility of this folder is probably questionable to people new to KotOR modding, as the folder comes empty with the base games. However, it's very important - as the name indicates, files placed in this folder will _override_ correspondingly named files found elsewhere in the game files. Essentially, the game looks here for files and, if it doesn't find them, _then_ it goes and looks in the rest of the game files.

### Modules


#### 101PER.rim
This archive contains only three files (all of which are in GFF format):
 - 001ebo.are: The ARE file, which includes some metadata about the module's area (please note, especially for modders of other games using a similar engine, such as NWN, that in KotOR/TSL every module only has one area). Includes information such as area scripts (on enter, on user defined, etc.), music, etc., as well as a list of rooms in the area. When loaded from a save (SAV) archive, ARE files also include information about the state of the area.
 - 001ebo.git: The GIT file, consisting of a list of the template instances in the level (e.g. creatures, doors, encounters, ...), their positions, and any other metadata specific to the particular _instance_ of the template (rather than information about _every_ instance of that template, which is generally stored in the template itself).
 - module.ifo: The IFO file, which contains some metadata about the module (such as scripts to run on load, on heartbeat, etc.), as well as the list of module areas (although all modules in KotOR/TSL only have one area).

#### 101PER_s.rim
This file contains all the content from the base game for a particular module. In both games, this includes all templates specific to the module (that is, templates which are not already present in the "data/templates.bif" archive, which I call "global templates"). It also contains all scripts specific to the module, and (in KotOR 1 only) the dialogs specific to that module as well (in TSL, the dialogs get their own ERF archive, discussed below).

#### 101PER_dlg.erf (TSL Only)
This is an archive containing all the DLG files used by a given module, archived in ERF format.

#### 101PER.mod (TSL Only)
This is an archive in ERF format, which contains _overrides_ for the files in the other three archives. These .mod files don't come with the base game, but they are used by both official game patches and mods (so, depending on which version of the game you get, there may or may not be .mod files for some modules). These .mod files act as a "personal override folder" for a particular module, and will override any items in the other archives with the same name (but it is still superseded by the override folder; TODO: check this?).

#### Layout files
Modules also have a layout file associated with them, which contains the names and positions of the rooms in a given module. These layouts are stored separately to the other files for a given module (aka not in the modules folder, but rather in the BIF archive Layouts.bif, found in the data folder). 

Layout files are written in plain-text, and are therefore relatively straightforward to read and edit (at least compared to GFF files, which require a tool to read/edit).

### Global files
Each module has its own templates, scripts, dialogs, etc., but there are also "global files", which are stored in the "data" folder (in BIF archives). Generally (with some exceptions), your mods will not touch these files; instead, you will place files in the override folder if you want to override a file globally.

There are many BIF archives in the data folder, including:
 - 2da.bif: Contains all the 2DA (two-dimensional arrays). These are very important, so we'll discuss them in their own section further down.
 - gui.bif: Containing templates for the GUI definition (in GFF format)
 - items.bif: 
 - layouts.bif: 
 - legacy.bif: 
 - lightmaps.bif: 
 - models.bif: Contains all the models used in the game (in both KotOR and TSL, all models are either stored here or in the override folder, and are not module-specific)
 - party.bif: 
 - player.bif: 
 - scripts.bif: Contains all the scripts which can be run by any module
 - sounds.bif: Contains all the sounds which can be accessed by any module
 - templates.bif: Contains all the templates which can be instantiated by any module
 - textures.bif: Contains all the textures used in the game (similar to models, to override or add new textures you put them in the override folder, and not in module files).

### 2DA files
2DA files are kind of like CSV files, except each column has a header. For example, a simple 2DA file might look like:

| Row | Name    | Weapon         | Level | Model     |
|-----|---------|----------------|-------|-----------|
| 0   | Bastila | Lightsaber     | 16    | p_bastila |
| 1   | Carth   | Blaster pistol | 12    | p_carth   |
| 2   | HK-47   | Blaster rifle  | 17    | p_hk47    |

_(Note: this is not taken from a real 2DA file, and the values are all made-up and nonsensical. This is for illustration purposes only, so please don't use this as a reference for anything)._

To access data from a 2DA file, we need to reference both a row (the first column) and a column (such as "Name", "Weapon", ...). We'll see how to do this through scripting later, and you can have a try at editing the 2DA file for yourself when you create your first mod in "KotOR Modding 102", but for now just be aware that the game engine relies heavily on the values in these tables for many things, such as appearance, class balancing, etc., and we are still learning new things about the 2DA files even nearly 20 years after KotOR's initial release.

## Formats

### Data formats

#### GFF
The GFF format is used for the vast majority of the game files in both games. At a high level, it is very similar to a language such as XML/JSON/YAML (in purpose, at least). It is a flexible file format designed to hold key-value pairs.

##### Structs

##### Lists

##### Values

### Archive formats
The Odyssey engine mainly uses two different types of archives: RIM and ERF archives. At a high level, these are both very similar to, say, a zip file, and they are simply a way to store a bunch of files as a single file (and possibly compress the collection of files too).

#### RIM


#### ERF


#### BIF


#### MOD
MOD files are saved in ERF format.

#### SAV
SAV files are saved in ERF format.

## Modules

## Templates

## Scripting
Scripting is a crucial part of creating nearly any non-cosmetic mod for the KotOR games. It can be daunting for newer modders, and especially for those who have never written code before, but I promise it's not as bad as it looks.

### The NSS scripting language
The KotOR games both use the NSS scripting language, which is almost exactly the same as the implementation used for the first Neverwinter Nights game. NSS, sometimes caller Neverwinter Nights Script, NWScript, or some other similar name, is a programming language with the following properties:
 - It's a C-like language (meaning)
 - It's quite simple, has no notion of classes, and has rudimentary struct support (although, to my knowledge, there is only one struct in each game's NSS codebase). Structs will probably prove unnecessary for almost anything you want to do in NSS, and the NCS compiler (discussed later) actually converts structs to a bunch of variables anyway. Although structs are great in most programming languages, I tend to avoid them because they are not commonly used and, therefore, might not be properly supported by the compilers used to convert our NSS code into NCS code that the games can run.

Here is an example script, which calculates the first five Fibonacci numbers and prints them out, one by one:
```
void main () {
    
}
```

#### Variables

#### Engine Actions

#### Subroutines

### Writing scripts

### Compiling scripts

### Using scripts in game
You can call scripts through a variety of mechanisms, including:
 - When a given dialog line is played

### Conditional scripts
Most scripts are used to make the game engine **do** something, but sometimes they can be used for another purpose (mainly within dialog files). When looking through the included NSS scripts in either game, you might notice that some of the scripts use a main() function, and others use a StartingConditional() function. While the former has been explained in detail above, the StartingConditional() function is slightly different. These scripts are attached to links in DLG files between either a reply and an entry, or vice versa. These links are discussed in the DLG section, so for now we will focus on the point of StartingConditional() scripts, which is simply to determine whether the player is eligible for a given line of dialog to be played (we return 1 if they are, and 0 if they're not).

```
int StartingConditional() {
    
}
```

### NCS and how the scripting language actually works
This is a significant point of discussion in "KotOR Modding 201", which I suggest reading after this tutorial, and maybe after creating some simple mods first. It goes into much more detail about how the game engine works behind the scenes. For now, we are going to basically consider NSS scripts "magic".

## Dialog
KotOR and TSL are both RPGs with a very heavy story element, so it's no surprise that one of the main focuses of many larger mods is to create stories.

### DLGs and TLKs

### Editing a dialog

### Creating new dialogs

### Changing the game state through dialogs