laprecon is a docker image automated relations finder CLI tool.

It integrates with your image registries and your code repositories, to provide insights about relations between components. In case you have huge amount of code repositories and docker images, without proper documentation or easy naming conventions, this tool will try to automatically help you figure it out.

Features
* Integration with code repository platforms (GitHub/GitLab) to read code repositories data and manage merge requests for the purpose of the relations finding.
* Integration with image registry platforms (ECR/GAR) to read image repositories data - images metadata and file-tree.
* Analysis to find relations between your organization assets - currently code repository to image.

