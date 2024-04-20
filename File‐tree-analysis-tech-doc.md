This method’s purpose is to determine a correlation between a code project and an image by searching for the code project’s files in the image.

### High-level

1. Fetch code repositories data - 
   * Create a file tree for each code repository.
   * Map Dockerfiles for each code repository. 
2. Download image repository latest built image - decompress the image, and create a file tree for each repository.
3. Analyze Dockerfiles - map which files from the code repository are copied to the image.
4. Compare copied code repository files and image file systems. (Only file paths/names - not content!)

---

### Fetch code repositories data

Read the [Repository wiki](https://github.com/vulcan-cyber/laprecon/wiki/Repository)

<br>

### Fetch image repository latest image

Read the [Registry wiki](https://github.com/vulcan-cyber/laprecon/wiki/Registry)

<br>

### Analyze Dockerfiles

Before comparing the files of the code repository to the files that exist in the image - we need to know what we are going to compare.

For each code repository Dockerfile, analyze the [COPY](https://docs.docker.com/engine/reference/builder/#copy) and [ADD](https://docs.docker.com/engine/reference/builder/#add) instructions, in order to create a list of files we know that should be copied from the code repository, and their destination folder in the image.

Example.

A Dockerfile from one of ezCater’s code repositories.

```dockerfile
FROM python:3.10-alpine
ENV CONF_PATH=/etc/conf COPY_PATH=/etc/data
RUN apt-get update && apt-get upgrade -y

WORKDIR $COPY_PATH
COPY main.py main_app.py

COPY hom* $COPY_PATH

ENV COPY_PATH=/usr/src/app

WORKDIR $COPY_PATH
ADD . .
RUN pip install requirements.txt

EXPOSE 443
CMD ["python", "main.py", "-p", "443", "-b", "0.0.0.0"]
```

For convenience, let's omit all irrelevant instructions from the Dockerfile.

```dockerfile
ENV CONF_PATH=/etc/conf COPY_PATH=/etc/data

WORKDIR $COPY_PATH
COPY main.py main_app.py

COPY config* $CONF_PATH

ENV COPY_PATH=/usr/src/app

WORKDIR $COPY_PATH
ADD . .
```

From this set of instructions, we want to deduce what code repository files will be found in the image, and where. Several things we need to take into consideration:
1. Various ways to set source and destination files in  COPY and ADD instructions.
2. The destination folder may be affected by the last working dir in the building phase ([WORKDIR](https://docs.docker.com/engine/reference/builder/#workdir) instruction).
3. COPY, ADD and WORKDIR instructions may include ENV or ARG instructions variables.


We need to demonstrate the relevant phases in the build process. Let’s see how we will parse this Dockerfile to create a list of source files and destination folders

1. First, we parse the ENV and ARG values in the Dockerfile and replace the key with the value

   ```dockerfile
   ENV CONF_PATH=/etc/conf COPY_PATH=/etc/data

   WORKDIR /etc/data
   COPY main.py main_app.py

   COPY config* /etc/conf

   ENV COPY_PATH=/usr/src/app

   WORKDIR /usr/src/app
   ADD . .
   ```

2. Review the file from top to bottom and parse WORKDIR and COPY/ADD instructions:
    * WORKDIR - to know at any time what is the current working dir configuration.
    * COPY/ADD - to know what files are copied, and to where.
  
   `WORKDIR /etc/data` - update working directory to /etc/data

   `COPY main.py main_app.py` - `main.py` is copied to `/etc/data/main_app.py`

   `COPY config* /etc/conf` - all files start with `config` are copied to `/etc/conf`

   `ADD . .` - copy all files from build context directory to `/usr/src/app`


3. The result of the review is a dst-srcs dictionary of { dst: [src, src, src] ..}
```python
{
  '/etc/data': ['main.py'],
  '/etc/conf': ['conf*'],
  '/usr/src/app': ['.']
}
```

4. After having the dst-srcs dictionary for the above Dockerfile, we can search for the source-files in the code repository, and for the dest-files in the image.

<br>

### Where does it fail?

1. If copied files are also deleted later in the Dockerfile.
2. In [Multi-stage building](https://docs.docker.com/build/building/multi-stage/), source code is commonly copied to a temporary image, and built to binary file/s that are copied to the final application image (in ezCater, about 10%~ of found Dockerfiles use Multi-stage building)
3. Usage of ENV/ARG variables, that are not explicitly configured in the Dockerfile. 
   <br> e.g. vars that were set in the build of the base image, vars that are set in the build command, etc.
4. If Dockerfile is separated from the code repository