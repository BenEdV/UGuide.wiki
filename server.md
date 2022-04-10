## Location
The server is located at the url [learninganalytics.science.uu.nl](http://learninganalytics.science.uu.nl). This also serves as the address for the login portal of the web service.

## Access
The server can be accessed using [SSH](https://www.ssh.com/ssh/protocol/). SSH key pairs are used for access privileges. Contact a team member that has access to the server so that your SSH public key can be added to the `.ssh/authorized_keys` file. You will then be able to log in as `root`.

### UP server
The UU has installed a SSH Bridge Server at [up.science.uu.nl](up.science.uu.nl), if you do not have an account contact the [ICT Admin](mailto:Science.ICTBeheer@uu.nl). To access the  LearnLytics server you must use first log in to the UP server and then from that terminal log in to the LearnLytics server using [SSH Agent Forwarding](https://www.ssh.com/ssh/agent). Add the following line to your SSH config file

```
AddKeysToAgent
```

and the following host

```
Host UP
	HostName up.science.uu.nl
	User username
	ForwardAgent yes
```

with your name filled in. Now on the server you should be able to log into the LearnLytics server with another ssh command. To make this more seamless and to allow git to access the server, we recommend using `ProxyCommand` in your config as detailed in this [Ask Ubuntu post](https://askubuntu.com/questions/311447/how-do-i-ssh-to-machine-a-via-b-in-one-command). Add the following host to your SSH config file

```
Host LearnLytics
	User root
	ProxyCommand ssh -q UP nc learninganalytics.science.uu.nl 22
```

Now you should be able to log into the LearnLytics server simply through

```
ssh LearnLytics
```

## Git
To push new code to the server you will need to add the following remote to your local LearnLytics_deployment repository. Note this requires have the host `LearnLytics` in your SSH config file, see [UP server](#up-server).
```sh
git remote add server root@LearnLytics:/srv/git/LearnLytics/LearnLytics_deployment.git
```
Afterwards you can push any changes with the following command while in your local LearnLytics_deployment repository
```sh
git push server
```
The server does not automatically check out the backend and frontend commits, please also push those repos to there respective server repos
```
git remote add server root@LearnLytics:/srv/git/LearnLytics/LearnLytics_backend.git
git remote add server root@LearnLytics:/srv/git/LearnLytics/LearnLytics_frontend.git
```

### Git directory
The server uses [bare repositories](https://git-scm.com/book/en/v2/Git-on-the-Server-Getting-Git-on-a-Server) to store the git repos which are then checked out to the [working directory](#working-directory) where they can be deployed. These repositories are found under `/srv/git/LearnLytics`. The `post-receive` file found in the root of the `LearnLytics_deployment` repo should be installed in the [hooks](https://git-scm.com/book/gr/v2/Customizing-Git-Git-Hooks) of the server's `LearnLytics_deployment` repo. This hook will shut down the server, check out the code for the push, and restart the server with the new code.

### Working directory
The working directory of the LearnLytics repo is found at `~/LearnLytics`. The production docker-compose file requires environment files that are not found in the git repositories. These cannot be kept in the working directory due to it being forcefully checked out when a push occurs. To streamline the update process these environment files are kept in the `~/envfiles` directory.

## Docker
[Docker](https://www.docker.com) is used to containerize the services of LearnLytics.

### Logging
To get the server logs, use
```
docker-compose -f production.yml logs
```

## Database
### Persistence
Since the postgres and mongo containers are rebuilt when deploying new code the contents of the postgres and mongo databases are stored outside of its container in `~/postgresdb` and `~/mongodb` respectively.

### Provisioning
The backend service can be provisioned using commands such as
```
docker exec -it learnlytics_backend_1 python create_users_from_csv.py
```