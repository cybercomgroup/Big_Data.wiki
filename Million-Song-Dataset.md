# Million Song Dataset
The _Million Song Dataset_, is what it sounds, information about one million songs. The dataset can be found [here](https://labrosa.ee.columbia.edu/millionsong/). In total the dataset is ~280GB and ~1000000 files of songs, where each file is a song. Since 280GB is too much space for our computer, we have to use less. What's good about this dataset is that you can download which _"letters"_ you want to. We choose to use letters **A** - **O**, which ends up at about 135gb and is a large enough size for our purposes.
## Overview
## File format
Originally, files are stored in HDF5. This format is not easy to use for use. We used an existing HDF5 to csv parser for this dataset and modified it a bit to fit our purposes. A csv file is much easier to use and takes much less space. All of the data is still there, a bit over 200000 entries, just in a more accesible format.
## The plan