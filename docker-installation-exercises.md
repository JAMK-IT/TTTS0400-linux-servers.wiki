# Docker installation & Exercise

For Docker and especially for Docker-Composer we need to do some stuff. We need to modify our `sources.list`, we need to install `make`, `python-pip`. And for Contriboard we need to clone the git repository and run the Docker-Composer to put up the containers. In the end we should be able to use Contriboard from out web browser.

## Installation

https://docs.docker.com/engine/installation/linux/debian/

## Exercise - Running Contriboard containers

https://github.com/N4SJAMK/contriboard-compose

- Install 'make'
- Install python-pip
- Install docker-compose with pip: `sudo pip install docker-compose`
- Clone Contriboard-compose repository (remember the hub branch!):

    sudo git clone https://github.com/N4SJAMK/contriboard-compose.git --branch hub --single-branch  
    cd contriboard-compose  
    sudo make clone  

- Let the docker-composer to build up containers from images using the docker-compose configs: `sudo docker-compose up -d`

And in the end go to your ip with your web browser, you should see:

![](http://i.imgur.com/T5kN2b6.png)