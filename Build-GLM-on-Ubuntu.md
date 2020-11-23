To install prerequisites:

```
sudo vi /etc/apt/sources.list
```

Add the following line:

```
deb http://us.archive.ubuntu.com/ubuntu bionic main universe
```

Then:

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
cd libplot
make
cd ..

git clone https://github.com/AquaticEcoDynamics/libaed-water.git
cd libaed-water
F90=gfortran-8 make
cd ..

git clone https://github.com/AquaticEcoDynamics/libutil.git
cd libutil
F90=gfortran-8 make
cd ..

git clone https://github.com/AquaticEcoDynamics/GLM.git
cd GLM
FC=gfortran-8 ./build_glm.sh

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