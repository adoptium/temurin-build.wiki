
1. Pull the build docker image for your environment:

For a x64 architecture use docker image: docker pull adoptopenjdk/centos6_build_image

For a arm64 architecture use docker image: docker pull adoptopenjdk/centos7_build_image

2. Create a local workspace to build in: 

mkdir workspace

3. Start docker container, substitute full path to workspace:

docker run -it -w /..path../workspace -v /..path../workspace:/..path../workspace \<image\> bash

4. git clone https://github.com/adoptium/temurin-build.git
2. cd temurin-build
3. 