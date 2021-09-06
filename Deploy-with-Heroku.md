## Deploy Whatsbot with Heroku is very simple. It is fully compatible with Heroku

### Watch this tutorial on Youtube 
[![Watch it on Youtube](https://img.shields.io/badge/Watch%20it%20on%20youtube-red?logo=copy&style=for-the-badge "Watch it on Youtube")](https://youtu.be/PMFXWV2TD-0 "Watch it on Youtube")

### Requirements :
- Heroku account
- MongoDB
- YouTube Data API Key
- A Terminal to generate the Session (Local \ Repl)

### Deploy :

#### **1. _You Have to create a WhatsApp session that Whatsbot can start. You can do it by cloning this repo and run <code>genToken.js</code>, You can follow these steps also_** 👇

##### **Method 1**

- Open it in any terminal (NodeJS and Npm) and run the following codes


```
git clone https://github.com/TheWhatsBot/WhatsBot.git

cd WhatsBot

npm install

node genToken.js
```
- You will see a QR code, scan this QR code from your Phone's Whatsapp Web QR scanner.
- After you successfully do that you will get a JSON output. Copy that it will be needed while you deploy.

##### **Method 2**

Go to <code>https://ssh.cloud.google.com</code> or <code>https://labs.play-with-docker.com/</code>

- Run This

```
docker run jeeetpaul/whatsbot-session
```
- Scan QR Code with Whatsapp and copy the JSON

##### **Method 3 (For Mobile)**

Go to <code>https://ssh.cloud.google.com</code> or <code>https://labs.play-with-docker.com/</code>

- Run This

```
docker run -p 8080:8080  jeeetpaul/whatsbot-session-lite
```

- Open your 8080 Port
![Open 8080 Port GCP](https://firebasestorage.googleapis.com/v0/b/cdn-tuhin.appspot.com/o/1626708699fn6?alt=media&token=575783d2-1f99-4d87-aa29-10fcc17adf21)
- Scan QR Code with Whatsapp and copy the JSON

##### **Method 4**

- Open <code>https://web.whatsapp.com</code> (On PC) and login
- Open Developer Tools and go to console
- Paste this 👇

```
const WhatsBlob = document.createElement("a");
WhatsBlob.href = URL.createObjectURL(new Blob([JSON.stringify({
    WABrowserId: localStorage.getItem("WABrowserId"),
    WASecretBundle: localStorage.getItem("WASecretBundle"),
    WAToken1: localStorage.getItem("WAToken1"),
    WAToken2: localStorage.getItem("WAToken2")
})], { type: 'application/json' }));
WhatsBlob.download = "session.json";
document.body.appendChild(WhatsBlob);
WhatsBlob.dispatchEvent(
    new MouseEvent('click', {
        bubbles: true,
        cancelable: true,
        view: window
    })
);
```
- A file named `session.json` will be downloaded, Open that and copy.

#### **2. _Now you need MongoDB, You can create it for free. Follow these steps_** 👇

- Open <code>https://cloud.mongodb.com</code>
- Click the <code>Try MongoDB Cloud Now</code> Button
- Now you can Fill the Form or Sign Up with Google
- After Successfully Signed Up Type any Organization Name, Project Name and select any preferred language and click <code>Continue</code>
- You can see a Pricing Page select <code>Free</code> and click <code>Create a Cluster</code>
- Select AWS North America or Europe server only because Heroku's server is also located there and click <code>Create Cluster</code>
- Now you will see a cluster is creating
- click <code>Network Access</code> in Sidebar & click <code>Add IP Address</code>
- Now click <code>ALLOW ACCESS FROM ANYWHERE</code> and <code>Confirm</code> that
- click <code>Database Access</code> in Sidebar & click <code>Add New Database User</code>
- Now in Password Authentication Method type any Username and a Password and click <code>Add User</code>
- click <code>Clusters</code> in Sidebar & click <code>connect</code> & Select <code>Connect your application</code>
- Now you will see an URL containing <code>mongodb+srv://</code> Copy that and replace <code>< password ></code> with Your Previously chosen password (If you used any special character in password you have to url encode the password)
- You need this MongoDB URL to deploy Whatsbot

#### **3. _Now you need a Youtube Data API Key, follow these steps (Optional)_** 👇
- Open <code>https://console.cloud.google.com/</code> & create a project
- Go to <code>Apis & Services</code> and search <code>Youtube Data Api</code> you will found <code>YouTube Data API v3</code> select that and enable that
- Now again go to <code>Apis & Services</code> click <code>Credentials</code> and click <code>CREATE CREDENTIALS</code> & select <code>API Key</code>
- An API Key will be displayed Copy That it will need while you deploy Whatsbot

#### **4. _Now Everything is ready you can Deploy it, Follow these steps_** 👇

- Click this button 👇<br>
[![Deploy with Heroku](https://www.herokucdn.com/deploy/button.svg "Deploy with Heroku")](https://heroku.com/deploy?template=https://github.com/TheWhatsBot/WhatsBot "Deploy with Heroku")
- Give an APP Name
- Select the server according to your MongoDB server's Location, It will Speed Up Database intensive works
- <code>DEFAULT_TR_LANG</code> - It is the default translation language for Translator Module. Default Value is <code>en</code>
- <code>MONGODB_URL</code> - MongoDB url you grabbed before
- <code>PMPERMIT_ENABLED</code> - Enable Pmpermit or Disable it. Write <code>true</code> or <code>false</code>. Default Value is <code>true</code>
- <code>PMPERMIT_MUTETIME</code> - How many seconds an user get muted if he is spamming. Default is 30 Minutes (1800 Secs)
- <code>SESSION</code> - That JSON you grabbed before by running <code>genToken.js</code>
- <code>YT_DATA_API_KEY</code> - Youtube DATA API Key you grabbed before from GCP
- <code>OCR_SPACE_API_KEY</code> - OCR Space API Key. You can get the API Key from [here](https://ocr.space/OCRAPI)

#### **5. _It needed a Cron Job (> 30 mins) to keep the server alive. Follow these steps_** 👇
- Open <code>https://cron-job.org</code> its free
- Click Sign Up and Complete the Signup
- After that click <code>cronjobs</code> in navigation header & click <code>Create Cron Job</code>
- Give your heroku application url
- Schedule it in every 15 minutes
- Everything rest will be default
- click <code>Create Cronjob</code> to create a cron job

<br><br>

### You will not get any error if you follow these steps correctly. However, if you encountered any error, you can message at [Whatsbot Support](http://telegram.dog/whatsbotsupport) on Telegram.