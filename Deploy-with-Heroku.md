## Deploy Whatsbot with heroku is very simple. It is fully comptible with Heroku

### Requirements :
- Heroku account
- MongoDB
- YouTube Data API Key
- A Terminal (Gitpod \ GCP \ Local)

### Deploy :

#### **1. _You Have to create a whatsapp session that Whatsbot can start. You can do it by cloning this repo and run <code>genToken.js</code> , You can follow these steps also_** 👇

- Tap this button 👇<br>
[![Gitpod](https://img.shields.io/badge/open--it--on-Gitpod-blue?logo=gitpod)](https://gitpod.io/#https://github.com/TheWhatsBot/WhatsBot)
- After that when Terminal appeared run these commands<br>

```
npm install

node genToken.js
```
- You will see a QR code, scan this QR code from your Phone's Whatsapp Web QR scanner.
- After you successfully do that you will got a JSON output. Copy that it will be needed while you deploy.

#### **2. _Now you need a MongoDB, You can create it for free. Follow these steps_** 👇

- Open <code>https://cloud.mongodb.com</code>
- Tap the <code>Sign Up</code> Button
- Now you can Fill the Form or Sign Up with Google
- After Successfully Signed Up Type any Organization Name, Project Name and select any preferred language and tap <code>Continue</code>
- You can see a Pricing Page select <code>Free</code> and tap <code>Create a Cluster</code>
- Select AWS North Amarica or Europe server only because heroku's server are also located there and Tap <code>Create Cluster</code>
- Now you will see a cluster is creating
- Tap <code>Network Access</code> in Sidebar & Tap <code>Add IP Address</code>
- Now Tap <code>ALLOW ACCESS FROM ANYWHERE</code> and <code>Confirm</code> that
- Tap <code>Database Access</code> in Sidebar & Tap <code>Add New Database User</code>
- Now in Password Authentication Method type an Username and a Password and tap <code>Add User</code>
- Tap <code>Clusters</code> in Sidebar & Tap <code>connect</code> & Select <code>Connect your application</code>
- Now you will see an url containing <code>mongodb+srv://</code> Copy that and replace <code>< password ></code> with Your Previously chosen password (If you used any special character in password you have to url encode the password)
- You need this MongoDB url to deploy Whatsbot

#### **3. _Now you need a Youtube Data API Key, Follow these steps_** 👇
- Open <code>https://console.cloud.google.com/</code> & create a project
- Go to <code>Apis & Services</code> and search <code>Youtube Data Api</code> you will found <code>YouTube Data API v3</code> select that and enable that
- Now again go to <code>Apis & Services</code> tap <code>Credentials</code> and tap <code>CREATE CREDENTIALS</code> & select <code>API Key</code>
- An API Key will be displayed Copy That it will need while you deploy Whatsbot

#### **4. _Now Everything is ready you can Deploy it, Follow these steps_** 👇

- Tap this button 👇<br>
[![Deploy with Heroku](https://www.herokucdn.com/deploy/button.svg "Deploy with Heroku")](https://heroku.com/deploy?template=https://github.com/https://github.com/TheWhatsBot/WhatsBot "Deploy with Heroku")
- Give an APP Name
- Select the server according to your MongoDB server's Location, It will Speed Up Database intensive works
- <code>DEFAULT_TR_LANG</code> - It is the default translation language for Translator Module. Default Value is <code>en</code>
- <code>MONGODB_URL</code> - MongoDB url you grabbed before
- <code>PMPERMIT_ENABLED</code> - Enable Pmpermit or Disable it. Write <code>true</code> or <code>false</code>. Default Value is <code>true</code>
- <code>PMPERMIT_MUTETIME</code> - How many seconds an user get muted if he is spamming. Default is 30 Minutes (1800 Secs)
- <code>SESSION</code> - That JSON you grabbed before by running <code>genToken.js</code>
- <code>YT_DATA_API_KEY</code> - Youtube DATA API Key you grabbed before from GCP

#### **5. _It needed a Cron Job (> 30 mins) to keep the server alive. Follow these steps_** 👇
- Open <code>https://cron-job.org</code> its free
- Tap Sign Up and Complete the Signup
- After that tap <code>cronjobs</code> in navigation header & tap <code>Create Cron Job</code>
- Give your heroku application url
- Schedule it in every 15 minutes
- Everything rest will be default
- Tap <code>Create Cronjob</code> to create a cron job

<br><br>

### You will not get any error if you follow these steps correctly. However if you encountered any error you can do a message at [T Projects](http://telegram.dog/t_projects) on Telegram.