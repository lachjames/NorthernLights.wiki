**Note: This guide is written for those who have never modded KotOR/TSL before. I do assume enough familiarity that you will understand when I talk about things like dialog, combat, inventory, etc. I will endeavor to avoid spoilers, but please finish the games before modding them (mainly because they're great, but also because you'll be able to better understand how the various systems work).**

## Introduction
KotOR/TSL both use (almost) the same game engine: the Odyssey engine, developed by BioWare. This engine is an extension of the Aurora engine used for the Neverwinter Nights games, and is very similar to Aurora in a lot of ways (so much so that I named this project after Aurora). Similarities include file structure, most file types (although there are new fields for the KotOR games), and the general control flow and 

## File structure
The KotOR games use custom archive formats (as many games do) to compress/simplify the file structure behind each game. We will consider the contents of these archives later on, in the formats section - for now, 

### The override folder

### Modules

#### 101PER.rim
This is an archive containing only a few files:
 - 101per 

#### 101PER_s.rim
This archive contains 


#### 101PER_dlg.erf (TSL Only)
This is an archive containing all the DLG files used by a given module, archived in ERF format.


#### 101PER.mod (TSL Only)


#### Layout files
Modules also have a layout file associated with them, which contains the names and positions of the rooms in a given module. These layouts are stored separately to the other files for a given module (aka not in the modules folder, but rather in the 

### Global files

### 2DA files

## Formats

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