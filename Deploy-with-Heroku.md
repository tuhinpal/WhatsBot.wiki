## Deploy Whatsbot with heroku is very simple. It is fully comptible with Heroku

### Requirements :
- Heroku account
- MongoDB
- YouTube Data API Key
- A Terminal (Gitpod \ GCP \ Local)

### Deploy :

1. _You Have to create a whatsapp session that Whatsbot can start. You can do it by cloning this repo and run <code>genToken.js</code> , You can follow these steps also_ 👇

- Tap this button 👇<br>
[![Gitpod](https://img.shields.io/badge/open--it--on-Gitpod-blue?logo=gitpod)](https://gitpod.io/#https://github.com/TheWhatsBot/WhatsBot)
- After that when Terminal appeared run these commands<br>

```
npm install

node genToken.js
```
- You will see a QR code, scan this QR code from your phone.
- After you successfully do that you will got a JSON output. Copy that it will be needed while you deploy.
