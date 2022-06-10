In this page we list the common issues that a developer may come across trying to debug the system.

# Docker
## nginx container restarting on Windows
Windows line-encodings can create issues with the functioning of the nginx container. You can set which encoding you use globally for git with the following command.
```
git config --global core.autocrlf input
```
If you have already cloned the repository with the wrong line-encodings you will need to delete your local copy and clone again.

# Backend
## Can't access any API calls which require authentication
UGuide keeps the authentication token in a cookie. Some browsers do not allow cookies to work properly on localhost for security reasons. You can usually fix this by changing the `DOMAIN_NAME` entry in `.env` to `127.0.0.1`, `localhost` or `dev.localhost`. Different browsers and REST API clients such as [Insomnia](https://insomnia.rest) will require different values for the domain so you will need to change this. A more permanent solution can be found by update your hosts file but this is only recommended for experienced users.
