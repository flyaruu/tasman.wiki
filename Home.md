Welcome to the docker.osgi wiki!

Service Discovery in Docker

The Docker daemon offers a very neat introspection API. Using simple JSON HTTP calls, we can find out exactly what is running on a host. Let's look at an example.

If I run the standard mysql docker container, I can run it like this:

```
docker run -e MYSQL_ROOT_PASSWORD=mysecretpassword -P mysql
```


```
  "NetworkSettings" : {
    "Gateway" : "172.17.42.1",
    "IPAddress" : "172.17.0.47",
    "Ports" : {
      "3306/tcp" : [ {
        "HostIp" : "0.0.0.0",
        "HostPort" : "49212"
      } ]
    }
```

http://progrium.com/blog/2014/09/10/automatic-docker-service-announcement-with-registrator/