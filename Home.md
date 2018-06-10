<center> spipy : Python tools for Single Particle Imaging analysis and reconstruction</center>

***
### 1. Architecture

* [analyse](https://github.com/LiuLab-CSRC/spipy/wiki/analyse)
	* q ------------- tools for pixel transmission between reciprocal space and real space
	* saxs ---------- tools for generating and analyzing averaged intensity profile (SAXS)
	* orientation --- tools for 3D orientation ssampling, analysis and visualization
	* SH_expan ------ (spherical) harmonics analysis
	* criterion ----- metrics for SPI reconstruction
	* rotate -------- 3D matrix rotation and alignment
* [image](https://github.com/LiuLab-CSRC/spipy/wiki/image)
	* radp ---------- radial profile tools and spherical/circle shells/solid generation
	* quat ---------- quaternion calculation
	* classify ------ single particle diffraction classification
	* preprocess ---- pretreatment tools for raw data
	* io ------------ read/write data from/to different formats
* [merge](https://github.com/LiuLab-CSRC/spipy/wiki/merge)
	* emc ----------- orientation recovery and merging using EMC algorithm
	* utils --------- utility functions for merging, such as slices generation and merge, etc
* [phase](https://github.com/LiuLab-CSRC/spipy/wiki/phase)
	* phase2d ------- 2d phasing algorithms : relaxed averaged alternating reflections, difference map and error reduction
	* phase3d ------- 3d phasing algorithms : relaxed averaged alternating reflections, difference map and error reduction
* [simulate](https://github.com/LiuLab-CSRC/spipy/wiki/simulate)
	* sim ----------- simulate photon patterns from pdb files, by direct Fourier transformation of density map
	* sim_adu ------- simulate add patterns from pub files, by atom scattering simulation

**Example** : 

~~~python
from spipy.analyse import saxs
import spipy.image as spiimage
~~~

</br>

***
### 2. Install

**> The package need Anaconda2 installed in advance**

**Download**

```shell
git clone https://github.com/LiuLab-CSRC/spipy.git
```

**Make file**

```shell
# After putting the downloaded package to somewhere you want, then cd into the package and run
./make_all.sh
```
**`[Notice]`** As macos/OSX do not support openMP for its built-in clang, you are required to specify another gcc compiler with MPI and openMP installed (We **recommend gcc-7 both for Linux and Macos**)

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
open test_classify.py
python test_classify.py   #some scripts need command line parameters
```