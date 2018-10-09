# Server Setup

### Setup Server in Forge

Laravel.forge.com > Create Server > Digital Ocean > 5GiB

```
Name:	Whisper
IP Address:	104.248.63.224
```

### Connect Github to Forge

Laravel.Forge.com > Settings > Source Control

### Point A record 

- for betterstudentrecruiting.com to IP: `104.248.63.224`

### Create site in forge

- Forge > Select Server > Add Site `git@github.com:mabusagency/whisper`

Update .env file

Forge > Sites > Environment > Edit Environment

```
APP_URL=http://betterstudentrecruiting.com
APP_NAME=Whisper
```

---

### To connect to server via SSH

Add Local SSH key to agent
    ssh-add ~/.ssh/id_rsa

Copy public key, and add to Forge > Servers > SSH Keys

    vi ~/.ssh/id_rsa.pub

Connect to server via terminal

    ssh forge@104.248.63.224

Type "yes" if prompted


---

### Setup Sequal Pro

Create new connection > Select `SSH` option

- MySQL Host: 127.0.0.1
- Username: forge
- Password: <password here>
- Database: whisper
- SSH Host: 104.248.63.224
- SSH User: forge
- SSH Password: (leave blank - make sure you can connect to server via SSH)


---

### Test locally before going live

sudo vi /private/etc/hosts
104.248.63.224  betterstudentrecruiting.com


---

### Oct 09 2018

Create symlink for local test campaigns

```
ln -sf /home/forge/betterstudentrecruiting.com/storage/app/public/campaigns /home/forge/betterstudentrecruiting.com/public
```