# Introduction
Welcome to the official documentation for the [Announcer+](https://www.spigotmc.org/resources/announcer.49294/) plugin.
 [Announcer+](https://www.spigotmc.org/resources/announcer.49294/) is a [Bukkit](https://bukkit.gamepedia.com/Main_Page)/[Spigot](https://spigotmc.org) plugin that was written in [Java](https://java.com/en/) by [Arthed](https://www.spigotmc.org/members/arthed.475942/). The first relase of the project was made on 7 November 2017 via [SpigotMc](https://spigotmc.org), and initially the project included only a customizable broadcast message, but there was no intention to make this just another simple broadcast plugin. In a relatively short time, [Announcer+](https://www.spigotmc.org/resources/announcer.49294/) became one of the most advanced and customizable broadcast plugin avaiable on the internet. The current version include a lot of features, and every new idea can become a part of our project. The things are not simple at all, but with a fully explained configuration file anybody can configure it without any java or programming knoweldge. The config.yml file allows server owners to make the [Announcer+](https://www.spigotmc.org/resources/announcer.49294/) plugin's messages how he wants. Autobroadcasts are another great feature, wich has been added since the 2nd update of the plugin on [SpigotMc](https://spigotmc.org). The features of the plugin can be disabled or enabled fastly, from the configuration file, and all changes can be updated fast with the /announcer reload command, that makes the things very simple - no need to restart or reload the entrie server, you can reload only the plugin, a things that will take less than 30ms. In this wiki you will learn to configure better the plugin and you will also read a lot of things about the [project](https://www.spigotmc.org/resources/announcer.49294/).

## Version History
The structure of the [Announcer+](https://www.spigotmc.org/resources/announcer.49294/) versions is not hard to understand. The official relases starts from 1.0 version, then for every new relase the 0 will be changed with the number of relase if there is something small, like a bug fix or something that is not really a new version (not a major update).
![](https://i.imgur.com/KCjKIiV.png)

As you can see there, if we consider that there is necesary more work to a version we will make a subrelase of the version. For example, if the latest version is 1.2 and we consider that we should update it more, we make the next version 1.2.1. If the next update is not enough for a new major relase (1.3), we will make the 1.2.2 update, then 1.2.3, 1.2.4, 1.2.5, 1.2.6, 1.2.7, 1.2.8 and, the last one, 1.2.9. That's not a rule, but in most of cases the versions are until X.X.9, as you can see below.

![](https://i.imgur.com/xjDr3U5.png)

While it's not recommended, you can download the old versions. They have bugs, not so much features and some problems, but they will not damage your server if you try them. Anyway, there is no reason for you shouldn't use the latest build of the project - it has all features, probably no bugs and the best part is that you can disable and enable anything you want from the config.yml file. If you still download the old versions, for example for testing purposes you can do it [here](https://www.spigotmc.org/resources/announcer.49294/history).

![](https://i.imgur.com/6RvIw0Z.png)

The official relases of the project started with the 1.3 version, after three Beta builds: Beta 0.9, Beta 0.9.2 and Beta 0.9.3. There was not used the actual system for the versions, and the beta versions were a little bit different than the new order, wich started with the official 1.3 relase. First version had only a feature - the customizable broadcast feature. There was the possibility to change the broadcast prefix from the config.yml file and a permission.
The first review was given by Retopeticek, after only a few hours after the first beta relase of the plugin. After two days, the next version was relased. There was added the autobroadcast feature, and it had 21 downloads and no reviews. Then, on Dec 1 2017 the last beta version was relased: Beta 0.9.3. It had 58 downloads and, like the past version, no reviews. The 0.9.3 version was just a broadcast fix, where some problems were resolved forever. On Feb 11 2018 [Arthed](https://www.spigotmc.org/members/arthed.475942/) decided to upload the first official relase, and the plugin became better. In this version was added a help menu for the plugin, the reload command and an important feature of the plugin: [Placeholder API](https://www.spigotmc.org/resources/placeholderapi.6245/) support. This version had 87 downloads and one 5 stars review from NitroBot. On 3 march 2018 the 1.4 version was officialy relased on [SpigotMc](https://spigotmc.org/). There was added an important feature of the plugin: the title broadcast, and the plugin.yml was fixed. It had only two download and no reviews, probably because the next version was uploaded fast. The reason for that was a bug with the title broadcast, wich was quickly resolved in less than 26 minutes, when the 1.4 version was relased again, and it had 21 downloads and also no reviews. After less than 24 hours, the 1.4 version was relased once again, last time. There was added the autobroadcast categories, wich were requested by [Dynamite_Jason](https://www.spigotmc.org/members/dynamite_jason.480515/). There was also resolved a bug with the reload command and the sendtitle command. This update made the things really stable and bug free. The last 1.4 version had 20 downloads, and one one star review.
> players do not see messages, they only see [info] message one, however i can see messages as server owner (Apple_Pie)

After some checks, there was no problem with the plugin, so no bugs were resolved in the next version. Here was a configuration error that was made by the author of the review. Again, in less that 24 hours, the 1.5 version was relased, because [Arthed](https://www.spigotmc.org/members/arthed.475942/) considered that 1.4 version was stable and a new version were necesary. There was improved the categories by adding fully customizable permissions for every autobroadcast category. In this version was also changed the help messages and improved some plugin messages by a better design of them.

## Features
The features that made the [Announcer+](https://www.spigotmc.org/resources/announcer.49294/) one of the best announcements plugin avaiable now are very important. A new feature of the plugin should be useful to server owners, and the project was made for every gamemode - normal servers, like Survival or Minigames and custom ones. For any server you need a custom announcement plugin, [Announcer+](https://www.spigotmc.org/resources/announcer.49294/) has features that can be enabled and disabled from the configuration file. If you're a server owner and you need a custom feature, we can do it. If we consider that it's awesome, we will add it to the plugin. If no, there is no problem, we can do a custom version only for your server! Here is a complete list with all the features that the plugin has. Please keep in mind, we will add a lot of new and amazing features to the plugin.

**1. The plugin is completly free -** we decided to make this plugin free. That means we will never make it paid, and we will not add premium paid addons. We think that good quality shouldn't be always premium, so that is the reason for we're working everyday free to bring you one of the best plugins of his kind on [SpigotMc](https://spigotmc.org/), alltime. But please keep in mind, the project is not really [open-source](https://en.wikipedia.org/wiki/Open-source_software), but it's free. If you want to support the project and help us to make this project better, you can find informations about how to donate [here](https://www.spigotmc.org/resources/announcer.49294/).

**2. Frequently updated -** working everyday to this plugin made our plans and dreams to become true. We work about 4-5 hours per day to improve the project, non-stop. The updates are posted only when we think that we did something great.

**3. Highly customizable -** as long it's your server, you're in control. You can customize almost anything, from messages, to prefixes, to error messages, permissions and so on. It's your server, so you can do anything you want. Feel free to make the plugin to look like it was made only for you if you want that. Setting up the colors to make sure that they're same like other colors from your server is always a great idea, and players will like this!

**4. Enabling and Disabling -** we made it easy for you. Now you can enable and disable almost anything from the configuration file. You can do it only with less than 3 clicks. After you made the changes, you can load them by reloading only the plugin. No need to reload the server or restart it, you can just write /announcer reload.

**5. Autobroadcast -** keep your players informed about anything you want. Announcing an event, your website, how to report a hacker, donation links, the forum link, vote links etc. is a good idea. You can do it frequently and really easy.

**6. Categories -** thanks to [Dynamite_Jason](https://www.spigotmc.org/members/dynamite_jason.480515/), you can now customize your autobroadcast messages. For example, you can use categories if you want to make only one group of players (wich has a custom permission that you can setup from the configuration file) see a list of autobroadcasts. You can also set a dealy for every category.

**7. PlaceholderAPI Support -** you can use PlaceholderAPI plugin to get a lot of placeholders that you can use in the broadcast and autobroadcast messages.

**8. Title Broadcast -** make announcements in a new way. You can send titles without any JSON format in-game to all online players, using the /sendtitle command.

**9. Fast reload -** no more reloads of the server that can make bugs to a lot of plugins. You can load changes faster with the /announcer reload command, in-game.


## Permissions
If you're using a permissions plugin (like [Groupmanager](https://github.com/essentials/Essentials/releases/tag/gm-final) or [PermissionsEX](https://dev.bukkit.org/projects/permissionsex)) you probably will want to use the permissions for the groupmanager plugins. For example, you can let only some groups to use the commands from Announcer+. You can use the following permissions:


an.broadcast - Make an announcement with the default prefix (that can be changed from the config.yml file) using the /broadcast, /bc or /anbc command, that will be seen by all online players.


an.title - Make a title announcement to all online players, using the /sendtitle, /st or /anst command.


an.admin - Access to all [Announcer+](https://www.spigotmc.org/resources/announcer.49294/) commands.


If you are not using a permissions plugin, you don't have to worry. Not anybody will can use the commands from [Announcer+](https://www.spigotmc.org/resources/announcer.49294/), and if you aren't using one only players with op will can use the commands from our plugin.
## Installation
The installation of the [Announcer+](https://www.spigotmc.org/resources/announcer.49294/) plugin is simple, and it should be easy. First of all you should download the latest version of the plugin. If you want to download it now, all you have to do is to click [here](https://www.spigotmc.org/resources/announcer.49294/download?version=211509).

After you've downloaded the plugin open your server's folder, then the plugins folder.



If you want to use [Placeholders API](https://www.spigotmc.org/resources/placeholderapi.6245/) you should download it too. You can download it by clicking [here](https://www.spigotmc.org/resources/placeholderapi.6245/download?version=210754). If you downloaded the plugin(s) open your server's folder, then the plugins folder.

![](https://i.imgur.com/ar09Yzb.png)


Drag and drop here the jar(s) that you've downloaded, then start your server.

## Configuration
After downloading the plugins and starting your server you should see, in the plugins folder, another folder that is named Announcer. Here you will see a config.yml file, and after oppening it you can start customizing the plugin for your server.

![](https://i.imgur.com/eaPRppn.png)

The configuration file starts with the broadcast feature. The broadcast is an announcement, in the chat, that will be seen by all online players. It can be formatted in-game by the staff member (or player) that write the broadcast command. If you want to enable the broadcast, leave the ![](https://i.imgur.com/yFiGNXb.png) how it is. If you want to disable this feature on your server, all you have to do is to change it, in your config.yml to false, like this:


![](https://i.imgur.com/a1UEVFs.png)

You can change the default prefix if you want. The prefix will appear when the /broadcast, /bc and /anbc commands are used. You can also customize the error messages. For the moment, there are only two error messages that can be customized, but in the next updates we plan to add more. The WrongCommand error appears when somebody types only /broadcast, without any argument. The NoPermission error appears when a player don't have the permission to use the broadcast commands. You can customize these messages if you want that.


_**5. Autobroadcast -** keep your players informed about anything you want. Announcing an event, your website, how to report a hacker, donation links, the forum link, vote links etc. is a good idea. You can do it frequently and really easy._

![](https://i.imgur.com/BbJ6fGC.png)

As the broadcast feature, you can enable and disable the autobroadcast. Keep ![](https://i.imgur.com/yFiGNXb.png) to true if you want to keep it enabled, and change to false to disable it. The prefix is a default one for all default autobroadcasts. If you want to customize more the autobroadcast feature, you can use the categories to see custom prefixes for a list of maximum 20 categories. You can change the default autobroadcast prefix and you can use colorcodes and placeholders.
The interval is the time, in seconds, between two messages, from the autobroadcast, will be shown in chat. If you set 30, there will be 30 seconds before every message from the autobroadcast.

You can add messages to the list, delete or change the default ones. All messages must be written between two '', like this:
![](https://i.imgur.com/xrrZfcJ.png)

As how already explained, the categories are autobroadcasts too, but they're more customizable. If you want to start using categories, you must enable them by changing from Categories: false to ![](https://i.imgur.com/dqa816j.png). If you want to let only a grup or a player to see the messages from a category, you must remove the # that is before "      Permission: 'an.category1'", as you can see below.
![](https://i.imgur.com/oIYdgwc.gif)

![](https://i.imgur.com/fP17A3c.png) Please pay attention to the spaces from the config. Moving or deleting them will generate error and will make the config don't work. You shouldn't remove any spaces from the config, they're very important.
![](https://i.imgur.com/ulWEDpM.png)

## Placeholders
If you want to use placeholders you need to download Placeholder API ([see installation](https://github.com/AnnouncerPlugin/AnnouncerPlus/wiki/Announcer--Wiki#installation)). The plugin can work without it, but you will not be able to use placeholders if you don't have it in your plugins folder.
You can read all placeholders [here](https://www.spigotmc.org/wiki/placeholderapi-placeholders/#wikiPage).

_List coming soon here._