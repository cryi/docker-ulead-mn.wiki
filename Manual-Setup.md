#### WARNING: These steps may differ based on your OS. This setup is recommended ONLY for advanced users.

##### Install docker 
0. install docker according to the official documentation (https://docs.docker.com/install/)

1. install docker compose  
    - for linux systems: `curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose`
    - (only on unix based systems) `chmod +x /usr/local/bin/docker-compose`
2.  `docker-compose --version` # Verifying if docker-compose works correctly

##### Setup and start masternode
0. `git clone "https://github.com/cryi/docker-ulead-mn.git" [path] && cd [path]` # replace path with directory you want to store node in
1. set write permissions for user id 14000 for directory `./data`
    - on unix based systems with POSIX shell you can use: `sh ./tools/allow_container_write.sh -f -p ./data`
    - (non default) if you use user remap feature in docker, set allow write permission for user **remap id + 10000** 

2. `docker-compose up -d` # builds and starts masternode