# Commit Guidelines and Pipeline
## Install and Config

### Prettier:

Install : `npm install --save-dev --save-exact prettier` 
    
Vscode : https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode 

### ESLint

Install : `npm install prettier-eslint eslint-config-prettier eslint-plugin-prettier --save-dev`
  
VScode : https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint  




## How to use?

Prettier

Vollständige app : `npx prettier --write .`  
Wenn es zu lange dauert dann directory : `npx prettier --write app/`  
Oder file : `npx prettier --write app/test.js`
  
ESLint  

terminal : `npm run lint:fix`   
  
VSCode: if you dont see any errors in `Terminal/New Terminal -> Problems` enter `npx prettier --write .`   
  
  
<mark>you can always use the terminal input if you dont want it in the editor</mark>

# Pull Requests Guidelines


# Deployment Guidelines and Pipeline

Steps to deploy the Application
1. make sure the local version of the project is the desired one and that all dependencies are installed
2. run `npm run build` to generate the static output code
3. log into cloud foundry `cf login` and deploy with `cf push`
