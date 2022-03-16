# Loopring Python Minting on Layer 2

## About this App

This is the unofficial Loopring Python Minter on Layer 2. Don't be fooled, this tool does much more than just minting!

The system utilizes a few parts:

1. Python to generate images and metadata according to the standards for the new Layer 2 marketplace.
2. NodeJS to pre-calculate CIDs on images and metadata files.
3. Python to run the batch minting process.

This README has some command info, but the [Wiki pages](https://github.com/sk33z3r/loopymint2/wiki) are slowly getting filled out with more detailed info.

## System Requirements

* [Docker](https://docs.docker.com/engine/install/) or [Python](https://www.python.org/downloads/)

## Setting up the generator

1. Copy the `traits.example.py` file and rename it to `traits.py`.
2. Edit the file according to the comments and examples to match your collection traits and items.
3. Copy the `.env.example` file and rename it to `.env`.
4. Add your information to the file.
    * `MINTER` should be set to the wallet address that mints the collection. Some times this is not the same as the artist.
    * `SEED` can be set to any string as a basis for generation. If you don't specify one here or in the `.env` file, one will be generated for you and stored in the `all-traits.json` file.