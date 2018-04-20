You can create a Docker container for the nanoNodeMonitor that works perfectly with your [Docker Nano Node](https://github.com/nanocurrency/raiblocks/wiki/Docker-node)!

# Pulling Docker image

    sudo docker pull nanotools/nanonodemonitor

# Running

    sudo docker run -d -p 80:80 -v ~:/opt --restart=unless-stopped nanotools/nanonodemonitor

This will create a directory called _nanoNodeMonitor_ inside your home directory with the _config.php_ inside it.
Edit it according to your needs and you're good to go!