Run Application From Intellij Idea as below.


<img width="1880" height="804" alt="Screenshot from 2026-03-13 16-12-34" src="https://github.com/user-attachments/assets/e132f58e-c1fe-43ed-9fb3-1e93c6ad0db4" />


***

For Docker please make sure you are login in docker hub using command `docker login` via terminal/command prompt.

Set your docker hub repository details on pom.xml as below.

<img width="1194" height="828" alt="Screenshot from 2026-03-13 16-23-25" src="https://github.com/user-attachments/assets/14297840-ddb6-41fe-bfd8-f46a672a5077" />


Run command `mvn jib:build` so it will builds AND pushes docker image directly to docker hub registry and docker running is not require.


Run command `mvn jib:dockerBuild` so it will builds docker image locally docker running is require for this command.


Run Application Using Docker. Go to project directory and run command `docker compose up`

Try to access the API using the docker with below url;

GET: `curl --location 'http://localhost:8081/api/laptops`

POST: `curl --location 'http://localhost:8081/api/laptops' \
--header 'Content-Type: application/json' \
--data '{
    "modelNo": "Thinkpad16",
    "processor": "I5",
    "maxRam": "32 GB"
}'`


Run Application Using kubernet. Go to project directory.

First you have to load your docker image into minikube with command `minikube image load piyu181203/spring-boot-docker-jib:0.0.1-SNAPSHOT`

Please run command `kubectl apply -f k8s-manifests.yaml` so it will be configure and load all kubernet component.


Try to access the API using the docker with service url with command as below `minikube service spring-boot-docker-jib -n laptop-app --url`

`piyush-chaudhari@thinkpad-e16:~/Downloads/spring-boot-docker-jib$ minikube service spring-boot-docker-jib -n laptop-app --url`
`http://192.168.49.2:30081`


GET: `curl --location 'http://192.168.49.2:30081/api/laptops`

POST: `curl --location 'http://192.168.49.2:30081/api/laptops' \
--header 'Content-Type: application/json' \
--data '{
    "modelNo": "Thinkpad16",
    "processor": "I5",
    "maxRam": "32 GB"
}'`

