# Setting up the generator

Make sure the containers are running:

```
$ ./docker.sh up
```

Then head to [http://localhost:8080](http://localhost:8080) to setup your collection and minting config.

## Notes About Exporting Layers from GIMP or Photoshop

* Export each layer at the same size. _Uber_ important. This guarantees alignment of all the items.
* Do not put spaces in your file names!!! Letters, numbers, `_` or `-` only.
* Try to make the names of the images similar to the actual name of the trait, just so it's easier for you later.

## Notes About Generating Animated NFTs

* The notes about exporting layers also apply to animated elements.
* It is recommended (but not required) to export all animations at the same duration, framerate, codec and file format.
* All animated elements should have no audio or stereo audio (mono audio is not supported).
* The generator can export to 3 formats:

| Format | Quality | File size | Compatibility | Transparency | Export time |
| ------ | ------- | --------- | ------------- | ------------ | ----------- |
| MP4    | Highest | Lowest    | High          | **No**       | Slow        |
| WebM   | High    | Low       | High          | Yes, on most browsers | Slow |
| GIF    | Medium  | **Large** | Highest       | Yes          | **Fast** (great for testing when setting up a collection) |

* When enabled, thumbnails generation export the full resolution NFT and a lower quality GIF for the thumbnail.
  * The full resolution NFT will be placed in the metadata's `animation_url` field. The GIF thumbnail will be placed in the `image` field.
  * Some NFT marketplaces and wallets only support image file formats in the metadata `image` field (no MP4 or WebM). For compatibility, it is recommended to enable thumbnails generation.

---

**_NOTE: The following was written for an older version of the app. I am leaving here in case you want more info on the setup for traits on the backend, but the PHP interface will do all of this for._**

## Setup `traits.py` File

Firstly, rename "Collection Name" to be what you want to name your collection.

```
COLLECTION_NAME="My First NFT"
```

Now, you have to understand the layer structure. This seems tedious, but will save a ton of work later.

```python
    {   # layer08
        "layer_name": "Trait Display Name 01",
        "filenames": {
            "Item Display Name 01": "item_01.png",
            "Item Display Name 02": "item_02.png"
        },
        "weights": [
            50,
            50
        ]
    }
```

The above is one layer, and needs to match up to your layer folders.

So, remember that the "Display Name" is what will actually appear in the metadata. So, if your `layer08` should be labeled "Head" when this is all done, you would change the first line like this

```python
        "layer_name": "Head",
```

Then you need to match up your items "Display Names" to your filenames.

```python
        "filenames": {
            "AFRO JAPAN BANDANA": "AFRO_JAPAN_BANDANA.png",
            "BUNNY EARS": "BUNNY_EARS.png",
            "CHEF HAT": "CHEF_HAT.png",
            "COWBOY HAT": "COWBOY_HAT.png"
        },
```

Last part, you need to give them rarities or "weights". You have to have the same amount of "weights" that you do "filenames" So if there are 10 files for "Head", then you have to have 10 "weights" for "Head".

The lower the number you set, the rarer it will be.

The lines correlate to each other, so whatever "weight" is at the top of the list is linked to the "filename" at the top of the list. They go in order from there.

So as an example from my quick set of filenames above, you would need to have weights like this:

```python
        "weights": [
            50,
            10,
            10,
            30
        ]
```

So to put my whole example layer together, it would look like this:

```python
    {   # layer08
        "layer_name": "Head",
        "filenames": {
            "AFRO JAPAN BANDANA": "AFRO_JAPAN_BANDANA.png",
            "BUNNY EARS": "BUNNY_EARS.png",
            "CHEF HAT": "CHEF_HAT.png",
            "COWBOY HAT": "COWBOY_HAT.png"
        },
        "weights": [
            50,
            10,
            10,
            30
        ]
    }
```

Now keep in mind, this is an example of **one layer**. You must do this for all layers and filenames. Remember that **upper and lowercase matters a great deal**

### Background Color

There is a feature in the generator for `Background Color`. It essentially sets a list of RGBA color values to pick from just like `filenames`, for those that don't have or want to design backgrounds.

You can setup your **first layer** to something similar to this:

```python
    {   # Background color
        "layer_name": "Background Color",
        "rgba": {
            "Red":    (192,  54,  54, 255),
            "Green":  ( 54, 192,  54, 255),
            "Blue":   ( 54,  54, 192, 255),
            "None":   (  0,   0,   0,   0),
            "Black":  (  0,   0,   0, 255),
            "White":  (255, 255, 255, 255)
        },
        "weights": [
            2,
            2,
            2,
            1,
            3,
            4
        ],
        "size": (4820, 4873)  # Adjust to the size of your images
    }
```

Important things to note:

* `layer_name` should be left as "Background Color" and must be the first layer in the list.
* The `()` numbers correlate to RGBA. Minimum value is `0`, Maximum value is `255`.
    * `R` = Red
    * `G` = Green
    * `B` = Blue
    * `A` = Alpha (transparency)
* weights should have the same amount of values just like you do for `filenames`