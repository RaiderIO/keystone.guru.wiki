# Docker compose
Keystone.guru can run locally on your own machine through Docker Compose. This isn't going to be a tutorial how to set _that_ up, there's plenty of guides online to get you started on Docker + Docker Compose. I have it set up using the following:

* Rancher Desktop
* WSL2
* Code checked out _inside_ WSL2 VM, under `/home/<user>/Git/keystone.guru`
* JetBrains Gateway to connect to the WSL2 VM and run a remote editor
* JetBrains Client to edit my code using PhpStorm

# Rancher Desktop
## Preferences:
* WSL: Do not enable networking tunnel (this will break any connections you want to create to like the local database)
* WSL -> Integrations: Expose Rancher Desktop's Docker socket to WSL distros: YES (click all that apply)
* Container Engine -> General: dockerd (moby)
* Kubernetes: Do not enable Kubernetes

## Images
![image](https://github.com/Wotuu/keystone.guru/assets/811809/7b275e05-3ef2-49c7-b7d4-9ef0c55f1a09)

I had to manually pull the images, otherwise I'd get authentication problems. Not sure why but that's what solved it.

# First Startup

## Prepare Docker Compose
** The following is written from the top of my head, it may not get you running completely **

From the host machine, start up a terminal (or a Linux Shell directly in the WSL2 container)
```
# Install NPM dependencies (I use node v16.20.1 and npm version v8.19.4)
npm i

# Build all images. This may take 30 minutes because the Keystone.guru images requires a bunch of things that take a long time
docker-compose build

# Spin up all environments
docker-compose up

# Connected to Keystone.guru container
docker exec -it keystone.guru-app /bin/bash
```

## .env file
Copy `.env.docker.example` to `.env` and place it in the root of the project. Go over it and see if there's something you may want to fill in. Probably not but still.

## Version file
You may need to edit the file `version` in the root of the project to contain the current version of Keystone.guru, such as `v6.9.5`. Otherwise it will not be able to find any Javascript/CSS files. It should be done automatically but sometimes it doesn't do it.

![image](https://github.com/Wotuu/keystone.guru/assets/811809/cdf8fa85-9d25-4acd-b42a-b1f37851e08d)


## Map tiles
Finally, you need to place the map tiles in the `public/images/tiles` folder. Contact me to receive the tiles as they're like 15GB big, I cannot just check them in version control (nor should they be there).

## Init Keystone.guru
From inside the Keystone.guru container, run the following commands to get started:
```
# Install all dependencies 
composer install

# Generate an encryption key
php artisan key:generate

# Initialize Keystone.guru, migrate/create the database, seed it with data, set right some permissions in some folders
php artisan environment:update local
```

# Connecting
## Site
Now that everything is set up, point your browser to `http://localhost:8008` and it should work! If not contact me and we'll get it sorted out.

## Database
Username and password are in the `.env` file. You can also change them there before the first startup.

![image](https://github.com/Wotuu/keystone.guru/assets/811809/b9b9ed92-519d-4a3a-b165-0dd1581a3b7d)
