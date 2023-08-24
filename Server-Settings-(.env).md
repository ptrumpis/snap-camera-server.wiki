## Configuration Overview
This article will explain the configuration options of your .env file

### Application Configuration
* RELAY_SERVER
* RELAY_TIMEOUT
* ENABLE_WEB_SOURCE
* ENABLE_CACHE_IMPORT
* MIRROR_SEARCH_RESULTS
* IGNORE_ALT_MEDIA
* IGNORE_IMG_SEQUENCE

### Docker Configuration
* MYSQL_USER
* MYSQL_ROOT_PASSWORD
* MYSQL_DATABASE
* MYSQL_LOCAL_PORT
* MYSQL_DOCKER_PORT
* ADMINER_DESIGN
* ADMINER_LOCAL_PORT
* ADMINER_DOCKER_PORT
* APP_LOCAL_PORT
* APP_DOCKER_PORT
* NGINX_WWW_ROOT
* NGINX_LOCAL_PORT
* NGINX_DOCKER_PORT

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

You can get the patch here: https://ptrumpis.github.io/snap-camera-signature-patch/

Can be `TRUE` or `FALSE`.

#### ENABLE_CACHE_IMPORT
Enables a special API to import Lenses from you local application cache.

Importing Lenses will always work by placing your Lenses inside the `/import` folder and creating database entries manually.

This option enables the easy way through: https://ptrumpis.github.io/snap-lens-cache-import/

Can be `TRUE` or `FALSE`.

#### MIRROR_SEARCH_RESULTS
Turns the special back up mode on/off (off by default).

Enabling this option will back up all lenses from your search results.

You can copy and paste in a creator link to back up all lenses of a specific creator. Or simply search for makeup to back up all makeup related lenses.

This is good to run your own backup server but can grow your disk usage rapidly if you do alot of searches.

Can be `TRUE` or `FALSE`.

#### IGNORE_ALT_MEDIA
Snap Lenses come with certain images and video files that are simply not required and will waste your disk space.

This option is turned on by default and there is no reason to turn it off. It's provided for legacy reasons only.

Can be `TRUE` or `FALSE`.

#### IGNORE_IMG_SEQUENCE
Similar to IGNORE_ALT_MEDIA.

This option is turned on by default and there is no reason to turn it off. It's provided for legacy reasons only.

Can be `TRUE` or `FALSE`.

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

You can find different designs at: https://github.com/vrana/adminer/tree/master/designs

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

## default .env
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
```