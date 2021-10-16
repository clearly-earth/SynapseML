# Repo/Image to access ML/AI Capabilities

This repository/image facilitates ML/AI capabilities in relation to Privacy Preserving Techniques (PETs). 




## To build the image 

```
docker build -f $PWD/tools/docker/eXate/Dockerfile -t mmlspark_exate:0.3 .
```


## To run the image

Go to the right repo/folder that contains your notebooks and type:

```
docker run -it --rm \
           -p 127.0.0.1:8889:8888 \
           -v $PWD/notebooks/outside_docker:/notebooks/outside_docker \
           mmlspark_exate:0.3
```

To login into a running instance, you can type the following: 

```
docker exec -it <container_id_or_name> bash
```

# Useful links

- https://stackoverflow.com/questions/63204081/pyspark-alsmodel-load-fails-in-deployment-over-azure-ml-service-with-error-java
