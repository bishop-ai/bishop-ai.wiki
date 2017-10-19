### Contents
[Overview](#overview)  
[Install Git and Clone](#install-git-and-clone)  
[Install Node and NPM](#install-node-and-npm)  
[Install and Configure PM2](#install-and-configure-pm2)  
[Configure Apache2 Proxy](#configure-apache2-proxy)  
[Configure HTTPS](#configure-https)

***
# Overview
This guide should help you get started with hosting Bishop AI on your own server. While it is easy to run Bishop AI locally (just clone the repo, run `npm install` and `npm start`), you may want to host Bishop AI on a server that you can access remotely all the time. This guide assumes you are installing on an Ubuntu linux distribution on a service like [Linode](https://www.linode.com/) or [Digital Ocean](https://www.digitalocean.com/). This guide shows how to setup hosting through Apache2, but NGinx could be used as well if you prefer.

The steps are:
1. Install Git and clone the repository
2. Install Node.js and run `npm install` in the repository
3. Install PM2 to manage the Bishop AI ExpressJS app as a service
4. Setup Apache2 to proxy to the ExpressJS app 

# Install Git and Clone

To start, check out [this guide](https://www.digitalocean.com/community/tutorials/how-to-install-git-on-ubuntu-16-04) for installing Git from Digital Ocean.

Next, choose where to clone the repository. I typically use a 'repo' directory in my user folder and then clone repositories into that.

```sh
mkdir repo
cd repo
```

Now, clone the Bishop AI repository with `git clone https://github.com/bishop-ai/bishop-ai.git`.

# Install Node and NPM

Follow [this guide](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04) for installing Node.js on your server. I use NVM to manage my Node.js installation. Bishop AI supports Node version 6 and up.

After installing and verifying the installation using `node -v` and `npm -v`, cd to your cloned repository and run `npm install`.

# Install and Configure PM2

PM2 is an advanced, production process manager for Node.js. This allows your server to manage your Node.js app as a service and restart on failure or start when the system starts. This makes managing the starting and stopping of Bishop AI on your server much more easy.

To start take a look at [this quick start quide](http://pm2.keymetrics.io/docs/usage/quick-start/).

In my setup, I ran PM2 from a different directory than my cloned repository. This meant that for Bishop AI to be able to start and find plugins, I had to use a PM2 configuration file to set the exec cwd directory to the repository. See the config file below:

```js
module.exports = {
  apps : [
    {
      name      : 'bishop',
      script    : './repo/bishop-ai/server.js',
      cwd       : './repo/bishop-ai'
    }
  ]
};
```

# Configure Apache2 Proxy

Take a look at the [guide on Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-16-04) for setting up Apache2 on your server.

You can set up a reverse proxy so that a folder on a domain is directed to the Bishop AI ExpressJS server. Below is how to configure Apache to proxy both HTTP traffic and web socket traffic. The example shows the directory /bishop-ai/ as hosting the ExpressJS app. If you want the app to be hosted at the top level, just remove "bishop-ai/" from the redirects and proxies.

First make sure the Apache2 mods are installed:

```sh
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod proxy_http
sudo a2enmod proxy_wstunnel
```

In the Virtual Host file, add the following to redirect traffic to http://yourdomain.com/bishop-ai to http://localhost:3000.

```apache
ProxyRequests Off
ProxyPreserveHost On
ProxyVia Full
<Proxy *>
  Require all granted
</Proxy>

# Redirect calls to the polling transport to the ExpressJS app at port 3000
RewriteEngine On
RewriteCond %{QUERY_STRING} transport=polling
RewriteRule /(.*)$ http://localhost:3000/$1 [P,L]
 
# Redirect calls to the socket.io.js file to the ExpressJS app
RewriteRule /bishop-ai/socket.io/socket.io.js http://localhost:3000/socket.io/socket.io.js [P]

# Proxy web socket requests from /socket.io/ to the ExpressJS app
ProxyRequests off
ProxyPass /socket.io/ ws://localhost:3000/socket.io/
ProxyPassReverse /socket.io/ ws://localhost:3000/socket.io/

# Proxy all other calls from /bishop-ai/* to the ExpressJS app
ProxyPass /bishop-ai http://localhost:3000
ProxyPassReverse /bishop-ai http://localhost:3000
```

# Configure HTTPS

After all that work is done, you can add a free SSL certificate from [Let's Encrypt](https://letsencrypt.org/). Checkout the [Certbot](https://certbot.eff.org) site to find instructions for your setup.

To setup the renewal process as a cronjob enter `sudo crontab -e`

Your text editor will open the default crontab which is a text file with some help text in it. Paste in the following line at the end of the file, then save and close it:

```
15 3 * * * /usr/bin/certbot renew --quiet
```