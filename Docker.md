This Project Is Developed on Linux Mint OS.

You must install docker in your machine. I used sanp to install docker in local machine with command `sudo snap install docker`

Please take the reference from the [Docker Snap](https://github.com/canonical/docker-snap/blob/main/README.md). Use below command.

To start docker: `sudo snap start docker`

To Check Status Of docker: `sudo snap services docker`

To Stop docker: `sudo snap stop docker`

If you are facing permission issue to run docker please try the below.

`sudo addgroup --system docker`

`sudo adduser $USER docker`

`newgrp docker`
