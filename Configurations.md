laprecon requires configurations of some values for integrations and processes to work properly. 

When using Docker Compose to run lapreon, all values should be configured in `.env` file of the project. Otherwise, values should be exported as environment variables.

***
## Basic configurations


#### Database setup

Database setup is mandatory
* Dockerized installation

  ```
  DB_DIR_PATH=/path/example/dir # Host volume directory path dedicated for postgreSQL data
  ```
* Standard installation

  ```
  DB_HOST= # Hostname or IP of server
  DB_PORT=5432 # Optional - default is 5432
  DB_NAME= # Database name
  DB_USER= # Username
  DB_PASSWORD = # Password
  ```

<br>

#### Reports path

Path to exported reports is mandatory.

Dockerized installation - Put host volume directory path.
```
REPORT_DIR_PATH=/path/example/dir # directory path for XLSX reports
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

  Dockerized installation - GCP_KEY_PATH is set by default to the container execution point (i.e. ./). Please put host volume file path.
  ```
  GCP_KEY_PATH=/path/example/key.json # Host volume file path to GCP service-account key file - file name should be key.json
  ```
* gcloud CLI ([Application Default Credentials](https://cloud.google.com/docs/authentication/provide-credentials-adc#google-idp))

  * Authenticate using `gcloud` client on the host

    ```
    gcloud auth application-default login
    ```
  * Configure path to [`application_default_credentials.json`](https://cloud.google.com/docs/authentication/application-default-credentials#personal)

    Dockerized installation - GCP_ADC_PATH is set by default to the container execution point (i.e. ./). Please put host volume file path.
    ```
    GCP_ADC_PATH=/path/example/application_default_credentials.json # Host volume file path to application_default_credentials.json

<br>

#### AWS

* [Authenticate](https://docs.aws.amazon.com/cli/latest/userguide/cli-authentication-user.html) using `aws` client on the host

  ```
  aws configure
  ```
* Ensure `credentials` file exists and configure path to this file

  Dockerized installation - AWS_CREDS_PATH is set by default to the container execution point (i.e. ./). Please put host volume file path.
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
