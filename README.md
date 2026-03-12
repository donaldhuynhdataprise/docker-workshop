# docker-workshop
Workshop Codespaces

A few docker commands to get started.

docker --version

docker run -it ubuntu

lets us see the containers exited
docker ps -a

remove the exited containers
docker rm $(docker ps -aq)


add --rm to remove when exit
docker run -it --entrypoint=bash --rm python:3.9.16
# add -slim to get a smaller version

This allows us to set a volume where we can link files from our current directory and map it inside the container
docker run -it --entrypoint=bash -v $(pwd):/don/test --rm python:3.9.16

exit to exit

bash command
cat to open files




