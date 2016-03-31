# Docker installation & Exercise

## Installation

http://backports.debian.org/Instructions/  
https://docs.docker.com/v1.8/installation/debian/

## Exercise

https://github.com/N4SJAMK/contriboard-compose

- Install 'make'
- Install python-pip
- Install docker-compose with pip: `sudo pip install docker-compose`
- Clone Contriboard-compose repository (remember the hub branch!):

    sudo git clone https://github.com/N4SJAMK/contriboard-compose.git --branch hub --single-branch  
    cd contriboard-compose  
    sudo make clone  

- Let the docker-composer to build up containers from images using the docker-compose configs: `sudo docker-compose up -d`