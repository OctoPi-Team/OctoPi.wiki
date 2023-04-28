# Add new SSH-Key (Linux/MacOS)

1. `ssh-keygen -t ed25519 -C "<your e-mail>"`
2. Press enter multiples times
3. `eval $(ssh-agent -s)`
4. `ssh-add`
5. Now in your directory `/home/.ssh` there is a new file with `.pub`
6. Open in IDE and copy everything from file
7. Paste in your SSH-Key to GitHub
8. Finished

# Login to GitHub from Terminal

1. `git config --global user.name "<your username>"`
2. `git config --global user.email "<your e-mail>"`
3. Then you will have to generate a personal access token to login
4. On GitHub go to settings / developer settings / personal access token and generate a new token
5. Now push to Git repository and login with username and your generated token
6. Finished
