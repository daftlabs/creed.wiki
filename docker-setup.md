###installation 

*(deprecated)*
- install [boot2docker](https://github.com/boot2docker/osx-installer/releases)
- install [docker compose](https://docs.docker.com/compose/install/)
- run `boot2docker init` to create a host docker vm (osx doesn't support docker)
- run `boot2docker start` to start the vm and docker service. when this is done it'll yell at you about some environment variables, add them to your `~/.bash_profile`.
- clone the repo you're working in, from the project root run `docker-compose up` this will build your images if necessary and run them.

*(end deprecation)*

Now docker uses docker-toolbox (https://www.docker.com/toolbox).

- run `docker-machine create -d virtualbox boot2docker-vm` creates the VM
- run `docker-machine env boot2docker-vm` this will list the details of the newly created VM
- run `eval "$(docker-machine env boot2docker-vm)"` to set your ssh client credentials
- clone the repo you're working in (make sure you include all of the submodules)
- from the root of the directory run `docker-compose up` this will build the project in your VM
- **On your initial setup, you might get an error here depending on how the Dockerfile is set up. That's ok. Consult your project ReadMe. Move on if there are no additional steps.**
- run `docker-compose run web composer install`
- Enter the docker container with code `docker-compose run web /bin/bash`
    - run `php artisan migrate`
        - if missing database, create one with MySQL client, then run again
    - run `npm install`
    - run `grunt`


###docker compose basics

- if your environment gets weird you can rebuild it at any time by running `docker-compose build`
- to run a command in the docker container run `docker-compose run web <command>` (i'm assuming the default container is named 'web', it may not be)
- you can also run `docker-compose run web /bin/bash` and you've basically logged into the container with code
    - or `docker-machine ssh boot2docker-vm` will give you ssh access to the container
- all the credentials for development will be in the `docker-compose.yml`

###caveats

because of the way our dockerfiles and docker-compose configs are set up right now the file permissions need to be managed manually in development. the dockerfile will carefully set up all necessary permissions for the app to run when it copies the codebase into the container on build, then when docker-compose sets up the shared folder for development it'll blow away all those files with the ones from your host filesystem.

tldr: if stuff is broken try `chmod -R 777` your `app/storage` or `storage` directory