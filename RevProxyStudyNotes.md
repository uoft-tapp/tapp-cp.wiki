# study up on how to configure reverse proxy in front of our microservices

note first challenge is the reverse proxy

Here's a very clear blog post that sets out to solve a very similar problem as to what we are trying to do. 
(Our situation might be more complex as one of our microservices needs to access the other)

[https://diarmuid.ie/blog/using-nginx-as-a-reverse-proxy-for-developing-microservice-with-docker-compose/](https://diarmuid.ie/blog/using-nginx-as-a-reverse-proxy-for-developing-microservice-with-docker-compose/)

wow, a docker-compose implementation that really looks nice:

[https://github.com/diarmuidie/docker-compose-reverse-proxy-example](https://github.com/diarmuidie/docker-compose-reverse-proxy-example)