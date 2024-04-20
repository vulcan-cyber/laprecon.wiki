Correlation between code repository to image repository by compare their file-trees. 
<br>The motivation to compare between the file-trees, is that during the build process, files from the code repositories are copied to the image. For more details about the technique, read the [technical doc](https://github.com/vulcan-cyber/laprecon/wiki/File%E2%80%90tree-analysis-tech-doc).

The file-tree analysis process requires the following data:
* Code repositories file-tree (_Fetch file-tree_ for code repositories).
* Code repositories dockerfiles data (_Fetch Dockerfiles_).
* Images file-tree (_Fetch file-tree_ for images).

For best results, ensure the data you fetched is updated. If not, run the corresponding fetch commands.
