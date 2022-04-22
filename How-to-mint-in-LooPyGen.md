# Mint a collection

This section will guide you through minting NFTs from your collection generated with LooPyGen.

**TODO: Write section**

# Batch mint a folder

This section will guide you through batch minting from a folder of NFTs.

## Prepare the files

### 1. Open the LooPyGen folder in your file explorer

**For Linux and MacOS**, simply navigate to the LooPyGen folder

**For Windows**, paste the following in the File Explorer address bar: `\\wsl$\`

![wsl-path](https://user-images.githubusercontent.com/2715455/164612504-84d8b5d0-aaf2-4399-80c4-2910b81a942b.png)

Then navigate to `Ubuntu___` > `home` > `<username>` > `LooPyGen`

![loopygen-folder](https://user-images.githubusercontent.com/2715455/164612197-56c7d59d-9f8e-47dc-b6a9-7bcc1c0925c3.png)

### 2. Copy your NFTs over

* Create a new folder in LooPyGen (for example `mynfts`)
* Copy all the NFTs to mint into the new folder

### 3. Configure the collection

* In the terminal, run this command to create a base `.env` file:

```sh
cp minter/.env.loopygen .env
```

* Open the `.env` file in a text editor, and fill in these fields:
  * `COLLECTION_NAME` (required)
  * `COLLECTION_DESCRIPTION` (optional)
  * `ROYALTY_PERCENTAGE` (optional)
  * `ARTIST` (optional)
  * You can ignore the rest

![env-minter](https://user-images.githubusercontent.com/2715455/164644755-503450f0-1973-4645-a038-aa2c9678f279.png)

## Prepare metadata

* In the terminal, use the `prepare` command to create a template for each NFT in a folder

```sh
./docker.sh prepare --idir mynfts --metadata
```

![prepare-metadata](https://user-images.githubusercontent.com/2715455/164618655-22ffca4d-164e-4b6f-97b7-28f414eea530.png)

* Edit the new metadata files in `generated/metadata` to your taste. You can add attributes, properties if you want

* Once finished editing, create a list of CIDs to mint with this command:

```sh
./docker.sh prepare --idir generated/metadata
```

![prepare-cids](https://user-images.githubusercontent.com/2715455/164619523-794a38e7-b362-408c-9d9f-34cdcd559737.png)

***NOTE:*** If you modify any metadata file after running the previous command, you will have to re-run it to update the list of CIDs.

## Mint

* Upload both the `mynfts` folder and the `metadata` folder (from `generated/metadata`) to your favorite IPFS gateway

![pinata-folders](https://user-images.githubusercontent.com/2715455/164620110-1d76267c-cd9a-4bbc-99b0-8b13a1fa4379.png)
![pinata-metadata](https://user-images.githubusercontent.com/2715455/164620439-1b19f5c9-9b9f-4c9c-9a89-98f281d48b18.png)
![pinata-mynfts](https://user-images.githubusercontent.com/2715455/164620536-7c0ca985-9663-4f8e-86af-366dfbf42abe.png)

* Go to http://localhost:8080/ and go through the Minting Config Setup

![minting-setup](https://user-images.githubusercontent.com/2715455/164621496-8b66a40c-4327-4bd7-94d5-06d8da9f286e.png)

* Test mint to make sure everything is working properly

```sh
./docker.sh mint --json generated/metadata-cids.json --amount 1 --testmint
```

Reply `y` and hit enter at the fee prompt (this is a test mint, no cost will incur)

![mint-test](https://user-images.githubusercontent.com/2715455/164630095-718cedd8-22c4-4798-8af0-c8ba2f893c9c.png)

* ***IMPORTANT:*** Compare 2-3 of the CIDs in this result window (red rectangle) to the metadata files CIDs in Pinata (red rectangle above). **Make sure they match!**

* If the CIDs match, you can go ahead and mint for real with the same command, without `--testmint`

```sh
./docker.sh mint --json generated/metadata-cids.json --amount 1 --testmint
```

![mint-forreal](https://user-images.githubusercontent.com/2715455/164634158-2af11a71-19cb-462e-a7d5-2c74b0d9554a.png)
