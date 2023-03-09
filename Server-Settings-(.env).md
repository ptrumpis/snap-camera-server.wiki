## Configuration Overview
This article will explain the configuration options from your .env file

#### Application Overview
* RELAY_SERVER
* ENABLE_WEB_SOURCE
* ENABLE_CACHE_IMPORT
* MIRROR_SEARCH_RESULTS
* IGNORE_ALT_MEDIA
* IGNORE_IMG_SEQUENCE

#### Docker Overview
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
#### ENABLE_WEB_SOURCE
#### ENABLE_CACHE_IMPORT
#### MIRROR_SEARCH_RESULTS
#### IGNORE_ALT_MEDIA
#### IGNORE_IMG_SEQUENCE

### Docker Options
#### MYSQL_USER
#### MYSQL_ROOT_PASSWORD
#### MYSQL_DATABASE
#### MYSQL_LOCAL_PORT
#### MYSQL_DOCKER_PORT
#### ADMINER_DESIGN
#### ADMINER_LOCAL_PORT
#### ADMINER_DOCKER_PORT
#### APP_LOCAL_PORT
#### APP_DOCKER_PORT
#### NGINX_WWW_ROOT
#### NGINX_LOCAL_PORT
#### NGINX_DOCKER_PORT

## default .env
```env
###########################
# Application Configuration
###########################

# relay source for missing lenses, leave blank to disable
RELAY_SERVER=https://snapchatreverse.jaku.tv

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