###installation 

Now docker uses docker-toolbox (https://www.docker.com/toolbox).

- run `docker-machine create default` creates the VM
- run `docker-machine env default` this will list the details of the newly created VM copy the export statements that are output to your `~/.bash_profile`
- clone the repo you're working in (make sure you include all of the submodules)
- from the root of the directory run `docker-compose up` this will build the project in your VM
  - **`docker-compose up` runs in the foreground and must be left running for your environment to be active, because most applications are set up to expose port 80, you will only be able to run one at a time.**
- on a fresh repository you will probably have to run one or all of
  - run `docker-compose run web composer install`
  - run `docker-compose run web npm install`
  - run `docker-compose run web bower install`
      **You may need to append '--allow-root' to get bower to install**
  - run `docker-compose run web grunt`
  - you probably saw all these run during the build, because of that composer may rate limit you - follow the instructions to set an oauth token to get around the rate limit.
    - everything has to run twice because shared folders, get over it


###docker compose basics

- if your environment gets weird you can rebuild it at any time by running `docker-compose build`
- to run a command in the docker container run `docker-compose run web <command>` (i'm assuming the default container is named 'web', it may not be)
- you can also run `docker-compose run web /bin/bash` and you've basically logged into the container with code
    - or `docker-machine ssh default` will give you ssh access to the container
- all the credentials for development will be in the `docker-compose.yml`

###caveats

because of the way our dockerfiles and docker-compose configs are set up right now the file permissions need to be managed manually in development. the dockerfile will carefully set up all necessary permissions for the app to run when it copies the codebase into the container on build, then when docker-compose sets up the shared folder for development it'll blow away all those files with the ones from your host filesystem.

tldr: if stuff is broken try `chmod -R 777` your `app/storage` or `storage` directory

*(deprecated)*
- install [boot2docker](https://github.com/boot2docker/osx-installer/releases)
- install [docker compose](https://docs.docker.com/compose/install/)
- run `boot2docker init` to create a host docker vm (osx doesn't support docker)
- run `boot2docker start` to start the vm and docker service. when this is done it'll yell at you about some environment variables, add them to your `~/.bash_profile`.
- clone the repo you're working in, from the project root run `docker-compose up` this will build your images if necessary and run them.

*(end deprecation)*