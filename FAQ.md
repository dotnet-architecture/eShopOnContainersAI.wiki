# FAQ

#### Why some containers expose the port 22?

Sometimes, you need to debug inside a container that was launched using docker-compose command line instead of Visual Studio. In these cases, you can attach Visual Studio to the process that is running inside the container, but first, you need to expose the port 22, which usually is reserved to remote shell. The whole process is described in detail in the following [post](https://medium.com/@franperez/docker-ing-to-visual-studio-2017-afd9197933c8). 

Obviously, you can remove this port from the docker-compose configuration, or expose remote shell using a different port.