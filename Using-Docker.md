# CODEKRAFT COOK MAKER

## Using Docker

The Docker Cook Maker produces 4 containers via docker-compose : 
* **postgres** : the postgres container providing full access to a local postgres database
* **redis** : the redis container providing full access to a local redis database
* **api** : the container in charge to execute the rails server for the generated api
* **frontend** : the container in charge to execute de node server for the generated frontend

![Docker Compose](https://github.com/TheRealCodeKraft/cook-maker/raw/master/docs/images/docker-compose.png)

### Quick install and example creation

For a first install or an example test, just follow this commands.

    # Cloning Cook Maker locally
    git clone https://github.com:TheRealCodeKraft/cook-maker
    # Cook a new example app
    ./cook-maker/docker/cook -a example
    # Go to the fresh example folder 
    cd example
    # Build the example app
    ./tools/cook-build
    # Launch the example app
    ./tools/cook-up
    # Create db Schema
    ./tools/cook-db
    # Seed the database
    ./tools/cook-seed

After that, just co
nnect to [http://localhost:3002](http://localhost:3002) and magic will appear !

### Step by Step install

#### Clone the repo

    # Cloning Cook Maker locally
    git clone git@github.com:TheRealCodeKraft/cook-maker

#### Create a fresh app

If you are linux based developper, you can just run `./cook-maker/docker/cook -a example` to cook an app called __example__, else : 

    # Build the docker image
    docker build -t cook-maker /path_to_cook-maker/docker
    # Go to your projet base camp
    cd ~/Projects
    # Run the cook maker
    docker run -it -v $(pwd):/build -e name=example --name cook-maker-example cook-maker

Just replace **example** with your own app name.

It will results on a directory called with your app name (e.g. __example__) containing two folders named **api** and **frontend**.

#### Launch app

For launching a cooked app, go to your projet folder with `cd ~/Projects/example` and then : 

##### Build it

    # Build dockers containers
    ./cook-build
    # OR
    docker-compose build

##### Launch it

    # Launch the whole app
    ./cook-up
    # OR
    docker-compose up

##### Create and Seed Database

**Attention** The app must be up to create and seed database !

For first launch, you will create the base database and seed id. If you are linux based developper, just use `./cook-db` and `./cook-seed`,else : 

    # Create the database
    docker-compose run api rake db:migrate
    # Seed the database
    docker-compose run api rake db:seed

##### Accessing the front

You will be now able to connect on [http://localhost:3002](http://localhost:3002).

A default admin user is set up. You can find the defaut data in `api/.codekraftrc`.