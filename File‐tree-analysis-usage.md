Correlation between code repository to image repository by compare their file-trees. 
<br>The motivation to compare between the file-trees, is that during the build process, files from the code repositories are copied to the image. For more details about the technique, read the [technical doc](https://github.com/vulcan-cyber/laprecon/wiki/File%E2%80%90tree-analysis-tech-doc).

The file-tree analysis process requires the following data:
* Code repositories file-tree (_Fetch file-tree_ for code repositories).
* Code repositories dockerfiles data (_Fetch Dockerfiles_).
* Images file-tree (_Fetch file-tree_ for images).
* Image metadata (_Fetch metadata_).

For best results, ensure the data you fetched is updated. If not, run the corresponding fetch commands.

### Output

Report example:

<img width="692" alt="Screenshot 2024-04-25 at 17 58 00" src="https://github.com/vulcan-cyber/laprecon/assets/166018021/9f922d99-317d-4993-9a28-2bd93de05765">




<br>

**Code Repository Files** - amount of files that should be copied from the code repository (source files), according to the Dockerfile.
<br>
**Matched Files** - amount of source files (Code Repository Files) that were found on image (destination files).
<br>
**Ratio** - the ratio between the two.

### Side Notes

* COPY instructions source files wildcards (conf*, conf?.txt) not supported.
* The code assumes that the build context is the code repository root directory, and not the Dockerfile directory.
* The code tries to resolve unknown variables by using the image `Env` section in the image configuration (This is the reason the image metadata is also required).
