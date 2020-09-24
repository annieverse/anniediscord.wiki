# How to setup Annie in my guild?

Alright, I know the vast amounts of commands are a bit overwhelming for you. You probably don't know where to start.
Here I'll give you bite-sized step by step to start refining your guild using Annie!

## 1.) Enabled Points System

Nowadays, having a dedicated leveling system seems like a must-have for every discord server out there. Luckily, Annie is providing Points System which consists of EXP and her very own currency called as **Artcoins**. They are enabled by default for every guild she hosted in. Here are the few informations that might be useful for you:

* There is **30 seconds cooldown time** for every points you gain from your message.
* You will randomly get **10 ~ 15 EXP** and **1 ~ 5 Artcoins**
* You can boost the gaining by buying EXP-booster Ticket, Power Capsules or actively talking during special season (such as Easter Eggs, Halloween, Christmas, etc)

You can check your artcoins balance by typing `<prefix>balance` or `<prefix>level` to check your current level.

***

## 2.) Adds a Fancy Welcomer
Greets your new member with Annie's Welcome Banner. This will be sent to target channel of your choice.
### How to enable it

1. Type `<prefix>setwelcomer enable`

![image](https://user-images.githubusercontent.com/42025692/94184892-ca5c8300-fece-11ea-8881-2706c88d9338.png)

### How to set the greeting channel

1. Type `<prefix>setwelcomer channel <targetChannel(name/id/mention)>`

![image](https://user-images.githubusercontent.com/42025692/94185139-21faee80-fecf-11ea-9c31-3dc8d2ad1c7f.png)

### How to customize the message

1. Type `<prefix>setwelcomer text <writeYourFancyGreetingHere!>`

> Tips: Include `{{guild}}` in your greeting text to display the guild name and `{{user}}` to mention the joined user.

![image](https://user-images.githubusercontent.com/42025692/94185523-933aa180-fecf-11ea-9567-d744a64ec7b0.png)

***

## 3.) Describe what is your guild about

Tell us what is your guild about, so we can provide better assistance and support that fits with your need.

### Set your guild biodata:

1. Type `<prefix>setguildbio <description>`

2. Type `y` to confirm the change.

![image](https://user-images.githubusercontent.com/42025692/94185846-0b08cc00-fed0-11ea-80b7-c92d1d937bc6.png)

***

## 4.) Want to control what logs you will receive.  

All logs are enabled by default for each guild.  

### How to set your log channel:  

1. Type `<prefix>config log_channel`  

2. Type the target channel by name/id/mention.  

![screenshot_11](https://user-images.githubusercontent.com/44589116/89489887-75777880-d779-11ea-9228-70dc1aa450c3.PNG)  

### How to enable log:  

1. Type `<prefix>config WANT_CUSTOM_LOGS`  

2. Type `true`  

![screenshot_12](https://user-images.githubusercontent.com/44589116/89489938-92ac4700-d779-11ea-9133-bc687c63f967.PNG)  

*** 
## 5.) Enable post collection and likes  

Have Annie, like posts when posted in specified channels and allow for other members to add likes as well. These likes contribute to the fame leader board.  

### How to enable the settings  

1. Type `<prefix>config post_heart_module`  

2. Type `true`  

3. Type `<prefix>config post_collect_channels`  

4. Type `+ <channel target by Link or id>`
(link is like #general)  

5. Repeat steps 3 and 4 until you have added all of your channels you would like to.

![screenshot_12](https://user-images.githubusercontent.com/44589116/89718170-eb066300-d98a-11ea-8cd0-cdf0a75c92bc.PNG)  
![screenshot_13](https://user-images.githubusercontent.com/44589116/89718169-ea6dcc80-d98a-11ea-9e0b-d36018a2d139.PNG)