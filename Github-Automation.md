# Automatic Deployment to the Cloud Foundry
Is done via github actions. Nodejs is installed and the project is built and then deployed to Cloud Foundry when a push onto Main is performed.

## config
The config can be found in [.github/workflows/cloud-foundry.yml](https://github.com/OctoPi-Team/OctoPi/blob/main/.github/workflows/cloud-foundry.yml)

## Credentials
The credentials are stored in the Secret Storage of Github.

## Problems
If too many pushes are done in a short period of time, the deployment fails, because Cloud Foundry blocks it.

# Automatic Test Execution

Works the same, but builds a report page which is then deployed.
Is executed on pull requests to Main.



