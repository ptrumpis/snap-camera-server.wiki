## Configuration Overview
This article will explain the configuration options of your .env file.

#### Important Changes in v3.2
Since version 3.2 and higher, the application configuration is located in the config.yml file.  
In the future, please only use the config.yml file for application configuration values and the .env file for server and hosting configuration values.

#### Backwards compatibility
For backwards compatibility reasons, application configuration values will continue to be read from the .env file if any have been configured there and these values are missing or commented out in the config.yml file. Values from the config.yml file always take precedence over values from the .env file.

This backwards compatibility is available from version 3.2 to version 4.0 and will be deactivated thereafter.

### [Application Configuration (server < v3.2 only)](#application-options)
* [RELAY_SERVER](#relay_server)
* [RELAY_TIMEOUT](#relay_timeout)
* [ENABLE_WEB_SOURCE](#enable_web_source)
* [ENABLE_CACHE_IMPORT](#enable_cache_import)
* [MIRROR_SEARCH_RESULTS](#mirror_search_results)
* [IGNORE_ALT_MEDIA](#ignore_alt_media)
* [IGNORE_IMG_SEQUENCE](#ignore_img_sequence)

### [Docker Configuration](#docker-options)
* [MYSQL_USER](#mysql_user)
* [MYSQL_ROOT_PASSWORD](#mysql_root_password)
* [MYSQL_DATABASE](#mysql_database)
* [MYSQL_LOCAL_PORT](#mysql_local_port)
* [MYSQL_DOCKER_PORT](#mysql_docker_port)
* [ADMINER_DESIGN](#adminer_design)
* [ADMINER_LOCAL_PORT](#adminer_local_port)
* [ADMINER_DOCKER_PORT](#adminer_docker_port)
* [APP_LOCAL_PORT](#app_local_port)
* [APP_DOCKER_PORT](#app_docker_port)
* [NGINX_WWW_ROOT](#nginx_www_root)
* [NGINX_LOCAL_PORT](#nginx_local_port)
* [NGINX_DOCKER_PORT](#nginx_docker_port)

### [Advanced Configuration (Custom Hosting)](#advanced-options)
* [DB_HOST](#db_host)
* [DB_PORT](#db_port)
* [DB_NAME](#db_name)
* [DB_USER](#db_user)
* [DB_PASS](#db_pass)
* [PORT](#port)
* [STORAGE_SERVER](#storage_server)
* [STORAGE_PATH](#storage_path)
* [IMPORT_DIR](#import_dir)
* [MEDIA_DIR](#media_dir)
* [MEDIA_DIR_ALT](#media_dir_alt)

### [Default .env file >= v3.2](#default-env-file--v32-1)
### [Default .env file <= v3.1](#default-env-file--v31-1)

---

## Configuration Options

### Application Options
#### RELAY_SERVER
The full URL to another Snap Camera Server (Jaku's public server by default).

This will be your main source for downloading Snap Lenses.

Leave blank to disable.

#### RELAY_TIMEOUT
Time in milliseconds before requests to the relay server will be dropped (1000 milliseconds = 1 second).

This value will affect your search performance if a relay server is configured.

`6000` by default.

#### ENABLE_WEB_SOURCE
Enables `lens.snapchat.com` as source for your application search, but requires the signature patch to actually use them.

You can get the patch here:  
https://ptrumpis.github.io/snap-camera-signature-patch/

Can be `TRUE` or `FALSE`.

#### ENABLE_CACHE_IMPORT
Enables a special API to import Lenses from you local application cache.

Importing Lenses will always work by placing your Lenses inside the `/import` folder and creating database entries manually.

This option enables the easy way through:  
https://ptrumpis.github.io/snap-lens-cache-import/

Can be `TRUE` or `FALSE`.

#### MIRROR_SEARCH_RESULTS
Turns the special back up mode on/off (off by default).

Enabling this option will back up all lenses from your search results.

You can copy and paste in a creator link to back up all lenses of a specific creator.  
Or simply search for makeup to back up all makeup related lenses.

This is good to run your own backup server but can grow your disk usage rapidly if you do alot of searches.

Can be `TRUE` or `FALSE`.

#### IGNORE_ALT_MEDIA
Snap Lenses come with certain images and video files that are simply not required and will waste your disk space.

This option is turned on by default and there is no reason to turn it off.  
It's provided for legacy reasons only.

Can be `TRUE` or `FALSE`.

#### IGNORE_IMG_SEQUENCE
Similar to IGNORE_ALT_MEDIA.

This option is turned on by default and there is no reason to turn it off.  
It's provided for legacy reasons only.

Can be `TRUE` or `FALSE`.

---

### Docker Options
Usually you shouldn't touch these options (don't ask me for help if you change them).

They are useful if you are running other applications/servers and you need to change default ports for compatibility.

#### MYSQL_USER
A user name for your local MySQL Server.

`root` by default.

#### MYSQL_ROOT_PASSWORD
Root password for your local MySQL Server.

`123456` by default.

#### MYSQL_DATABASE
Name of the Snap Camera Server database.

`snapcamera` by default.

#### MYSQL_LOCAL_PORT
Local port of your local MySQL Server.

`3306` by default.

#### MYSQL_DOCKER_PORT
Docker port of your local MySQL Server.

`3306` by default.

#### ADMINER_DESIGN
Allows you to change the default design of your database manager (Adminer).

Try `dracula` for a dark design.

You can find different designs at:  
https://github.com/vrana/adminer/tree/master/designs

#### ADMINER_LOCAL_PORT
Local port of your Adminer database manager.

`8080` by default.

#### ADMINER_DOCKER_PORT
Docker port of your Adminer database manager.

`8080` by default.

#### APP_LOCAL_PORT
Local port of your Node.js application server.

`5645` by default.

#### APP_DOCKER_PORT
Docker port of your Node.js application server.

`5645` by default.

#### NGINX_WWW_ROOT
nginx web root directory inside your docker container.

`/var/www/snapcamera` by default.

#### NGINX_LOCAL_PORT
Local port of your nginx web server.

`80` by default.

#### NGINX_DOCKER_PORT
Docker port of your nginx web server.

`80` by default.

---

### Advanced Options
You should not touch these options if you are using the default configuration instructions with `docker compose.`  
They are commented out because Docker automatically manages these options for you in the docker-compose.yml file.

These values are intended for custom hosting solutions and represent the equivalent of Docker configuration.

#### DB_HOST
IP or Hostname of the database (MySQL) server.

`localhost` by default.

#### DB_PORT
Port of the database (MySQL) server.
`3306` by default.

#### DB_NAME
Name of the database (MySQL) server.

`snapcamera` by default.

#### DB_USER
Username of the database (MySQL) server.

`root` by default.

#### DB_PASS
Password of the database (MySQL) server.

`123456` by default.

#### PORT
Port of the Node.js application server.  
This is the actual Snap Camera Server.

`5645` by default.

#### STORAGE_SERVER
Full URL of the storage emulation server that will serve all the lens and image files.  
This is done by the nginx web server.

`http://studio-app.snapchat.com:80` by default.

#### STORAGE_PATH
Local server base path to store all lens and image files.  
The storage server will serve all files from this location.

`/var/lib/snapcamera` by default.

#### IMPORT_DIR
Directory for importing cached lenses and custom uploads.  
The content of this directory will be available through the storage server URL.  
(e.g. http://studio-app.snapchat.com:80/import/)

`import` by default.

#### MEDIA_DIR
Directory with default media files.  
The content of this directory will be available through the storage server URL.  
(e.g. http://studio-app.snapchat.com:80/snap-camera-media/)

`snap-camera-media` by default.

#### MEDIA_DIR_ALT
Directory with alternative default media files.  
The content of this directory will be available through the storage server URL.  
(e.g. http://studio-app.snapchat.com:80/snap-camera-media-alt/)

`snap-camera-media-alt` by default.

---

## Default .env file >= v3.2
```env
###########################
# Docker Configuration
###########################
MYSQL_USER=root
MYSQL_ROOT_PASSWORD=123456
MYSQL_DATABASE=snapcamera
MYSQL_LOCAL_PORT=3306
MYSQL_DOCKER_PORT=3306

#https://github.com/vrana/adminer/tree/master/designs
ADMINER_DESIGN=
ADMINER_LOCAL_PORT=8080
ADMINER_DOCKER_PORT=8080

APP_LOCAL_PORT=5645
APP_DOCKER_PORT=5645

NGINX_WWW_ROOT=/var/www/snapcamera
NGINX_LOCAL_PORT=80
NGINX_DOCKER_PORT=80

##############################################################
# Changes below this line are not required and not recommended
# Docker Compose will auto set everything correctly
# These values are meant for standalone usage without Docker
# Running inside a virtual machine for example
##############################################################

# values will be set by Docker if you run docker compose
#DB_HOST=localhost
#DB_PORT=3306
#DB_NAME=snapcamera
#DB_USER=root
#DB_PASS=123456
#PORT=5645
#STORAGE_SERVER=http://studio-app.snapchat.com:80
#STORAGE_PATH=/var/lib/snapcamera
#IMPORT_DIR=import
#MEDIA_DIR=snap-camera-media
#MEDIA_DIR_ALT=snap-camera-media-alt
```

---

## Default .env file <= v3.1
```env
###########################
# Application Configuration
###########################

# relay source for missing lenses, leave blank to disable
RELAY_SERVER=https://snapchatreverse.jaku.tv

# relay connection timeout in milliseconds
RELAY_TIMEOUT=6000

# https://github.com/ptrumpis/snap-camera-signature-patch
# web source unlocks all lenses even those created after January 25, 2023
# it requires a patched binary with disabled signature checks
ENABLE_WEB_SOURCE=TRUE

# https://github.com/ptrumpis/snap-lens-cache-import
# enable import of cached application lenses through special api
# if you run a public server, you should set this to FALSE
# otherwise anyone can upload files to your server
ENABLE_CACHE_IMPORT=TRUE

# mirrors and downloads all your search results
# comes with increased disk space usage
# but helps to back up lenses in case they disappear
MIRROR_SEARCH_RESULTS=FALSE

# ignore alternative media download
# turning it on has no downside and saves alot of disk space
# IGNORE_ALT_MEDIA takes precedence over IGNORE_IMG_SEQUENCE
IGNORE_ALT_MEDIA=TRUE
IGNORE_IMG_SEQUENCE=TRUE

###########################
# Docker Configuration
###########################
MYSQL_USER=root
MYSQL_ROOT_PASSWORD=123456
MYSQL_DATABASE=snapcamera
MYSQL_LOCAL_PORT=3306
MYSQL_DOCKER_PORT=3306

#https://github.com/vrana/adminer/tree/master/designs
ADMINER_DESIGN=
ADMINER_LOCAL_PORT=8080
ADMINER_DOCKER_PORT=8080

APP_LOCAL_PORT=5645
APP_DOCKER_PORT=5645

NGINX_WWW_ROOT=/var/www/snapcamera
NGINX_LOCAL_PORT=80
NGINX_DOCKER_PORT=80

##############################################################
# Changes below this line are not required and not recommended
# Docker Compose will auto set everything correctly
# These values are meant for standalone usage without Docker
# Running inside a virtual machine for example
##############################################################

# values will be set by Docker if you run docker compose
#DB_HOST=localhost
#DB_PORT=3306
#DB_NAME=snapcamera
#DB_USER=root
#DB_PASS=123456
#PORT=5645
#STORAGE_SERVER=http://studio-app.snapchat.com:80
#STORAGE_PATH=/var/lib/snapcamera
#IMPORT_DIR=import
#MEDIA_DIR=snap-camera-media
#MEDIA_DIR_ALT=snap-camera-media-alt
```
