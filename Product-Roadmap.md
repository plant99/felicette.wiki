## Following are a list of tasks to enhance `felicette`

### Improve installation

Using [PEP-518](https://www.python.org/dev/peps/pep-0518/#file-format) to install numpy as build-dependency before running setup.py

### Improve search experience

Action Item: Right now, the options to search for a margin of cloud-cover, dates are hard-coded. These arguments have to be passed through CLI

### Integration of Sentinel-2 dataset

Sentinel data is publicly available for download and usage by [https://scihub.copernicus.eu/](https://scihub.copernicus.eu/), and it gives RGB images at 10m resolution, while current data source Landsat-8 gives 15 at best with panchromatic resolution. The reason Landsat-8 was chosen over Sentinel is AWS instance of Landsat provides option to download each band separately. On the other hand, Sentinel-2 data has to be downloaded for all 13 bands, while we only require 3(R, G, B) for a bare minimum image generation with low resolution. (This requires a copernicus-scihub account)

Also partially free data is available at AWS for download(at a [Requester Pays](https://docs.aws.amazon.com/AmazonS3/latest/dev/RequesterPaysBuckets.html) bucket). 

Action Item: Both configurations need to be made available for usage with `felicette`

### Options for other categories of image

There are other types of basic image-processing which helps classify urban areas, forest-fires, water-resources. An extensive list can be found [here](http://web.pdx.edu/~nauna/resources/10_BandCombinations.htm)

Action Item: To write band-data processors for these categories of images.

### Improve CLI experience

Click has supports for sub-commands. At the current state of `felicette`, it uses only "options" to take user-inputs, which isn't good by design. 

Action Item: Figure out and separate commands and arguments with felicette.
