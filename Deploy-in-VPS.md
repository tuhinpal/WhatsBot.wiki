## Deploy Whatsbot in VPS or Local Machine is very simple.

### Watch this tutorial on Youtube 
[![Watch it on Youtube](https://img.shields.io/badge/Watch%20it%20on%20youtube-red?logo=copy&style=for-the-badge "Watch it on Youtube")](https://youtu.be/jlXjXVsYkV8 "Watch it on Youtube")


### Requirements :
- VPS with SSH or Local Machine
- MongoDB
- YouTube Data API Key

### Deploy :

#### **1. _You need a MongoDB, You can create it for free. Follow these steps_** 👇

- Open <code>https://cloud.mongodb.com</code>
- Click the <code>Try MongoDB Cloud Now</code> Button
- Now you can Fill the Form or Sign Up with Google
- After Successfully Signed Up Type any Organization Name, Project Name and select any preferred language and click <code>Continue</code>
- You can see a Pricing Page select <code>Free</code> and click <code>Create a Cluster</code>
- Select any datacenter's location and any cloud service provider and click <code>Create Cluster</code>
- Now you will see a cluster is creating
- click <code>Network Access</code> in Sidebar & click <code>Add IP Address</code>
- Now click <code>ALLOW ACCESS FROM ANYWHERE</code> and <code>Confirm</code> that
- Click <code>Database Access</code> in Sidebar & click <code>Add New Database User</code>
- Now in Password Authentication Method type an Username and a Password and click <code>Add User</code>
- Click <code>Clusters</code> in Sidebar & click <code>connect</code> & Select <code>Connect your application</code>
- Now you will see an url containing <code>mongodb+srv://</code> Copy that and replace <code>< password ></code> with Your Previously chosen password (If you used any special character in password you have to url encode the password)
- You need this MongoDB url to deploy Whatsbot

#### **2. _Now you need a Youtube Data API Key, Follow these steps_** 👇
- Open <code>https://console.cloud.google.com/</code> & create a project
- Go to <code>Apis & Services</code> and search <code>Youtube Data Api</code> you will found <code>YouTube Data API v3</code> select that and enable that
- Now again go to <code>Apis & Services</code> click <code>Credentials</code> and click <code>CREATE CREDENTIALS</code> & select <code>API Key</code>
- An API Key will be displayed Copy That it will need while you deploy Whatsbot

#### **3. _Now Everything is ready you can Deploy it, Follow these steps_** 👇
- Require NodeJS and NPM<br><code>https://nodejs.org/</code>
- Clone the Repo
```
git clone https://github.com/TheWhatsBot/WhatsBot.git
```

- Go To its directory
```
cd WhatsBot
```

- Install Requirements
```
npm install
```
- Run <code>genToken.js</code> and scan the QR using your Phone's Whatsapp Web and copy the output after a successful try
```
node genToken.js
```
- A file called <code>session.json</code> will be created after you successfully authenticated 

- Open <code>config.js</code> and add the values
```
nano config.js

// pmpermit_enabled - "true" or "false"
// mongodb_url - paste the MongoDB url
// pmpermit_mutetime - In seconds
// yt_data_api_key - YT Data Api key
// default_tr_lang - Default translation language

crtl + o to save
```

- Start the server (Development)
```
npm start
```
- Start the server (Using ForeverJS)
```
npm install forever -g
forever start main.js
```

<br><br>

### You will not get any error if you follow these steps correctly. However if you encountered any error you can do a message at [Whatsbot Support](http://telegram.dog/whatsbotsupport) on Telegram.