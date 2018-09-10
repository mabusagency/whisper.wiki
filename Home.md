# Server Setup

### Setup Server in Forge

Laravel.forge.com > Create Server > Digital Ocean > 5GiB

```
Name:	Whisper
IP Address:	104.248.63.224
Username:	forge
Sudo Password: mBiCkIshZVBEOGdhmRFC
Database Password: m07dqkWC33coVCNg35Dj
```

### Connect Github to Forge

Laravel.Forge.com > Settings > Source Control

### Point A record 

- for betterstudentrecruiting.com to IP: `104.248.63.224`

### Create site in forge

- Forge > Select Server > Add Site `git@github.com:mabusagency/whisper`

---

Add Local SSH key to agent

    ssh-add ~/.ssh/id_rsa

Copy public key, and add to Forge > Servers > SSH Keys

    vi ~/.ssh/id_rsa.pub

