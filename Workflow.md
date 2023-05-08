# Commit Guidelines and Pipeline
## Install and Config

`npm install`
  
Vscode : https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode   
  
VScode : https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint  

### pre-commit

`pip install pre-commit`  
write into git-pre-commit file : `pre-commit install`

## How to use?

### Prettier

Complete app : `npm run format`

### Use Prettier on every Save

1. VSCode Settings -> Format on Save activate
2. In VSCode Command(Strg) + Shift + P -> Format Document
  
### ESLint

lint : `npm run lint`

### pre-commit

If not working : `pre-commit autoupdate` updates the files to the recent versions  

`pre-commit run --all-files`  
or  
`git commit -m ...`

# Pull Requests Guidelines


# Deployment Guidelines and Pipeline

Steps to deploy the Application
1. make sure the local version of the project is the desired one and that all dependencies are installed
2. run `npm run build` to generate the static output code
3. log into cloud foundry `cf login` and deploy with `cf push`
