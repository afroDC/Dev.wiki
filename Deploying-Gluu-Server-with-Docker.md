This is a developmental build of Gluu Server utilizing docker containers. Currently working on troubleshooting SCIM. 

Note: With these instructions, the bind address automatically assigns to your eth0 (`(ifconfig eth0 | grep -oP 'inet addr:\K\S+')`) port for quick testing. In a hypothetical production environment you would want to keep everything on localhost except for oxauth.

Install Docker:

```
sudo apt install docker.io
sudo apt install docker
```

Run Consul to use as a key-value store for the config-init values to be called by the other Gluu Server container modules:

```
sudo docker run -d \
    --name consul \
    --net=host \
    consul agent \
    -server \
    -bind=$(ifconfig eth0 | grep -oP 'inet addr:\K\S+') \
    -retry-join=$(ifconfig eth0 | grep -oP 'inet addr:\K\S+') \
    -bootstrap \
    -client=$(ifconfig eth0 | grep -oP 'inet addr:\K\S+') \
    -ui
```

Here we run config-init, which is similar to setup.py in a standard Gluu Server deployment.

Note: This task must finish before you can continue on. To check, run `docker ps -a` and make sure the config-init image has `EXITED`, which signals the task has completed. Make sure to change the following variables:

domain: The domain name of your Gluu Server.
email:  Self explanatory
admin-pw: This is the password used to log in to Gluu and also your LDAP.
org-name: Your organization

```
sudo docker run -d \
    gluufederation/config-init:3.1.1_dev \
    --kv-host $(ifconfig eth0 | grep -oP 'inet addr:\K\S+') \
    --kv-port 8500 \
    --domain <enter-domain-here> \
    --email '<email-here>' \
    --admin-pw <password-here> \
    --org-name '<organization-here>' \
    --save
```

Now run openLDAP first, as oxAuth and oxTrust require it to run successfully. 

```
sudo docker run -d \
    --name openldap-master \
    -e GLUU_KV_HOST=$(ifconfig eth0 | grep -oP 'inet addr:\K\S+') \
    -e GLUU_LDAP_INIT=true \
    -e SERVICE_NAME=ldap-master \
    -e GLUU_LDAP_INIT_HOST=$(ifconfig eth0 | grep -oP 'inet addr:\K\S+') \
    -e GLUU_LDAP_INIT_PORT=1389 \
    -p 1389:1389 \
    gluufederation/openldap:3.1.1_dev
```

Next we're going to initialize the oxAuth and oxTrust containers.

```
sudo docker run -d \
    --name oxauth \
    -e GLUU_KV_HOST=$(ifconfig eth0 | grep -oP 'inet addr:\K\S+') \
    -e GLUU_LDAP_URL=$(ifconfig eth0 | grep -oP 'inet addr:\K\S+'):1389 \
    -e SERVICE_NAME=oxauth \
    -p 8081:8080 \
    gluufederation/oxauth:3.1.1_dev
```

Note here we need to change the `--add-host=<enter-domain-here>:..` to match the domain from our instance of `config-init`

```	
sudo docker run -d \
    --name oxtrust \
    -e GLUU_KV_HOST=$(ifconfig eth0 | grep -oP 'inet addr:\K\S+') \
    -e GLUU_LDAP_URL=$(ifconfig eth0 | grep -oP 'inet addr:\K\S+'):1389 \
    -e SERVICE_NAME=oxtrust \
    --add-host=<enter-domain-here>:$(ifconfig eth0 | grep -oP 'inet addr:\K\S+') \
    -p 8082:8080 \
    gluufederation/oxtrust:3.1.1_dev
```

Now run NGINX in lieu of Apache2 in a standard Gluu Server installation.

```	
sudo docker run -d \
    --name nginx \
    -e GLUU_KV_HOST=$(ifconfig eth0 | grep -oP 'inet addr:\K\S+') \
    -e GLUU_OXAUTH_BACKEND=$(ifconfig eth0 | grep -oP 'inet addr:\K\S+'):8081 \
    -e GLUU_OXTRUST_BACKEND=$(ifconfig eth0 | grep -oP 'inet addr:\K\S+'):8082 \
    -e SERVICE_NAME=nginx \
    -p 80:80 \
    -p 443:443 \
    gluufederation/nginx:3.1.1_dev
```