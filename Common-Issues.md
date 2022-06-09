In this page we list the common issues that a developer may come across trying to debug the system.

# Docker
## nginx container restarting on Windows
Windows line-encodings can create issues with the functioning of the nginx container. You can set which encoding you use globally for git with the following command.
```
git config --global core.autocrlf input
```
If you have already cloned the repository with the wrong line-encodings you will need to delete your local copy and clone again.