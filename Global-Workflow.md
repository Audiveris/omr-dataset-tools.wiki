
The following diagram presents a global scenario for building and using the OMR Dataset.

[[https://github.com/Audiveris/docs/blob/master/images/DatasetWorkflow.png|Dataset Workflow]]  

### Task #1. Populating the OMR dataset

The OMR dataset is meant to be a vast collection of pairs "image+annotations", where the annotations
describe every symbol, with its shape and precise bounds, as found in the sheet image.

The diagram depicts several ways to populate the dataset:

* Using MuseScore symbolic data (`.mscz` files) to generate synthetic images with their annotations,

* Using specific tools to add noise / distortion to synthetic images,

* Using Audiveris OMR data (`.omr`) to extract image and related annotations.

### Task #2. Training a classifier

A deep neural network, when properly trained, should be able to work directly on the pixels around a 
given location in a sheet image and tell which symbol, if any, is present there.
The first and foremost role of the OMR dataset is to provide the needed material for such training.

For each fixed-shape symbol in the dataset, we simply need all the pixels located in a rectangular
window centered on the symbol area. 
The image must be scaled to a predefined interline value and all symbol windows have the same 
rectangular size.

There are 3 steps in this training task:

1. **Features**
    - If needed, scale the original image to predefined interline,
    - Generate some none symbols beside the valid symbols,
    - Extract the pixels from each (valid or not) symbol window as a flat vector,
    - Store the vector and symbol index as one row of output file `features.csv`,
    - Store mean values and standard deviations for pixels and symbol dimensions into corresponding 
`xxx.norms` output files.
    - Optionally, generate a control image, with valid symbol bounds and invalid locations.

2. **SubImages** (optional step, meant for visual checking)
    - For each row of `features.csv`, regenerate the corresponding sub-image.

3. **Training**
    - Allocate a new deep neural network (or reload it, if it already exists),
    - Read batches of vectors out of `features.csv`,
    - Pre-process each vector to normalize pixel values,
    - Iterate training on batch,
    - Finally store the network trained parameters into `cnn-model.zip`.
 
### Task #3. Using the trained classifier

Once we have a trained classifier, we can use it within an OMR engine like Audiveris:

* Reload the classifier from `cnn-model.zip`,
* Take a  view, properly scaled on predefined interline value, of a music sheet,
* Normalize its pixels by applying `pixels.norms` values from the training set,
* For any given location, extract the vector of pixels out of fixed rectangular window,
* And run the classifier on the vector, to get the most probable symbol(s) centered on the location.