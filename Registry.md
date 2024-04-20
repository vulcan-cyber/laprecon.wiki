_Registry_ module allow you to integrate with image registries.
This module levareges [Docker Registry HTTP API v2](https://docker-docs.uclv.cu/registry/spec/api/) to pull relevant data from the registry.
<br>The current supported schema is [Image Manifest V 2, Schema 2](https://distribution.github.io/distribution/spec/manifest-v2-2/) - `application/vnd.docker.distribution.manifest.v2+json` (not "fat manifest").
<br>In the next release of laprecon we hope to support also [OCI Image Manifest](https://github.com/opencontainers/image-spec/blob/main/manifest.md)
<br>

### Fetch repositries

Command to list all image repositories available in registry. 
<br>Repositories should be fetched in this phase to be available for later use. Hence, if a new repository created in the registry, run this command again to obtain it.

### Fetch metadata

Command to get metadata of images in one or more repositories.
<br>This command has two steps for each repository - listing its tags, and for each tag fetch configuration data.

In the white box - array of of tar.gzip layers. In red - digest used to pull image configuration
<img width="1081" alt="Screenshot 2024-04-20 at 14 40 27" src="https://github.com/vulcan-cyber/laprecon/assets/166018021/3196a606-4f41-492b-b3dd-431da9fd4682">
<br>


From the manifest we store the _tar.gzip_ layers, and from the image configuration the relevant data is `Config` and `RootFS` sections
```
$ docker inspect IMAGE:TAG
[
    {
        ...
        ...
        "Config": {
            "Hostname": "",
            "Domainname": "",
            "User": "",
            "AttachStdin": false,
            "AttachStdout": false,
            "AttachStderr": false,
            "Tty": false,
            "OpenStdin": false,
            "StdinOnce": false,
            "Env": [
                "PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
                "LANG=C.UTF-8",
                "PYTHON_VERSION=3.10.14",
                "PYTHON_PIP_VERSION=23.0.1",
                "PYTHON_SETUPTOOLS_VERSION=65.5.1",
                "ENV=/etc/profle"
            ],
            "Cmd": null,
            "ArgsEscaped": true,
            "Image": "",
            "Volumes": null,
            "WorkingDir": "/",
            "Entrypoint": [
                "/bin/sh"
            ],
            "OnBuild": null,
            "Labels": {
                "com.docker.compose.version": "2.19.1"
            }
        },
        ...
        ...
        "RootFS": {
            "Type": "layers",
            "Layers": [
                "sha256:b09314aec293bcd9a8ee5e64e054e72f5a8ff9e5e55f79e282e5f67e3026de5e",
                "sha256:c5abfaf05e68b157ee1767d6415983d7987e32efea2b90f52db4ddd95f7c070c",
                "sha256:64e054e72f5aa436a72bb23388ffabccaade50e843064e97ccf14328812c1695",
                "sha256:af26269747e97ccf14328812c18ce54698d5b6bfc010c409383c730922f986ff",
                "sha256:34fa4648812e73b1f5f97e9bdf805d03210c0a2e2a0596e21f4bc839627eaac3",
                "sha256:8410e054e72f5a8f3ec3ea705a6de054e72f5a8f3fe643539bcd9a8ee5e64306",
                ...
                ...
            ]
        }
    }
]
```

### Fetch file-tree

Command to download the latest image of each repository, and create for the image a file-tree.
<br>This command uses the _tar.gzip_ layers of an image.
Hence, this command depends on prior run of _Fetch metadata_.
<br>
<br>Every layer's content is downloaded in _tar.gzip_ format, decompressed, and a list of file paths is extracted.<br>By combining the file lists of all layers - a file tree of the image is created.
