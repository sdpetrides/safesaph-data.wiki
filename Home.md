## Install on Mac M2

Download and install Anaconda for Mac M2

Set up virtual environment.

```
conda create -n corpus python=3.9 pip
conda activate corpus
```

Install necessary packages.

```
pip install -q tfds-nightly tensorflow-macos wrapt
```

Create a dataset template.

```
tfds new safesaph
```

Fill in all TODO sections. Set up the data endpoints.

Build the dataset.

```
tfds build --register_checksums
```


