# CODEKRAFT COOK MAKER

## Using Docker

### Clone the repo

    # Cloning Cook Maker locally
    git clone git@github.com:TheRealCodeKraft/cook-maker

### Create a fresh app

If you are linux based developper, you can just run `./cook-maker/docker/cook -a example` to cook an app called __example__, else : 

    # Build the docker image
    docker build -t cook-maker /path_to_cook-maker/docker
    # Go to your projet base camp
    cd ~/Projects
    # Run the cook maker
    docker run -it -v $(pwd):/build -e name=APPNAME --name cook-maker-APPNAME cook-maker
    # where APPNAME is the name of your application

It will results on a directory called with your app name (e.g. __example__) containing two folders named **api** and **frontend**.

### Launch app

For launching a cooked app, go to your projet folder with `cd ~/Projects/example` and then : 

#### Build it

    # Build dockers containers
    ./cook-build
    # OR
    docker-compose build

#### Launch it

    # Launch the whole app
    ./cook-up
    # OR
    docker-compose up
