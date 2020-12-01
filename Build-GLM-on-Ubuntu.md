**Note:*** These instructions have been tested on Ubuntu 20.04.

To install prerequisites:

```
sudo apt update && sudo apt install git gfortran-8 libnetcdf-dev libgd-dev -y
```

Make gfortran-8 the default gfortran:

```
sudo rm /usr/bin/gfortran
sudo ln -s /usr/bin/gfortran-8 /usr/bin/gfortran
```

Then start building:

```
mkdir AquaticEcoDynamics
cd AquaticEcoDynamics

git clone https://github.com/AquaticEcoDynamics/libplot.git

git clone https://github.com/AquaticEcoDynamics/libaed-water.git

git clone https://github.com/AquaticEcoDynamics/libutil.git

git clone https://github.com/AquaticEcoDynamics/GLM.git
cd GLM
```

Edit `GLM_CONFIG` file:

```
vi GLM_CONFIG
```

Change `WITH_PLOTS` value from `TRUE` to `FALSE`:

```
export WITH_PLOTS=false
```

Then build the GLM:

```
FC=gfortran-8 ./build_glm.sh
```

```
sudo ln -s $(realpath glm) /usr/local/bin
```

Run GLM:

```
glm
```

To re-build a package, first clear the directory and then build again:

```
make clean
```

Afterward, undo the change to the `/etc/apt/sources.list` file.

[Source](https://github.com/AquaticEcoDynamics/GLM/issues/10#issuecomment-456713366)

## Download Pre-built Package

http://aquatic.science.uwa.edu.au/research/models/GLM/Download/downloader.php