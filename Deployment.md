# Deployment

## Quick Start

#### What Are Config Vars? 

*Config vars are basically the variables which configures or modifies userbot's settings for functions which are the basic necessities of plugins.You have to set the proper mandatory vars to make It functional and to start basic features of bot.*<br>
*You can leave non mandatory vars for now and can add them later.*

#### Mandatory Vars
*UserGe has 4 mandatory vars and these are:*

1. **API_ID**

2. **API_HASH**

3. **DATABASE_URL**

4. **LOG_CHANNEL_ID** 

**For complete VARS list along with description, [CHECKOUT](https://github.com/UsergeTeam/Userge/blob/beta/config.env.sample)**

Now we going to know how to get values of these mandatory vars.

1. *First two vars are* **API_ID** *and* **API_HASH**

a) **Go to** [**my.telegram.org**](https://my.telegramorg) **then enter your phone number with your country code.**

b) **After you are logged in click on** ***Api Development Tools***.

c) **Enter Anything as app name and app short name, enter my.telegram.org in url section**

**Boom! You have got your API_ID and API_HASH.**


2. *Next var is* **DATABASE_URL**

a) **First Go to** [**cloud.mongodb.com**](https://cloud.mongodb.com) **then sign up there.**

b) **You will see an option Build a Cluster Click there** 👇👇
![This](https://telegra.ph/file/46e58355fe5bf648c8108.jpg)

c) **Then you will see Plan selecting section, i have shown it below**👇👇
![This](https://telegra.ph/file/714afabd905531eedc275.jpg)
**Select free shared cluster plan.**

d) **You will see region and server section, select all this shown below👇👇**
![This](https://telegra.ph/file/69b46491ca2143438bc19.jpg)
**Then click create cluster.**

![This](
https://telegra.ph/file/268f44ba7e1c25f77b1ec.jpg)
**You have to wait for sometime at this page☝️☝️.**

e) **After done click on network access(can see option under security section of above image)**

**You will see an access panel and select allow access from anywhere👇👇**
![This](https://telegra.ph/file/8229e06fc38c87e8880ff.jpg)

**Then click Confirm and wait for sometime till it gets done.**

f)**After done click on clusters again**

g) **Then click on connect👇👇**
![This](https://telegra.ph/file/83c30132c4fc2b639f669.jpg)

h) **Then enter anything as username and password but don't use special symbols like @#$ etc, click on create mongodb user.**

i) **then select connect to cluster method then select and select python3.6 or later as verison then copy the url and replace password with your password and dbname with test.**

j) **Cool you have got your DATABASE_URL**

3.*Next var is* **LOG_CHANNEL_ID**
*for this just make a new **private** channel on telegram and get id of that channel and put it in the value along with -*

 `[Getting Channel ID]`
  You can get Channel ID by following methods:
   * Add `@MissRose_bot` and send `/id`.

              **OR**

   * Send a message to Channel and click on that message » Select **Copy Link** » message link will look like this `https://t.me/22441677554/5 (https://t.me/{channel_id}/{message_id})` copy channel_id (i.e. `22441677554`) » add `-100` in starting of copied channel_id and paste it in vars. `[Example LOG ID: -10022441677554]`
---
## Non-Mandatory Vars
 
*UserGe has many non-mandatory vars which are used for extra features*

**For a list of all the mandatory and non-mandatory vars** **Go to** [**list**](https://github.com/UsergeTeam/Userge/blob/beta/config.env.sample)

 *Now gonna show you how to get values of non-mandatory vars*

1. *first var is* **LOAD_UNOFFICIAL_PLUGINS** 

*Set the value to True if you like to use unofficial plugins*

2. *Second var is* **WORKERS** 

*set the number of workers count you want, default are 4*

3. *Next vars are* **G_DRIVE_CLIENT_ID** *and*
**G_DRIVE_CLIENT_SECRET**

*These vars are used for gdrive features*

**So let's start getting values of these vars**

a) **Go to [https://console.developers.google.com/](https://console.developers.google.com/)**

b) **Sign in with your Google account**

c) **You will see a dashboard like this👇👇** 
![](https://telegra.ph/file/2763b33134d486925ee4c.jpg) 

d) **Search for Drive API and enable it**

e) **Then click on create project👇👇**

![](https://telegra.ph/file/cdc2b1ff2c4a7316b3c9e.jpg) 

f) **Write anything as name👇👇**

![](https://telegra.ph/file/96e2a696183ea51f0e886.jpg) 
**Click create👆👆**

g) **Click Create credentials👇👇**

![](https://telegra.ph/file/e22bef29e3fff8e752760.jpg) 

h) **Click QAuth consent screen👇👇**

![](https://telegra.ph/file/a582c16d9c8d24a2846b7.jpg) 

i) **Select external and click create👇👇**

![](https://telegra.ph/file/dec4a53a721811c35086e.jpg) 

j) **Enter anything as application name then click save**

**Then you will see a dashboard like this👇👇**

![](https://telegra.ph/file/e3a3faa84eae7de5a20cd.jpg) 

k) **Click credentials👇👇**

![](https://telegra.ph/file/283fd1bee4c070d81a65d.jpg) 

l) **Select QAuth Client id👇👇**

![](https://telegra.ph/file/998ef37a6f1602a68f94d.jpg) 

m) **Select desktop app and enter the name then click create👇👇**

![](https://telegra.ph/file/b9f4a0114c61432de3d3f.jpg) 

**Boom! You have got your client id and client secret👇👇**

![](https://telegra.ph/file/b7b01299c2dfc019936bf.jpg)

4. *Next var is* **G_DRIVE_IS_TD**

*Set it to True if your drive is TEAMDRIVE*

5. *Next Var is* **G_DRIVE_INDEX_LINK** 

*Enter your index link here if you want a sharable link for your drive files*

6. *Next var is* **DOWN_PATH**

*Set name to your working directory*

7. *Next var is* **PREFERRED_LANGUAGE**

*Your Languge ( ex: if english => 'en' )*

8. *Next var is* **CURRENCY_API**

*It is used for currency converter & exchange rate plugin*

**So let's start getting value of this var**

a) **Click on get your free api key👇👇**

![](https://telegra.ph/file/ab0b4ce9e84355717d7cb.jpg)

b) **Enter your email, Fill the captcha and click get your free api key👇👇**

![](https://telegra.ph/file/08d143dbd9ed128d82a32.jpg)

c) **Check your email inbox which you entered, you will get a confirmation mail with your api key, confirm your email and you can use your api key**

9. *Next var is* **OCR_SPACE_API_KEY**

**It is used for reading text from images (OCR) module**

**So let's start getting value of this var**

a) **Go to** [**http://eepurl.com/bOLOcf**](http://eepurl.com/bOLOcf) **and sign up**

b) **After that follow instructions given below in the image👇👇**

![](https://telegra.ph/file/4acadf356632fa10e27be.jpg) 

**Done you have got your OCR_SPACE_API_KEY**

10. *Next var is* **WEATHER_DEFCITY** 

**add default city for weather, eg- Delhi, India**

11. *Next var is* **SPAM_WATCH_API**

**It bans the spamwatch banned users in the groups wherever you are admin**

**Get SpamWatch API from [**@SpamWatch**](https://t.me/spamwatch) in Telegram**

12. *Next var is* **OPEN_WEATHER_MAP**

**You need to get Weather API From** [**https://openweathermap.org/**](https://openweathermap.org/) 

**So let's start getting value of this var**

a) **You will see a dashboard like this after going to website, Click on API👇👇**

![](https://telegra.ph/file/1df0ca4a74c759f162d38.jpg) 

b) **Click on sign up and sign up there👇👇**

![](https://telegra.ph/file/fad561412fa58ae5f6884.jpg) 

c) **After Signing up Click on API keys👇👇**

![](https://telegra.ph/file/67ff0730fe26eb7d5f36b.jpg) 

d) **You have got your api key :) 👇👇**

![](https://telegra.ph/file/7225b7fd50ec647a2481d.jpg) 

13. *Next var is* **REMOVE_BG_API_KEY**

**This API is used for the removing background from image (removebg) module**

**So let's start getting value of this var**

a) **Go to** [**https://www.remove.bg/api**](https://www.remove.bg/api) 

b) **Click on Get API key👇👇**

![](https://telegra.ph/file/6c874a5f9fc5c499446c0.jpg) 

c) **Click on Tools and API👇👇**

![](https://telegra.ph/file/426ccb3423eadde40009c.jpg) 

d) **Select API integration and click on API Docs👇👇**

![](https://telegra.ph/file/c307e1150338db0247b66.jpg) 

e) **Click Get API key👇👇**

![](https://telegra.ph/file/6c874a5f9fc5c499446c0.jpg) 

f) **Click show👇👇**

![](https://telegra.ph/file/33758118d1a20b9f69203.jpg) 

**Boom! You have got your api key**

14. *Next var is* **G_DRIVE_PARENT_ID**

**We need to enter the gdrive folder id for drive feature**

**So let's start getting value of this var**


a) **Go to [**drive.google.com**](drive.google.com) open the folder that u want to add ,Observe url.**

## For Folder Id

**https://drive.google.com/folderview?id=12Ncm5VjoGIKT12eA-cgFOqRZWzVf749v** 

**12Ncm5VjoGIKT12eA-cgFOqRZWzVf749v**
*This is ur folder's parent id*

## For TD(team Drive) id 

**https://drive.google.com/drive/mobile/folders/0AFU0CuwgEOaWUj9PVb?sort=13&direction=a**

**0AFU0CuwgEOaWUj9PVb** *This your TD parent id*

*📌It's just a demo , don't use the same Id 😂😳*

15. *Next var is* **CMD_TRIGGER**

**set command prefix**

16. *Next var is* **SUDO_TRIGGER**

**set command prefix for SUDO users**

17. *Next var is* **UPSTREAM_REPO**

**Set the value of this to https://github.com/UsergeTeam/Userge**

18. *Next var is* **FINISHED_PROGRESS_STR**

**single character for finished progress**

19. *Next var is* **UNFINISHED_PROGRESS_STR**

**single character for unfinished progress**

20. *Next var is* **CUSTOM_PACK_NAME**

** You can add custom name for your sticker pack**

21. *Next var is* **ALIVE_MEDIA**

**set your own custom media for .alive or   you can disable it by putting value 'nothing'   
Accepted formats for the Value of "ALIVE_MEDIA"
I) a link to message: https://t.me/theuserge/8   
II) chat and message id separated by |: -1005545442|84565**

   
22. *Next var is* **INSTA_ID**

**It is required for private post downloader**

**Enter your Instagram username**

23. *Next var is* **INSTA_PASS**

**It is also required for private post downloader**

**enter your Instagram password**

## Only if you are using Heroku 

24. *var is* **HEROKU_API_KEY**

**get it from http://dashboard.heroku.com/account**

25. *Next var is* **HEROKU_APP_NAME**

**Enter given app name to the heroku app**

