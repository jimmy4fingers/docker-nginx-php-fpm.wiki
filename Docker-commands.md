### compose "detached mode"
`docker-compose up -d`

### Stop all the running containers then Stop the Docker on your machine & restart it (if needed).
`docker stop $(docker ps -a -q)`

### bridge ip
`docker network inspect bridge`

### get the ip of the container
`docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container_name>`

### copy container file to mounted dir
`docker cp b07523ca08de:/usr/local/apache2/conf/httpd.conf C:/Users/jamesle/Documents/projects/php7-apache-node/my-httpd.conf`

### run command
`docker exec -i b07523ca08de bash -c "ls"`
