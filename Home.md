Welcome to the docker-websphere wiki!

docker build -t docker-websphere .


sudo docker run -i -t --privileged=true --name="docker-websphere" -p 9080:9080 -p 9443:9443 -p 5901:5901 -p 9060:9060 -p 9043:9043 -v /Users/zhiguodu/docker/volums/websphere:/opt/IBM/WebSphere/AppServer/ docker-websphere
