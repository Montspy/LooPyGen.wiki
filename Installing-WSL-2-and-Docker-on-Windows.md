# Install Docker Desktop
On Windows, download and install [Docker Desktop for Windows](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe)

# Install WSL2 and required packages
#### 1. Install Ubuntu 20.04 LTS from the [Microsoft Store](https://www.microsoft.com/store/productId/9MTTCL66CPXJ)

#### 2. Upgrade your Ubuntu installation to WSL2

* Open a Command Prompt:

![start-cmd](https://user-images.githubusercontent.com/2715455/163852959-2297d1f4-7207-45eb-b7f0-f7856f94d2ff.png)

* Copy this command and paste it (right click in the command prompt window) to check the WSL version of your Ubuntu installation:
```sh
wsl.exe -l -v
```
![wsl-version](https://user-images.githubusercontent.com/2715455/163863714-3847d964-c403-4b5d-94eb-b2b63e8a072a.png)

* If `VERSION` is `1`, then run this command (replace `<ubuntu name>` with the exact name shown from the previous command):

_**NOTE**: If `VERSION` is `2`, you can skip this step._
```sh
wsl.exe --set-version <ubuntu name> 2
```
* Close the command prompt

#### 3. Start the Ubuntu 20.04.4 LTS application

![start-ubuntu](https://user-images.githubusercontent.com/2715455/161692947-7c1352dd-8aa4-4ea9-a60c-67bcb6493861.png)

#### 4. Create a user and password by following the prompt (your password will not display, this is normal)

![create-user](https://user-images.githubusercontent.com/2715455/161692997-655ca9c3-b53f-4c12-8d57-6c0723855cb0.png)

#### 5. Run these commands one at a time (you may be asked for your password):

First command:
```
sudo apt-get update
```
Second command:
```
sudo apt-get install docker
```

Third command:

_**NOTE**: If this command gives you an error, you can safely skip it._

```
newgrp docker
```

# Setup Docker Desktop for Windows

1. Open the Docker Desktop application

![start-docker](https://user-images.githubusercontent.com/2715455/161693037-918592d7-75ba-4c0a-8520-315680b0484a.png)

2. Go to settings (1), General (2) and check the "Use the WSL 2 based engine" (3).

![docker-setting-general](https://user-images.githubusercontent.com/2715455/161693060-4d2d1cb3-c936-44d4-956a-fb64f8f9e5a6.png)

3. Still under settings, go to Resources (1), WSL INTEGRATION (2), check the "Ubuntu20.04LTS" box (3). Hit "Apply & Restart" to save the settings

_**NOTE**: If Ubuntu doesn't appear, you need to [upgrade your Ubuntu installation to WSL2](#2-upgrade-your-ubuntu-installation-to-wsl2)._

![docker-setting-resources](https://user-images.githubusercontent.com/2715455/161693081-2692cf59-fe40-41e1-b3fc-c89f071b13b6.png)

# Download and install the minter

Back in Ubuntu, type these commands one at a time. The last command will take a few minutes to run.

First command:
```
git clone --recurse-submodules https://github.com/sk33z3r/LooPyGen.git && cd LooPyGen
```

Second command:
```
./docker.sh reload
```

Here is an example of the output:

```shell
 ...
 => => writing image sha256:cf6b665bcdc2d6c8ddf40fef3f22e744983b1072c079dc58a2a5f6e0d244dca2
 => => naming to docker.io/library/loopygen_php

Use 'docker scan' to run Snyk tests against images to find vulnerabilities and learn how to fix them
[+] Running 2/2
 ⠿ Container loopygen.php    Started
 ⠿ Container loopygen.nginx  Started
 ```