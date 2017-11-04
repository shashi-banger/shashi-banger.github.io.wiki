### Commands to copy to and from host

     docker cp foo.txt mycontainer:/foo.txt
     docker cp mycontainer:/foo.txt foo.txt

### Transfer a docker image from one machine to another without via repository

    docker save -o <save image to path> <image name>
    docker load -i <path to image tar file>