Correlation between code repository to image repository by labels matching. 
<br>The motivation to match labels, is that during the build process, an image can be labeled by dockerfile LABEL instruction. For more details about the technique, read the [technical doc](https://github.com/vulcan-cyber/laprecon/wiki/Labels-analysis-tech-doc).

The labels analysis process requires the following data:
* Code repositories dockerfiles data (_Fetch Dockerfiles_).
* Image metadata (_Fetch metadata_).

For best results, ensure the data you fetched is updated. If not, run the corresponding fetch commands.

### Requirements

You should label the dockerfiles wit preselected unique prefix, to put as the beginning of the labels key.
<br>This prefix will be later asked for the analysis.

### Output

Report example:

<img width="971" alt="Screenshot 2024-04-18 at 21 04 33" src="https://github.com/vulcan-cyber/laprecon/assets/166018021/70753455-b4c0-4e8f-aef1-ad928c31a546">

