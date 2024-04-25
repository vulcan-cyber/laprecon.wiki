laprecon requires configurations of some values for integrations and processes to work properly. 

All values should be configured in `.env` file of the project.

***
## Basic configurations


#### Database directory - MANDATORY
`DB_DIR_PATH` is used for data persistence - place this directory in a safe place.<br>Modification/Removal of this directory or its files, will cause lost of data fetched before.
```
DB_DIR_PATH=/path/example/dir # Host directory path dedicated for postgreSQL data
```

<br>

#### Reports directory - MANDATORY

```
REPORT_DIR_PATH=/path/example/dir # Host directory path for XLSX reports
```

<br>

#### GitLab

Details required for GitLab integration
```
GITLAB_API_KEY= # GitLab API key
GITLAB_GROUP= # GitLab group name
```

<br>

#### GitHub

Details required for GitHub integration
```
GITHUB_API_KEY= # GitHub API key
GITHUB_ORGANIZATION= # GitHub organization name
```

<br>

#### GCP

* Service account JSON key file authentication 

  GCP_KEY_PATH is set by default to the container execution point (i.e. ./). Please put host volume file path.
  ```
  GCP_KEY_PATH=/path/example/key.json # Host volume file path to GCP service-account key file - file name should be key.json
  ```
* gcloud CLI ([Application Default Credentials](https://cloud.google.com/docs/authentication/provide-credentials-adc#google-idp))

  * Authenticate using `gcloud` client on the host

    ```
    gcloud auth application-default login
    ```
  * Configure path to [`application_default_credentials.json`](https://cloud.google.com/docs/authentication/application-default-credentials#personal)

    GCP_ADC_PATH is set by default to the container execution point (i.e. ./). Please put host volume file path.
    ```
    GCP_ADC_PATH=/path/example/application_default_credentials.json # Host volume file path to application_default_credentials.json

<br>

#### AWS

* [Authenticate](https://docs.aws.amazon.com/cli/latest/userguide/cli-authentication-user.html) using `aws` client on the host

  ```
  aws configure
  ```
* Ensure `credentials` file exists and configure path to this file

  AWS_CREDS_PATH is set by default to the container execution point (i.e. ./). Please put host volume file path.
  ```
  AWS_CREDS_PATH=/path/example/credentials # Host volume file path to credentials file
  ```

<br>

## Extra steps

After any change in _.env_ run:
```shell
$ docker stop laprecon
$ docker rm laprecon
$ docker-compose restart laprecon_app
[+] Restarting 1/1
 ✔ Container laprecon  Started  
$ docker attach laprecon
/ # 
```
