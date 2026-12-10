[Personal Learning Record](../personalReflection.md) | [Session Notes](README.md)

# Session 6

## Topics covered

*Docker Orchestration with Docker Compose*

Real applications rarely run as a single container. Docker Compose lets you describe a whole multi-container application (services, networks and volumes) in one `docker-compose.yml` file and start or stop it with a single command such as `docker compose up -d`. It handles creating the shared network, creating persistent volumes, and starting the containers together.

This session worked through a series of examples of increasing complexity:

- **Two Apache web servers**, built from a custom Dockerfile and pulled from the `ubuntu/apache2` image, each serving a test page.
- **WordPress with a MariaDB database**, with a persistent volume so data survives restarts, plus a WP-CLI container for administration.
- **Three WordPress servers behind an Nginx reverse proxy**, which spread incoming requests across the servers (a simple load balancer). The logs show requests being handled by `wordpress1`, `wordpress2` and `wordpress3`.
- **A Minecraft server** run as a container, showing Compose is useful for any service and not just websites.

## Personal Notes and research following this session

**How this is used in a real working environment:** Compose is widely used to run a full application stack on a developer's machine, in test environments and on small production servers. The load-balancing example shows the same idea used to add capacity and resilience to busy websites.

https://www.geeksforgeeks.org/devops/docker-compose/

## Exercises and results

**Two Apache servers**

![docker compose build and start of two Apache containers](images/s6-compose-build-two-apache.png)

*Building a custom image and starting `apache-1` and `apache-2`.*

![docker compose up using the ubuntu/apache2 image](images/s6-compose-up-ubuntu-apache.png)

*A second example pulling `ubuntu/apache2` images and starting two containers.*

![Two browser windows each showing a Success page](images/s6-two-apache-success-pages.png)

*Both web servers serving their page.*

**WordPress and database**

![docker compose up for WordPress, MariaDB and WP-CLI](images/s6-compose-up-wordpress.png)

*Starting WordPress, MariaDB and WP-CLI with persistent volumes.*

![WordPress front page running locally](images/s6-wordpress-site.png)

*The WordPress site running locally.*

**WordPress behind an Nginx load balancer**

![docker compose up for three WordPress servers, Nginx and a database](images/s6-compose-up-wordpress-nginx.png)

*Three WordPress containers, an Nginx container, a database and WP-CLI all started together.*

![WordPress admin dashboard](images/s6-wordpress-admin-dashboard.png)

*Logged in to the WordPress admin dashboard through the Nginx proxy.*

![Container logs showing requests handled by wordpress1, wordpress2, wordpress3 and nginx](images/s6-nginx-load-balancer-logs.png)

*Logs from all containers showing requests being shared between the three WordPress servers.*

**Minecraft server**

![Minecraft multiplayer screen showing a server named test](images/s6-minecraft-server-docker.png)

*A Minecraft server running in Docker and visible from the game client.*

## Summary of learning

I learned how Docker Compose defines a whole multi-container application in one file and starts it with a single command. The examples built up from simple web servers to WordPress with a database and persistent volumes, and then to several WordPress servers behind an Nginx reverse proxy. Seeing the logs show requests spread across the three servers helped me understand load balancing and why volumes are needed to keep data.
