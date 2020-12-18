## Deploy Whatsbot with heroku is very simple. It is fully comptible with Heroku

### Requirements :
- VPS with SSH
- MongoDB
- YouTube Data API Key
- A Terminal (Gitpod \ GCP \ Local)

### Deploy :

#### **1. _You need a MongoDB, You can create it for free. Follow these steps_** 👇

- Open <code>https://cloud.mongodb.com</code>
- Click the <code>Sign Up</code> Button
- Now you can Fill the Form or Sign Up with Google
- After Successfully Signed Up Type any Organization Name, Project Name and select any preferred language and click <code>Continue</code>
- You can see a Pricing Page select <code>Free</code> and click <code>Create a Cluster</code>
- Select AWS North Amarica or Europe server only because heroku's server are also located there and click <code>Create Cluster</code>
- Now you will see a cluster is creating
- click <code>Network Access</code> in Sidebar & click <code>Add IP Address</code>
- Now click <code>ALLOW ACCESS FROM ANYWHERE</code> and <code>Confirm</code> that
- click <code>Database Access</code> in Sidebar & click <code>Add New Database User</code>
- Now in Password Authentication Method type an Username and a Password and click <code>Add User</code>
- click <code>Clusters</code> in Sidebar & click <code>connect</code> & Select <code>Connect your application</code>
- Now you will see an url containing <code>mongodb+srv://</code> Copy that and replace <code>< password ></code> with Your Previously chosen password (If you used any special character in password you have to url encode the password)
- You need this MongoDB url to deploy Whatsbot

#### **3. _Now you need a Youtube Data API Key, Follow these steps_** 👇
- Open <code>https://console.cloud.google.com/</code> & create a project
- Go to <code>Apis & Services</code> and search <code>Youtube Data Api</code> you will found <code>YouTube Data API v3</code> select that and enable that
- Now again go to <code>Apis & Services</code> click <code>Credentials</code> and click <code>CREATE CREDENTIALS</code> & select <code>API Key</code>
- An API Key will be displayed Copy That it will need while you deploy Whatsbot

#### **4. _Now Everything is ready you can Deploy it, Follow these steps_** 👇
- Require NodeJS and NPM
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
- Run genToken.js and scan the QR using your Phone's Whatsapp Web and copy the output after a successful try
```
node genToken.js
```
- Create a file called <code>session.json</code> and paste the code
```
nano session.json

// paste and crtl + o to save
```
- 

<br><br>

### You will not get any error if you follow these steps correctly. However if you encountered any error you can do a message at [T Projects](http://telegram.dog/t_projects) on Telegram.