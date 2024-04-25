This method’s purpose is to determine a correlation between a code project and an image by matching labels.

### High-level

1. Add LABEL inst to Dockerfile
2. Fetch image metadata, including image labels.
4. Match labels

---

### Add LABEL instruction to Dockerfile

It is recommended to add labels with unique key&value, mainly to avoid overwriting of older labels.
<br>In order to distinguish between this process labels and older labels that can be found on images, laprecon asks for a prefix you chose for the labels key.
<br>Therefore, select a prefix, and start all the labels for this process with it.


Example.
```dockerfile
FROM busybox:latest

LABEL UniquePrefix.BLABLA=value
```

Inspection of the image built by this Dockerfile
```shell
[
   {
      ..
      ..
      "Config": {
         ..
         ..
         "Labels": {
            "UniquePrefix.BLABLA": "value"
         }
      }
   }
]
```
<br>

### laprecon labeling

MR Manager module is offered, to help you handle large scale of dockerfiles labeling process, with automatic merge/pull request opening and monitoring. For more info read the [MR Manager wiki](https://github.com/vulcan-cyber/laprecon/wiki/Repository#mr-manager).

<br>

The label format of laprecon:
<br>
`UniquePrefix.${CodeRepositoryName}.MD5_SHA(${Dockerfile_path})=${Dockerfile_path}`

For example: **UniquePrefix.laprecon.3254677a7917c6c01f55212f86c57fbf=Dockerfile**

#### What is the purpose of this format?

In addition to the `UniquePrefix`, that create uniqueness between labeles created by laprecon, and older labels, there are reasons to also use `.${CodeRepositoryName}.MD5_SHA(${Dockerfile_path})=${Dockerfile_path}`.

<br>

The purposes of this part in the label are:
1. Adding the ability to reverse from image label, directly to code repository's Dockerfile.
2. Adding another level of uniqueness

<br>

#### Reverse from label to Dockerfile

Adding `${CodeRepositoryName}` and the suffix of `=${Dockerfile_path}` add the ability to reverse from the label directly to a code repository and a specific Dockerfile.

For instance, if UniquePrefix.**laprecon**.3254677a7917c6c01f55212f86c57fbf=**Dockerfile** is found on an image, we can easily understand that it is built from **_/Dockerfile_** in code repository **_laprecon_**.

If the "reversing" feature is added to the labels, there is no need to take image's label and search that label in all code repositories - you can immediately point to the right dockerfile in the right code repository.

<br>

#### Another level of uniqueness

Adding `MD5_SHA(${Dockerfile_path})` to the label add another level of uniqeness.
<br>Why? Generally, a single image is built by multiple images.
<br>There are situations where image is built by multiple dockerfiles **from the same code repository**. It may happen, for example, if the base image dockerfile is also located in the repository.

<br>

If there are **_Dockerfile.base_** and _**Dockerfile**_ in a repository, without `MD5_SHA(${Dockerfile_path})` both Dockerfiles labels key will be `UniquePrefix.CodeRepository`. If the base image building set `UniquePrefix.CodeRepository=Dockerfile.base`, the final building will set `UniquePrefix.CodeRepository=Dockerfile` and overwrite the first label.

<br>

For this reason, we had `MD5_SHA(${Dockerfile_path})` as another level of uniqueness between labels of Dockerfiles **in the same code repository.**


1. `UniquePrefix` - Creating uniqueness between labeled created by laprecon, and other labels.
2. `${CodeRepositoryName}` - putting the name of the code repository in the label, to put an indication of the matched code repository.

<br>

### Fetch image metadata

Read the [Repository wiki](https://github.com/vulcan-cyber/laprecon/wiki/Registry#fetch-metadata)