###installation

- install [boot2docker](https://github.com/boot2docker/osx-installer/releases)
- install [docker compose](https://docs.docker.com/compose/install/)
- run `boot2docker init` to create a host docker vm (osx doesn't support docker)
- run `boot2docker start` to start the vm and docker service. when this is done it'll yell at you about some environment variables, add them to your `~/.bash_profile`.
- clone the repo you're working in, from the project root run `docker-compose up` this will build your images if necessary and run them.

###docker compose basics

- if your environment gets weird you can rebuild it at any time by running `docker-compose build`
- to run a command in the docker container run `docker-compose run web <command>` (i'm assuming the default container is named 'web', it may not be)
- you can also run `docker-compose run web /bin/bash` and you've basically logged into the container
- all the credentials for development will be in the `docker-compose.yml`

###caveats

because of the way our dockerfiles and docker-compose configs are set up right now the file permissions need to be managed manually in development. the dockerfile will carefully set up all necessary permissions for the app to run when it copies the codebase into the container on build, then when docker-compose sets up the shared folder for development it'll blow away all those files with the ones from your host filesystem.

tldr: if stuff is broken try `chmod -R 777` your `app/storage` or `storage` directory