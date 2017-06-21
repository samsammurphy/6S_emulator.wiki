You can save the state of an open, running docker container by using the [commit](https://docs.docker.com/engine/reference/commandline/commit/) command. 

This is really useful for saving your Earth Engine authentication as well as any (interpolated) look-up tables. To see any running docker containers, open a new terminal and enter this command.

`docker ps`

This will create a table that looks something like this

```
CONTAINER ID        IMAGE                                          COMMAND                  `
892744370d3a        samsammurphy/ee-python3-jupyter-atmcorr:v1.0   "/usr/bin/
```

You can commit the running container to memory,the syntax from the [docs](https://docs.docker.com/engine/reference/commandline/commit/) is:

> docker commit [OPTIONS] CONTAINER [REPOSITORY[:TAG]]

which, in this case, could look something like this:

`docker commit 892744370d3a new_repo_name_and_tag`

where 'new_repo_name_and_tag' is the full name and tag of the new docker repository you are going to create with this commit (e.g. in my case it might be something like 'samsammurphy/ee-python3-jupyter-atmcorr-authenticated:v1.0')

in the future you can then run this new (and improved) docker container, e.g.

`docker run -it new_repo_name_and_tag`
