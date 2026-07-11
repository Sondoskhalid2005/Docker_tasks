# Part-1

- docker pull alpine
- docker run --name alpine_sleeper alpine
- docker run -d alpine
- docker exec alpine sleep 1000
- docker run -d alpine
- docker ps -a
- docker attach 31faecde148c
- docker exec 31faecde148c sleep 1000
- docker stop 31faecde148c
- docker rm 31faecde148c
- docker rmi -f alpine



# Part-2

- docker pull ubuntu
- docker run --name ubuntu-server ubuntu 
- docker run -d ubuntu sh -c 'while true; do echo "Input website:"; read website; echo "Searching.."; sleep 1; curl http://$website; done'
- docker exec -it --user root f6b25b2d5042 /bin/sh
- apt-get update && apt-get install -y curl
- docker commit f6b25b2d5042 fix-ubuntu-script
- sudo docker exec -it f6b25b2d5042 sh -c 'while true; do echo "Input website:"; read website; echo "Searching.."; sleep 1; curl http://$website; done'
