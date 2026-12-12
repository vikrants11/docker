# docker
Task 1 History
 1  docker --version
 2  docker pull nginx
 3  docker run -d --name mycont nginx
 4  docker ps -a
 5  docker stop mycont
 6  docker rm mycont

Task 2 History
 8  mkdir docker-assesment
 9  cd docker-assesment/
 10  nano index.html
 11  nano dockerfile
 12  docker build -t student_website:v1 .
 13  mv dockerfile dockerfile.yml
 14  docker build -t student_website:v1 .
 15  nano dockerfile.yml
 16  docker build -t student_website:v1 .
 17  nano dockerfile.yml
 18  mv dockerfile.yml dockerfile
 19  docker build -t student_website:v1 .

Task 3 History
 24  docker network create Docker
 25  docker network ls
 26  docker volume create custom
 27  docker volume ls
 28  docker volume ls -a
 29  docker run -d --name cont1 --network Docker nginx
 30  docker run -d --name cont2 --network Docker nginx
 31  docker ps
 32  docker network inspect Docker

Task 4
