# Software Install
1. **Install Git** [Download](https://git-scm.com/download/win)
   > `64-bit Git for Windows Setup.`
1. **Install Docker Desktop** [Download](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe?utm_source=docker&utm_medium=webreferral&utm_campaign=dd-smartbutton&utm_location=module)
1. **Install VS Code** [Download](https://code.visualstudio.com/download)
1. **Install TortoiseGit** [Download](https://tortoisegit.org/download/)
# Setup `git` SSH Keys

1. Generate Key using your own email address
    ```sh
    mkdir -p ~/.ssh/github
    chmod 700 ~/.ssh ~/.ssh/github
    ssh-keygen -t rsa -b 4096 -C 'you-email-address@domain.com' -f ~/.ssh/github/id_rsa -q -N ''
    ```
1. Copy the content of the file id_rsa.pub, use the following command to output it:
    ```sh
    cat ~/.ssh/github/id_rsa.pub
    ```
1. Go to your GitHub account then go to settings then Click on `SSH and GPG keys`. Click on the New SSH Key button. Type some meningful for a Title and paste the content of ~/.ssh/github/id_rsa.pub in the field Key. Then click on the Add SSH Key button.
1. Create the `~/.ssh/config` file, if it doesn't already exist:
    ```sh
    touch ~/.ssh/config
    chmod 600 ~/.ssh/config
    ```
1. Edit the config file and add the following entry for the new SSH key:
   ```
   vim ~/.ssh/config
   ```
   Right click and paste:
   ```
   Host github.com
        IdentityFile ~/.ssh/github/id_rsa
        Hostname ssh.github.com
        Port 443
   ```
   ```
   to Esc
   :wq
   ```
1. Test the setup. Use the following command:
    ```sh
    ssh -T git@github.com
    ```

# Setup Shared Docker Containers
1. Create `Project Root` folder e.g.
   > `C:\a1_repo\`
1. Open `Git Bash`: Go to project root folder and open `Git Bash` from right click context menu
1. Clone Shared Repo
   ```sh
   git clone git@github.com:amanank/docker_shared_pub.git docker_shared_pub
   ```
1.  Then Run this command in admin `PowerShell`
    ```
    wsl --set-default-version 2
    ```
1. Download `Wsl2 Linux kernel`, open this link in the browser 
   ```
   https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi
   ```
1. In Admin `PowerShell` Create docker network
   ```
   docker network create proxy
   docker volume create dev_mysql_data
   ```
1. Create hard link using `PowerShell` run
   ```powershell
   cd C:\a1_repo\docker_shared_pub\
   New-Item -ItemType HardLink -Path "docker-compose.override.yml" -Target "override.dev.yml"
   ```
1. Create shared containers, in `Git Bash` run:
   ```
   cd docker_shared_pub
   docker compose up -d
   ```
# Setup Laravel Container
   ```
   https://github.com/amanank/laravel_pub
   ```
1. Click on the `fork` and create 
1. Clone repository, Open `Git Bash` under `C:\a1_repo\` and run
   ```sh
   git clone git@github.com:yourname/laravel_pub.git 
   ```
1. Then run  in git bash
    ```
    cd laravel_pub

    chmod +x entrypoint.sh

    dos2unix.exe entrypoint.sh
   ```
1. Setup database:
   1. Open `phpMyAdmin` go to http://localhost:8080/   
   1. Create Database: Go to Import and select file `C:\a1_repo\laravel_pub\mysql\01-databases.sql` 
1. Start container: In `Git Bash`
   ```sh
   # switch to correct directory
   cd laravel_pub
   # fix file 
   dos2unix.exe entrypoint.sh
   # Start container
   docker compose up -d
   ```
1. Setup `hosts`: edit `C:\Windows\System32\drivers\etc\hosts` and add
   ```
   127.0.0.1 dev.example.com
   ```
1. Go to `GitHub` -> `Code`and open `.env.example`file and click on `raw` then `ctrl+S` to and save file in `laravel_pub` folder and name it as `.env` and select `save as type` as `all files`

If give `can't provide a secure connection` error then run:
```
docker container restart nginx-proxy
docker container logs -f nginx-proxy
```



# Trust Root SSL
Trust self-signed certificates: This will avoid you to see the alert "your connection is not private".
1. In Chrome Go to: `chrome://settings/certificates`
   - Go to Trusted `Root Certification Authorities` 
   - import `ca.crt` from `E:\a1_repo\docker_shared\conf\certs\`
1. In Firefox Go to `about:config#privacy`
   - On the bottom of the page, click on `View certificates`, 
   - Select `Authorities` > `Import` 
   - Browse to `ca.crt` from `E:\a1_repo\docker_shared\conf\certs\`
   - Check Trust the `CA to identify websites`


