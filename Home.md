laprecon is a docker image automated relations finder CLI tool. It integrates with your image registries and your code repositories, to provide insights about relations between components. In case you have huge amount of code repositories and docker images, without proper documentation or easy naming conventions, this tool will try to automatically help you figure it out.

laprecon requires python (>=3.10), and a PostgreSQL database to store data.

Features
* Integration with code repository platforms (GitHub/GitLab)
* Pulling code repositories data, such as Dockerfiles and file-trees.
* Merge/Pull requests managing capabilities - opening and monitoring merge requests
* Integration with image registry platforms (ECR/GAR)
* Pulling image repositories images metadata (image config, layers, etc.)
* Pulling image repositories images file-tree
* Analysis to find relations between your organization assets - currently code repository to image.