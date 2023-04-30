# Commit Guidelines and Pipeline
## Install and Config

### Prettier:

`npm install --save-dev --save-exact prettier`

Vscode : https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode

### ESLint

`npm install prettier-eslint eslint-config-prettier eslint-plugin-prettier --save-dev`

VScode : https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint

### pre-commit

`pip install pre-commit`  
write into git-pre-commit file : `pre-commit install`

## How to use?

### Prettier

Vollständige app : `npx prettier --write .`  
Wenn es zu lange dauert dann directory : `npx prettier --write app/`  
Oder file : `npx prettier --write app/test.js`

### ESLint

lint : npm run lint:fix

VSCode: if you dont see any errors in `Terminal/New Terminal -> Problems` enter `npx prettier --write .`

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
