[![dev-demo](https://user-images.githubusercontent.com/1638767/29144176-ec7cac6e-7d92-11e7-87b9-ad45a3ad6e49.gif)](https://user-images.githubusercontent.com/1638767/29144180-ee00e28a-7d92-11e7-8678-16f1c99b8536.gif)

Installation Requirements
==========================

crowi-plus Repository
----------------------

```bash
git clone https://github.com/weseek/crowi-plus.git
```

Dependencies to build and run server
-------------------------------------

crowi-plus requires following tools.

- node.js
- npm
- yarn

It is recommended to use node.js version manager like [nodebrew](https://github.com/hokaccha/nodebrew) or [nodist](https://github.com/marcelklehr/nodist).

### Versions confirmed to work

```bash
$ node -v
v6.11.3

$ npm -v
4.6.1

$ yarn --version
1.1.0
```

### Install `npm@4` globally

```bash
yarn global add npm@4
```

### Retrieve packages for crowi-plus

```bash
yarn
```

This may take a long time.


Preparing Data Stores
======================

In order to run crowi-plus, MongoDB is required at least.  
And ElasticSearch is also needed when using full text search function.

[weseek/crowi-plus-docker-compose](https://github.com/weseek/crowi-plus-docker-compose) provides an easy way to boot these servers.

```bash
git clone https://github.com/weseek/crowi-plus-docker-compose.git
cd crowi-plus-docker-compose
docker-compose -f docker-compose.dev.yml up
```

`crowi-plus.dev.yml` is the configuration file for development and includes settings for these:

|Product|Port|Desc|
|---|---|---|
|MongoDB|27017||
|Redis|6379||
|ElasticSearch|9200||
|[(TBD) mongo-express](https://github.com/mongo-express/mongo-express)||Web-based MongoDB admin interface|
|[elasticsearch-head](https://github.com/mobz/elasticsearch-head)|9100|A web front end for an Elasticsearch cluster|


Configure crowi-plus
---------------------

Edit `config/env.dev.js` of crowi-plus repository and activate following lines:

```javascript
REDIS_URL: 'redis://localhost:6379/crowi',
ELASTICSEARCH_URI: 'http://localhost:9200/crowi',
```

then, crowi-plus will connect to Redis and ElasticSearch that are provided by crowi-plus-docker-compose.


Appendix
---------

### *For Windows Developers*

The following `Vagrantfile` may be useful.

```ruby
Vagrant.configure(2) do |config|
  config.vm.box = "envimation/ubuntu-xenial-docker"

  #### provision
  ### change mirror (activate if you need)
  #config.vm.provision "shell", inline: <<-SHELL
  #  sed -i.bak -e "s%http://archive.ubuntu.com/ubuntu/%http://ftp.iij.ad.jp/pub/linux/ubuntu/archive/%g" /etc/apt/sources.list
  #SHELL
  ### install packages
  config.vm.provision :shell, :inline => "apt-get update && apt-get install -q -y tmux git nano less"
  ### clone crowi-plus-docker-compose for development
  config.vm.provision :shell, privileged: false, inline: <<-SHELL
    git clone -q https://github.com/weseek/crowi-plus-docker-compose.git crowi-plus
  SHELL

  ## port forwarding
  # HTTPS Proxy
  #config.vm.network "forwarded_port", guest: 443, host: 443, host_ip: "127.0.0.1"
  # App
  #config.vm.network "forwarded_port", guest: 3000, host: 3000, host_ip: "127.0.0.1"
  # MongoDB
  config.vm.network "forwarded_port", guest: 27017, host: 27017, host_ip: "127.0.0.1"
  # Redis
  config.vm.network "forwarded_port", guest: 6379, host: 6379, host_ip: "127.0.0.1"
  # ElasticSearch
  config.vm.network "forwarded_port", guest: 9200, host: 9200, host_ip: "127.0.0.1"
  # elasticsearch-head
  config.vm.network "forwarded_port", guest: 9100, host: 9100, host_ip: "127.0.0.1"

  # Provider Options
  config.vm.provider "virtualbox" do |vb|
    vb.customize ["modifyvm", :id, "--memory", "1024"]
  end

  # don't replace insecure key
  config.ssh.insert_key = false
end
```


Run the server with watching file changes
=========================================

Now you can launch server to develop.

The most recommended developing flow is:

1. `npm run build:dev:watch` to build the client and watch file changes
    * This keeps webpack running, and trigger rebuilding the client when detects changes on file systems
    * Reloading browser will be also triggered
    * `Ctrl-C` to terminate
1. `npm run server` to launch server on the another prompt
    * This boots an [Express](https://github.com/expressjs/express) server, and triggers restart action when detects changes on file systems
    * `Ctrl-C` to terminate
1. Edit any file and save it


List of npm commands
=====================

e.g. `npm run build`

|command|desc|
|--|--|
|`build`|Same to `build:dev`|
|`build:dev`|Build the client|
|`build:dev:watch`|Watch and Re-build the client|
|`build:prod`|Build the client for production|
|`server`|Same to `server:dev:watch`|
|`server:dev`|Launch the server|
|`server:dev:watch`|Watch and Re-start the server|
|`server:prod`|Launch the server for production|
|`start`|Run `build:prod` and `server:prod`|


Configuration
==============

(TBD)


Debug
======

(TBD)

Well-known Build Problems
==========================

Building `node-sass` fail
--------------------------

### *NOTE: For Windows Developers*

Depending on environment, you may get such an error outputs:

```
(snip)

ERROR in ./node_modules/css-loader!./node_modules/sass-loader/lib/loader.js!./resource/css/crowi.scss
Module build failed: Error: Missing binding C:\Users\Someone\dev\crowi-plus\node_modules\node-sass\vendor\win32-x64-48\binding.node
Node Sass could not find a binding for your current environment: Windows 64-bit with Node.js 6.x
Found bindings for the following environments:
  - Windows 32-bit with Node.js 6.x
This usually happens because your environment has changed since running `npm install`.
Run `npm rebuild node-sass --force` to build the binding for your current environment.
    at module.exports (C:\Users\Someone\dev\crowi-plus\node_modules\node-sass\lib\binding.js:15:13)

(snip)
```

In order to solve this problem, it is necessary to rebuild `node-sass` package, which requires python 2.7.
The most easiest way is to install [windows-build-tools](https://github.com/felixrieseberg/windows-build-tools) globally.

```bash
yarn global add windows-build-tools
npm rebuild node-sass --force
```
