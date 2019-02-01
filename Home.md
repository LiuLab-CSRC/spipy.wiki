<p align="center">
<img src="https://user-images.githubusercontent.com/10257966/41422507-9f118738-702b-11e8-82c9-892b3eba7245.png">
</p>
<p align="center"><b>spipy</b> : Python tools for XFEL Single-Particle-Imaging analysis and reconstruction</p>

***
### 1. Architecture

* [analyse](https://github.com/LiuLab-CSRC/spipy/wiki/analyse)
	* [q](https://github.com/LiuLab-CSRC/spipy/wiki/analyse#1-spipyanalyseq) ------------- tools for pixel transmission between reciprocal space and real space
	* [saxs](https://github.com/LiuLab-CSRC/spipy/wiki/analyse#2-spipyanalysesaxs) ---------- tools for generating and analyzing averaged intensity profile (SAXS)
	* [orientation](https://github.com/LiuLab-CSRC/spipy/wiki/analyse#3-spipyanalyseorientation) --- tools for 3D orientation ssampling, analysis and visualization
	* [SH_expan](https://github.com/LiuLab-CSRC/spipy/wiki/analyse#4-spipyanalysesh_expan) ------ (spherical) harmonics analysis
	* [criterion](https://github.com/LiuLab-CSRC/spipy/wiki/analyse#5-spipyanalysecriterion) ----- metrics for SPI reconstruction
	* [rotate](https://github.com/LiuLab-CSRC/spipy/wiki/analyse#6-spipyanalyserotate) -------- 3D matrix rotation and alignment
* [image](https://github.com/LiuLab-CSRC/spipy/wiki/image)
	* [radp](https://github.com/LiuLab-CSRC/spipy/wiki/image#1-spipyimageradp) ---------- radial profile tools and spherical/circle shells/solid generation
	* [quat](https://github.com/LiuLab-CSRC/spipy/wiki/image#2-spipyimagequat) ---------- quaternion calculation
	* [classify](https://github.com/LiuLab-CSRC/spipy/wiki/image#3-spipyimageclassify) ------ single particle diffraction classification
	* [preprocess](https://github.com/LiuLab-CSRC/spipy/wiki/image#4-spipyimagepreprocess) ---- pretreatment tools for raw data
	* [io](https://github.com/LiuLab-CSRC/spipy/wiki/image#5-spipyimageio) ------------ read/write data from/to different formats
* [merge](https://github.com/LiuLab-CSRC/spipy/wiki/merge)
	* [emc](https://github.com/LiuLab-CSRC/spipy/wiki/merge#1-spipymergeemc) ----------- orientation recovery and merging using EMC algorithm
	* [utils](https://github.com/LiuLab-CSRC/spipy/wiki/merge#2-spipymergeutils) --------- utility functions for merging, such as slices generation and merge, etc
* [phase](https://github.com/LiuLab-CSRC/spipy/wiki/phase)
	* [phase2d](https://github.com/LiuLab-CSRC/spipy/wiki/phase#1-spipyphasephase2d) ------- 2d phasing algorithms : relaxed averaged alternating reflections, difference map and error reduction
	* [phase3d](https://github.com/LiuLab-CSRC/spipy/wiki/phase#2-spipyphasephase3d) ------- 3d phasing algorithms : relaxed averaged alternating reflections, difference map and error reduction
* [simulate](https://github.com/LiuLab-CSRC/spipy/wiki/simulate)
	* [sim](https://github.com/LiuLab-CSRC/spipy/wiki/simulate#2-spipysimulatesim) ----------- simulate diffraction photon patterns from pdb files, by direct Fourier transformation of density map
	* [sim_adu](https://github.com/LiuLab-CSRC/spipy/wiki/simulate#1-spipysimulatesim_adu) ------- simulate diffraction intensity patterns from pdb files, by atom scattering simulation

**Example** : 

~~~python
from spipy.analyse import saxs
import spipy.image as spiimage
~~~

</br>

***
### 2. Install

> The package need **Anaconda python2.7** version installed in advance. Download [here](https://www.anaconda.com/download/)

**2.1 Download**

```shell
git clone https://github.com/LiuLab-CSRC/spipy.git
```

**2.2 Make file**

**`[Firstly]`**

To compile **EMC module** of the program, MPI, openmp and gsl are required. 
Fully compiling is only support on **LINUX** machine:

```shell
# Only for LINUX
# After putting the downloaded package to somewhere you want, 'cd' into the 'spipy' directory and run
./make_all.sh
```

But, if you don't need to use **spipy.merge.emc** (module) and **spipy.simulation.sim** (module), you can **skip the compiling** of these two parts and use other functions of this package, which is the only choice for **MacOS**:

```shell
# For both LINUX and MacOS
# After putting the downloaded package to somewhere you want, 'cd' into the 'spipy' directory and run
./make_all.sh -x
```

**`[You should know]`** 

<!-- As macos/OSX do not support openMP for its built-in clang, you are required to specify another gcc compiler with MPI and openMP installed (**We recommend gcc-7 or higher**). -->

If you are using Linux, notice that mpicc version in Anaconda maybe **lower than 2.0.0** and **can not be used** to compile this program, you need to install independent openmpi (version >= 2.0.0) in your computer.

<!-- **`[How to install openmpi on Linux or gcc-7/openmpi on Mac ?]`** -->
**`[How to install dependencies on Linux ?]`**

<!-- ```shell
1. install gcc-7 (only for Mac)
# Recommend to use HomeBrew
>> brew install gcc@7 
2. install openmpi
# Or install openmpi in **Mac** using Homebrew
>> brew install open-mpi
3. install gsl
# Mac
>> brew install gsl
-->

```shell
1. Check gcc
# You can install new version gcc or just use the default one in LINUX kernel
>> gcc --version

2. install openmpi
# build openmpi from source
>> wget https://www.open-mpi.org/software/ompi/v3.1/downloads/openmpi-3.1.0.tar.gz
# then follow the installation instructions in openmpi document
>> ...
# add installation path to your ~/.bashrc (or ~/.bash_profile)
>> vim ~/.bashrc
# export PATH="/Your-Install-path/bin:$PATH"
# export LD_LIBRARY_PATH="/Your-Install_path/lib/:$LD_LIBRARY_PATH"
>> source ~/.bashrc

3. install gsl
# ubnutu
>> apt-get install libgsl0-dev libgsl0-bin
# Centos
>> yum install gsl-devel
# other ...
```

**2.3 Appendix Info**

All dependencies for clean Python 2.7

`numpy` , `scipy` , `scikit-learn` , `matplotlib` , `h5py` , `numexpr` , `psutil` , `mpi4py` , `mrcfile`

</br>

***
<span id="example"></span>
### 3. Help and examples

**You can refer to *help* function of spipy or its modules to get immediate help. For example :** 

```python
"Anaconda Ipython 2.7"
>> import spipy
>> spipy.help()
>> spipy.phase.help()
>> spipy.phase.phase2d.help("function_name")
```

**In the `test_spipy` directory, you can find examples about how to use functions in every modules. For example :**

```shell
cd ./test_spipy/image
# read file
vim test_classify.py
# run file
python test_classify.py   #some scripts need command line parameters
```

**Other basic information can be found in 'info' module, for example:**

```shell
>> import spipy
>> spipy.info.VERSION
# if the package is compiled with openmpi, then there will be
>> spipy.info.EMC_MPI
```