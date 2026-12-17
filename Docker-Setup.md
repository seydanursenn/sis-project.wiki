Docker was one of the more challenging parts of my project because I had not used it before.

I installed WSL Ubuntu and Docker Desktop on Windows.

During development, I encountered disk space problems and a database library compatibility issue. I moved Docker storage to another drive and used Ubuntu 24.04 inside the application container.

I created a multi-stage Dockerfile to separate the build environment from the runtime environment.

The system uses two containers, one Docker network, and two persistent volumes. I did not use Docker Compose.

I also published the application image on Docker Hub with the v1.0 and latest tags.