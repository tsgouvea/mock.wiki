# Installation

Using Linux is recommended.

This should also work on Mac OS X, but has not been very well tested. See [notes on OS X](https://github.com/tsgouvea/mock/wiki/_new?wiki%5Bname%5D=_Sidebar/Notes on OSx.md).

At some point, this may run on windows.

Note: If you have a prior version of MountainLab installed, then you may want to uninstall it for sanity's sake (either via apt-get remove or by removing mountainlab/bin from your path), although it is possible for them to co-exist since the command-line utilities have different names. Note that the processor plugin libraries work equally well and simultaneously with both (we have *not* changed the .mp spec system, see below).


## Step 1: Install the prerequisites

* NodeJS -- you must use a recent version. [Details.](./docs/prerequisites.md)
* MongoDB -- [Details.](./docs/prerequisites.md)
* Python 3 with pip -- optional but required for most plugin packages. [Details.](./docs/prerequisites.md)

## Step 2: Clone this repository and install using npm (node package manager)


Open a terminal, ```cd``` to an installation folder, and then run:

```
git clone https://github.com/flatironinstitute/mountainlab-js
cd mountainlab-js
npm install
```
Then, add "mountainlab-js/bin" to your PATH variable. This can be done by adding the following line to your ~/.bashrc file and then opening a new terminal:

```
export PATH=[your/path/to]/mountainlab-js/bin:$PATH
```

Test the installation by running
```
ml-config
```

The output of this command will explain how to configure MountainLab on your system (it simply involves setting environment variables by editing a .env file). Further information is provided below.

Further test the installation by running
```
ml-list-processors
```

This should list the names of the system processors that are distributed with MountainLab-js


## Step 3: Install plugin processor libraries

Note: the following plugin processor libraries require python 3 and pip to be installed (see above).

Create the following folder:

```
mkdir -p ~/.mountainlab/packages
```

This is the default location for plugin processor libraries (see the output of the ml-config command).

It is recommend that you use a python virtualenv for what follows. [Details.](./docs/prerequisites.md).

To get started with the examples, clone and install the following two packages. The first is for generic utilities for working with electrophysiology datasets. The second is our spike sorting algorithm, MountainSort v4.

```
cd ~/.mountainlab/packages
git clone https://github.com/magland/ml_ephys
cd ml_ephys
pip3 install --upgrade -r requirements.txt
```

```
cd ~/.mountainlab/packages
git clone https://github.com/magland/ml_ms4alg
cd ml_ms4alg
pip3 install --upgrade -r requirements.txt
```

Now test that the new processors have been installed:

```
ml-list-processors
```

## Step 4: Configuration

As you will learn from running the ```ml-config``` command, MountainLab can be configured by setting environment variables. Ideally these should should be specified in the ~/.mountainlab/mountainlab.env file, but those values can also be overridden by setting the variables by command-line in the terminal.

The following are some of the configuration variables (they each have a default value if left empty):
* `ML_TEMPORARY_DIRECTORY` -- the location where temporary data files are stored (default: /tmp/mountainlab-tmp)
* `ML_PACKAGE_SEARCH_DIRECTORY` -- the primary location for ML processing packages (default: ~/.mountainlab/packages)
* `ML_ADDITIONAL_PACKAGE_SEARCH_DIRECTORIES` -- optional additional directories to search for packages (colon separated list)
* `ML_ADDITIONAL_PRV_SEARCH_DIRECTORIES` -- optional additional directories to search for files pointed to by .prv objects

## Step 5: Install additional programs

If you are doing spike sorting, then you will also want to install the following for visualization:

[ephys-viz](https://github.com/flatironinstitute/ephys-viz) - Widgets for visualization of electrophysiology experiments and the results of spike sorting.
