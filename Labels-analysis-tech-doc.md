This method’s purpose is to determine a correlation between a code project and an image by matching labels.

### High-level

1. Add LABEL inst to Dockerfile
2. Fetch image metadata, including image labels.
4. Match labels

---
<br>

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

In addition to the `UniquePrefix`, that create uniqueness between labeles created by laprecon, and older labels, there is idea behind `${CodeRepositoryName}.MD5_SHA(${Dockerfile_path})=${Dockerfile_path}`.

<br>

The general ideas of this part in the label are:
1. Adding the ability to reverse from image label, directly to code repository's Dockerfile.
2. Adding another level of uniqueness

#### Another level of uniqueness



1. `UniquePrefix` - Creating uniqueness between labeled created by laprecon, and other labels.
2. `${CodeRepositoryName}` - putting the name of the code repository in the label, to put an indication of the matched code repository.