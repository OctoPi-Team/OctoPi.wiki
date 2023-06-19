# Automatic Deployment to the Cloud Foundry
Is done via github actions. Nodejs is installed the project is build and then deployed to Cloud Foundry when a push onto Main is performed.

## config
the config can be found int the [.github/workflows/cloud-foundry.yml](https://github.com/OctoPi-Team/OctoPi/blob/main/.github/workflows/cloud-foundry.yml)

## Credentials
The credentials are stored in the Secret Storage of github.

## Problems
If to many Pushes are done in a short period of time the deployment failes, because Cloud Foundry Blocks it.

# Automatic Test Execution

Works the same but builds a report page which then is deloyed.
Is executed on Pull requests to Main.



