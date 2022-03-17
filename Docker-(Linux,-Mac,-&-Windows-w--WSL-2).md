## Setup

You can open a bash terminal, then run the following to clone and build this repo:

```shell
$ git clone --recurse-submodules https://github.com/sk33z3r/LooPyGen.git
$ cd LooPyGen
$ ./docker.sh build
Sending build context to Docker daemon  4.455MB
Step 1/8 : FROM python:3.8-slim-buster
 ---> 5cc8cb0c433a
Step 2/8 : RUN pip install --upgrade pip
 ---> Using cache
 ---> c41a43e68ccf
Step 3/8 : RUN apt-get -y update;     apt-get -y upgrade
 ---> Running in b0de1ea0fcb2
Get:1 http://security.debian.org/debian-security buster/updates InRelease [65.4 kB]
Get:2 http://deb.debian.org/debian buster InRelease [122 kB]
Get:3 http://security.debian.org/debian-security buster/updates/main amd64 Packages [316 kB]
...
Removing intermediate container 5a635f977c14
 ---> 29f50c57b0c1
Step 12/12 : CMD ["bash"]
 ---> Running in d0b767026eb4
Removing intermediate container d0b767026eb4
 ---> 5e6e99aaa565
Successfully built 5e6e99aaa565
Successfully tagged lrc-batch:latest
```

### Starting the docker image

```shell
$ ./docker.sh up
```

## Generating Images

You can run the image generator and specify how many unique items you want to create.

```shell
$ ./docker.sh generate --count 100
```

If you decide that you want to mint another batch, you can specify a starting ID on the command to pick up where you left off. The script will automatically pull in data from previous batches to make sure each token is still unique within the entire collection.

```shell
$ ./docker.sh generate --id 101 --count 100
```

Should you need to clear out generated images and metadata to start over from scratch, you can run the script with the `--empty` argument to clear the folders before you generate again. Only use this if you want to erase items you may have already generated! This will not delete source layers.

```shell
$ ./docker.sh generate --empty --count 100
```

The seed can also be specified on the command line. If you have a seed set in your `.env`, the command line argument takes precedence.

```shell
$ ./docker.sh generate --seed SomEBullMeSS --count 100
```

## Generating Metadata

After you generate the images and upload to IPFS, add your CID to the `.env` file and you can then generate the metadata JSON files.

```shell
$ ./docker.sh metadata
```

You can also pass the CID on the command line if you want to put this into a for loop, etc.:

```shell
$ ./docker.sh metadata --cid Qmeq2WXT5obb1WxU6aWbgFAqMmgmjZmVsLuL25GTLdYcQD
```