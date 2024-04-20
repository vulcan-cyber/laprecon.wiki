Correlation between code repository to image repository by compare their file-trees. 
<br>The motivation to compare between the file-trees, is that during the build process, files from the code repositories are copied to the image. For more details about the technique, read the [technical doc](https://github.com/vulcan-cyber/laprecon/wiki/File%E2%80%90tree-analysis-tech-doc).

The file-tree analysis process requires the following data:
* Code repositories file-tree (_Fetch file-tree_ for code repositories).
* Code repositories dockerfiles data (_Fetch Dockerfiles_).
* Images file-tree (_Fetch file-tree_ for images).

For best results, ensure the data you fetched is updated. If not, run the corresponding fetch commands.

### Output

Report example:

<img width="565" alt="Screenshot 2024-04-20 at 19 40 11" src="https://github.com/vulcan-cyber/laprecon/assets/166018021/ec1f61ec-96d6-4477-bfb1-db48fabb3783">


<br>

**Total files** - amount of files that should be copied from the code repository (source files), according to the Dockerfile.
<br>
**Match ratio** - The ratio between the amount of files that were found on the image (destination files), to amount of source files. For instance, in the example report, match ratio of 0.8125 means that 65 files from the Code2 were detected on Img2. These 65 files are 81.25% of all Code1 files, that were supposed to be detected on Img2.