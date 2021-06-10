You can create a Docker container for the nanoNodeMonitor that works perfectly with your [Docker Nano Node](https://github.com/nanocurrency/raiblocks/wiki/Docker-node)!

### Pulling Docker image

    sudo docker pull nanotools/nanonodemonitor

### Running

#### Standalone

    sudo docker run -d -p 80:80 -v ~:/opt --restart=unless-stopped nanotools/nanonodemonitor

This will create a directory called _nanoNodeMonitor_ inside your home directory with the _config.php_ inside it.
Edit it according to your needs and you're good to go!

#### Docker Compose

1. Create a directory called _nano_ and go inside it: `mkdir nano && cd nano`

2. Create a new file called _docker-compose.yml_ with the following contents:

```
version: '3'
services:
  monitor:
    image: "nanotools/nanonodemonitor:latest"
    restart: "unless-stopped"
    ports:
     - "80:80"
    volumes:
     - "~:/opt"
  node:
    image: "nanocurrency/nano:V22.0"
    restart: "unless-stopped"
    ports:
     - "7075:7075"
     - "127.0.0.1:7076:7076"
     - "127.0.0.1:7078:7078"
    volumes:
     - "~:/root"
```
3. Nice! Now execute `sudo docker-compose up -d` to start everything.

4. Inside your home directory you will find a new directory called _nanoNodeMonitor_, edit the _config.php_: `cd ~/nanoNodeMonitor`

5. You will have to change the node IP to: `nano_node_1`. Edit the other things as well if you want to.

6. Done! 
