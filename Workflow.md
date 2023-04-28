# Commit Guidelines and Pipeline


# Pull Requests Guidelines


# Deployment Guidelines and Pipeline

Steps to deploy the Application
1. make sure the local version of the project is the desired one and that all dependencies are installed
2. run `npm run build` to generate the static output code
3. log into cloud foundry `cf login` and deploy with `cf push`
