---
## How it works
Screen Rocker refers to an external tool that updates a file (RoAState.json) that we can utilize for controlling the Stream Tool.
The external tool must be setup to do the full automation. That will be covered below in the installation guide.

This plugin is part of a bundle only, as it does require other plugins to work (OBS Control and Vod Rename). However, you do not have to use all the features.

If you dont want to use the external tool, but still want some of the other features this offers, that is possible and will be covered more in depth in the "How to Use" section

The tool has many toggleable items that can control how things handle. While it does read from the RoAState.json file, you can choose what it uses.
Features of this tool include:
* Auto Check if players are in match (Ie: they are fighting, and not in stage/character select).
* Auto Character change
* Auto Skin select
* Auto Team Color update
* Auto Score Update
* Auto Best Of Update
* Auto Apply updates (this will apply any changes automatically to the stream tool whenever the RoAState.json is updated).

Screen Rocker OBS features (These require the OBS Plugin to work).
* Full OBS Control with Scene changes
* Auto Recording
* Auto create Thumbnail 
* Auto File Rename (Requires the Vod Rename plugin)
---
## Setup
Yea. I know. Crazy hard to setup if you intend on using the full automation. If you need someone to help walk you through this setup, you can always reach out to me as I have done this many times.

1. If you haven't already, please setup OBS Control and Vod Rename. Once completed, proceed.
2. If you intend on having the game auto update, you will need to also setup the Screen Rocker application. (Skip to step 13 if you are only using this with replays/workshop or are not on Windows).
3. Where you placed the files from the zip there should be a folder called "Screen Rocker"
4. Open up the "RoA.ScreenUI.exe" file located within the "Screen Rocker" folder.
5. Change the save location to be within your Stream Tool folder. It should point to the following: "Stream Tool\Resources\Texts\RoAState.json"
6. If you get an error, reopen and try again. (sometimes it crashes. It happens).
7. To use the application, you must have Rivals of Aether running on a full screen, at 1080p. The application will not work otherwise. 
8. If you intend on having the Stream run on a different computer than where the game is running, continue to step 9. If not, continue to step 13
9. You will have to tether your computers over a network (either through lan or wifi).
10. With the two computers linked, you will want to move the Screen Rocker folder to the computer that is running the game. (It doesn't matter where on the computer).
11. On the computer running the game, open up the Screen Rocker and follow steps 4-7. You will be pointing the save location on the Stream computer.
12. Once you have setup everything and have the game running in 1080p full screen, it will track the changes in the RoAState.json.
13. Done.


---
## How to Use
In this section, I will go over each toggle and explain every detail I can. This matters most for those of you who use dont want to use the Screen Rocker application or intend on using replays/workshop.
At this moment in time, Replays/Workshop do not work with the Screen Rocker application and do not update it correctly. As those are not fully supported it will require you to do things a bit differently (dont worry, its all stuff within the Tool itself).

If you cant use the Screen Rocker application, are using workshop, or using replays, here are the features you cannot use at this time:
* Auto "In Match"
* Auto Character Select
* Auto Skin Select
* Auto Team Color Update
* Auto Score Update
* Auto BestOf Update
* Auto Apply Update

While you can technically have them enabled, the Screen Rocker will not correctly update the RoAState.json for you. This means you will end up with incorrect characters and the like.

"Does this mean I can't use it?"
No. It just means that you will have to still handle those things. You can still utilize the Auto OBS Control if you follow my guide below "Using Screen Rocker for Replays/Workshop"

That section will give you a complete rundown of what you can/can't do.

You will still want to read about what each toggle does, as that section will reference them. Most are self explanatory.
Alright. Lets walk through what each toggle does so you know how to use it.

---
## Toggles and what they do
### Enable Screen Rocker
This enables the functionality of "using" the RoAState.json. This doesn't mean it actually uses any of it.
With this enabled, you are able to control OBS, even if you dont use the other toggles. Neat right?
Those of you who cant use the Screen Rocker tool, are using workshop, or using replays can still get most of the functionality out of this.

### Enable 'In Match' Override
This has a primary purpose of being used to override the RoAState.json that indicates if players are in a match or not.
This is important because the way Screen Rocker controls OBS from the Stream Tool is partly ran by this value. This toggle allows you to override the value yourself, which works for everyone (including those who aren't even using the Screen Rocker application).
