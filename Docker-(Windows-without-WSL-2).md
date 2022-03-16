## Setup

1. In this folder, `Right-click -> Open in Windows Terminal` to open command prompt. Now run `docker.bat` to build the image for our container.
2. Once the build is successful, open Docker Desktop and locate the image
3. Click the blue RUN button
4. **Name** the image whatever you like
5. Leave **Ports** alone
6. Set **Host Path** to this folder
7. Set **Container Path** to `/loopymint2`
8. Click RUN
9. Once running, find the container in the list and click CLI to open the shell prompt.

## Generating Images

Once at this shell prompt, you can run the image generator and specify how many unique items you want to create.

```shell
$ generate --count 100
```

If you decide that you want to mint another batch, you can specify a starting ID on the command to pick up where you left off. The script will automatically pull in data from previous batches to make sure each token is still unique within the entire collection.

```shell
$ generate --id 101 --count 100
```

Should you need to clear out generated images and metadata to start over from scratch, you can run the script with the `--empty` argument to clear the folders before you generate again. Only use this if you want to erase items you may have already generated! This will not delete source layers.

```shell
$ generate --empty --count 100
```

## Generating Metadata

After you generate the images and upload to IPFS, add your CID to the `.env` file and you can then generate the metadata JSON files.

```shell
$ metadata
```

You can also pass the CID on the command line if you want to put this into a for loop, etc.:

```shell
$ metadata --cid Qmeq2WXT5obb1WxU6aWbgFAqMmgmjZmVsLuL25GTLdYcQD
```

The seed can also be specified on the command line. If you have a seed set in your `.env`, the command line argument takes precedence.

```shell
$ generate --seed SomEBullMeSS --count 100
```