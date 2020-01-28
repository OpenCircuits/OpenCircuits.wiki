[Google Auth Setup](https://github.com/OpenCircuits/OpenCircuits/wiki/Google-Auth-Setup)

[GCP Datastore Setup](https://github.com/OpenCircuits/OpenCircuits/wiki/GCP-Datastore-Setup)  

Example app.yaml:
```
runtime: go113
env_variables:
  DATASTORE_PROJECT_ID: "PROJECT_ID"
```
DATASTORE_PROJECT_ID should be something like "opencircuits-beta" - whatever the project id for you GCP project is.

To change projects with gcloud use `gcloud init`