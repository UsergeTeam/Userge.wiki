# Deployment

## Quick Start

#### What Are Config Vars? 

*Config vars are basically the variables which configures or modifies userbot's settings for functions which are the basic necessities of plugins.You have to set the proper mandatory vars to make It functional and to start basic features of bot.*<br>
*You can leave non mandatory vars for now and can add them later.*

#### Mandatory Vars
*UserGe has 4 mandatory vars and these are:*

1.**API_ID**

2.**API_HASH**

3.**DATABASE_URL**

4.**LOG_CHANNEL_ID** 

**For complete VARS list along with description, [CHECKOUT](https://github.com/UsergeTeam/Userge/blob/beta/config.env.sample)**

#### How to get values of these mandatory vars?
*I'm going to show you guys how to get values of these mandatory vars?*

*So first two vars are* **API_ID** *and* **API_HASH**

*Let's start getting these vars values*

1.**Go to** [my.telegram.org](https://my.telegramorg) **then enter your phone number with your country code.**

2.**After you are logged in click on** ***Api Development Tools***.

3.**Enter Anything as app name and app short name, enter my.telegram.org in url section**

4.**Boom! You have got your API_ID and API_HASH.**

*So next var is* **DATABASE_URL**

*Let's start getting this var value*

1.**First Go to** [cloud.mongodb.com](https://cloud.mongodb.com) **then sign up there.**

2.**You will see an option Build a Cluster Click there** 👇👇
![This](https://telegra.ph/file/46e58355fe5bf648c8108.jpg)

3.**Then you will see Plan selecting section, i have shown it below**👇👇
![This](https://telegra.ph/file/714afabd905531eedc275.jpg)
**Select free shared cluster plan.**

4.**You will see region and server section, select all this shown below👇👇**
![This](https://telegra.ph/file/69b46491ca2143438bc19.jpg)
**Then click create cluster.**

![This](
https://telegra.ph/file/268f44ba7e1c25f77b1ec.jpg)
**You have to wait for sometime at this page☝️☝️.**

5.**After done click on network access👇👇**

![This](https://telegra.ph/file/015a4446592b0ec20a834.jpg)

**You will see an access panel and select allow access from anywhere👇👇**
![This](https://telegra.ph/file/8229e06fc38c87e8880ff.jpg)

**Then click Confirm and wait for sometime till it gets done.**

6.**After done click on clusters again**👇👇

![This](https://telegra.ph/file/751706c4dc096843ff06c.jpg)

7.**Then click on connect👇👇**
![This](https://telegra.ph/file/83c30132c4fc2b639f669.jpg)

8.**Then enter anything as username and password but don't use special symbols like @#$ etc, click on create mongodb user.**

9.**then select connect to cluster method then select and select python3.6 or later as verison then copy the url and replace password with your password and dbname with test.**

10.**Cool you have got your DATABASE_URL**

*So next var is* **LOG_CHANNEL_ID**
*for this just make a new **private** channel on telegram and get id of that channel and put it in the value along with -*

 `[Getting Channel ID]`
  You can get Channel ID by following methods:
   * Add `@MissRose_bot` and send `/id`.

OR

   * Send a message to Channel and click on that message » Select **Copy Link** » message link will look like this `https://t.me/22441677554/5 (https://t.me/{channel_id}/{message_id})` copy channel_id (i.e. `22441677554`) » add `-100` in starting of copied channel_id and paste it in vars. `[Example LOG ID: -10022441677554]`
---
## Non-Mandatory Vars
 
*UserGe has many non-mandatory vars which are used for extra features*

**For a list of all the mandatory and non-mandatory vars** **Go to** [**list**](https://github.com/UsergeTeam/Userge/blob/beta/config.env.sample)

*So i have already shown you guys how to get the values of mandatory vars*, *now it is time to show you guys how to get values of non-mandatory vars*

*So first var is* **LOAD_UNOFFICIAL_PLUGINS** 

*Set the value to True if you like to use unofficial plugins*

*Second var is* **WORKERS** 

*set the number of workers count you want, default are 4*

*Third and Fourth vars are* **G_DRIVE_CLIENT_ID** *and*
**G_DRIVE_CLIENT_SECRET**

*These vars are used for gdrive features*

**So let's start getting values of these vars**

1.**Go to https://console.developers.google.com/**

2.**Sign in with your Google account**

3.**You will see a dashboard like this👇👇** 
![](https://telegra.ph/file/2763b33134d486925ee4c.jpg) 

4.**Search for Drive API and enable it**

5.**Then click on create project👇👇**

![](https://telegra.ph/file/cdc2b1ff2c4a7316b3c9e.jpg) 

6.**Write anything as name👇👇**

![](https://telegra.ph/file/96e2a696183ea51f0e886.jpg) 
**Click create👆👆**

7.**Click Create credentials👇👇**

![](https://telegra.ph/file/e22bef29e3fff8e752760.jpg) 

8.**Click QAuth consent screen👇👇**

![](https://telegra.ph/file/a582c16d9c8d24a2846b7.jpg) 

9.**Select external and click create👇👇**

![](https://telegra.ph/file/dec4a53a721811c35086e.jpg) 

10.**Enter anything as application name then click save**

11.**Then you will see a dashboard like this👇👇**

![](https://telegra.ph/file/e3a3faa84eae7de5a20cd.jpg) 

12.**Click credentials👇👇**

![](https://telegra.ph/file/283fd1bee4c070d81a65d.jpg) 

13.**Select QAuth Client id👇👇**

![](https://telegra.ph/file/998ef37a6f1602a68f94d.jpg) 

14.**Select desktop app and enter the name then click create👇👇**

![](https://telegra.ph/file/b9f4a0114c61432de3d3f.jpg) 

15.**Boom! You have got your client id and client secret👇👇**

![](https://telegra.ph/file/b7b01299c2dfc019936bf.jpg)

*Fifth var is* **G_DRIVE_IS_TD**

*Set it to True if your drive is TEAMDRIVE*

*Sixth Var is* **G_DRIVE_INDEX_LINK** 

*Enter your index link here if you want a sharable link for your drive files*

*Seventh var is* **DOWN_PATH**

*Set name to your working directory*

*Eighth var is* **PREFERRED_LANGUAGE**

*Your Languge ( ex: if english => 'en' )*