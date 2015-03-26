Service Discovery using the Docker API

This part is loosely based on Jeff Linsay's excellent blog [here](http://progrium.com/blog/2014/09/10/automatic-docker-service-announcement-with-registrator/)

On any host running Docker containers there is a Docker daemon process. This Docker daemon offers a very nice API using simple JSON HTTP calls. All docker functions are exposed through this API (starting, stopping, building, etc.) but for service discovery I'll just use it as a 'read-only' source: We'll just use it to do discover what is running. Let's look at an example.

If I run the standard mysql docker container, I can run it like this:

```
docker run -e MYSQL_ROOT_PASSWORD=mysecretpassword -P mysql
```
The '-e' switch sets an environment variable, this particular one is required for mysql, and the '-P' switch lets docker publish this container's ports to a randomly chosen port on the host.

If I inspect that container using the HTTP/JSON API it looks like [this](json_info).

It's quite a blob of information and I won't go into all the details, but for now these parts are interesting:

```
"Env" : [ "MYSQL_ROOT_PASSWORD=mysecretpassword",
   "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
   "MYSQL_MAJOR=5.6",
   "MYSQL_VERSION=5.6.23"
]
```
and especially:
```
  "NetworkSettings" : {
    "Ports" : {
      "3306/tcp" : [ {
        "HostIp" : "0.0.0.0",
        "HostPort" : "49212"
      } ]
    }
```
Using this information I can sort of make out that this is, in fact, a mysql database, running on port 49212. 

For any kind of meaningful service discovery this is not enough: We basically now know there is *probably* some kind of mysql service running at 49212. At the very least we'd like to know for sure that this is indeed a mysql service, and also we'll need to tag or annotate it so we can publish which instance it is or any other info the consumer might need to know.

The good news is that we can easily add extra environment parameters to our call without needing to create a new image.

