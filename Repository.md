_Repository_ module allow you to integrate with code repositories platforms REST API.

<br>

### Fetch repositories

Command to list all code repositories/projects available for a specific organization/group.
Repositories should be fetched in this phase to be available for later use. Hence, if a new repository created, run this command again to obtain it.

<br>

### Fetch Dockerfiles

Command to get all dockerfiles for one or more code repositories.
<br>Dockerfiles are required for labels and file-tree analysis.
<br>There are two ways to **detect** dockerfiles in a repository.
* via search API - Leverage the search API to search for dockerfiles in a repository and search for files with `Dockerfile` in the file-name.
* via file-tree - Use pre-fetched repository file-tree, iterate over the tree and search for files with `Dockerfile` in the file-name. When using that method, a user should fetch repositories file-tree in advance.

Each file content is parsed and checked to ensure it is a valid Dockerfile.
```shell
# laprecon repository
[?] Select action: Fetch Dockerfiles
   Fetch repositories
 > Fetch Dockerfiles
   Fetch file-tree
   MR manager
    
[?] Select Dockerfiles detection method: via Search API
 > via Search API
   via file-tree
```

**As of the time of writing - search API is not available for GitHub private repositories. Therefore, for GitHub it is recommended to use the file-tree method.**

<br>

### Fetch file-tree

Command to get file-tree for one or more code repositories.
<br>File-trees are required for file-tree analysis.
<br>File-trees can also support the `Fetch Dockerfiles` command instead of using search API.

<br>

### MR Manager

Command that gathers all possible actions related to merge/pull requests in laprecon.
<br>
The module gives you the ability to automatically handle large scale merge/pull requests actions on repositories. 
<br>The main purpose of this module is to boost the labels analysis - take part of the labeling process burden off, and increase its accuracy.
<br>

#### Open MRs

Assist the user with opening merge requests for labeling dockerfiles of a code repository.
<br>In the merge request, each dockerfile is appended with a LABEL instruction, without any other change to the dockerfile content.
<br><br>Opened merge requests can be tracked later by using _Sync MRs_ and _List MRs_ sub-commands (read below).
<br>**Merge request is never merged by laprecon - only opened!**
<br><br>
Few notes about this sub-command:
* Each run, a single merge request is opened for one or more dockerfiles of a code repository.
* Merge request will be opened for a dockerfile when two conditions are met - dockerfile is not already labeled with the label prefix, and there is no merge request pending opened for it. <br> In other words, if a dockerfile already labeled before, or there is a pending opened merge request for this dockerfile, it will not be included in the next merge request. <br> **To make the process work properly and smoothly, ensure that merge requests and dockerfiles data are updated locally - execute _Sync MRs_ and _Fetch Dockerfiles_ before opening merge request to a code repository.**

#### Sync MRs

Check and update the status of all opened merge requests that were previously opened by laprecon.
<br>It is recommended to use it before opening merge requests and before listing merge requests.

#### List MRs

List merge requests status in terminal or XLSX report.
