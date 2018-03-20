<center> spipy : Python tools for Single Particle Imaging analysis and reconstruction</center>

***
### 1. Architecture

* [analyse](https://github.com/LiuLab-CSRC/spipy/wiki/analyse)
	* q ------------- tools for pixel transmission between reciprocal space and real space
	* saxs ---------- tools for generating and analyzing averaged intensity profile (SAXS pattern)
	* orientation --- tools for 3D orientation ssampling, analysis and visualization
	* SH_expan ------ (spherical) harmonics analysis
	* criterion ----- metrics for SPI reconstruction
	* rotate -------- matrix 3D rotation and fitting
* [image](#image)
	* [radp](#radp)
	* [quat](#quat)
	* [classify](#class)
	* [preprocess](#pre)
	* [io](#io)
* [merge](#merge)
	* [emc](#emc)
* [phase](#phase)
	* [phase2d](#phase2d)
	* [phase3d](#phase3d)
* [simulate](#simulate)
	* [sim](#sim)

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
git clone https://github.com/GeekGitman/spipy.git
```

**Make file**

```shell
./make_all.sh
```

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

**In the *'test_spipy'* directory, you can find examples about how to use functions in every modules. For example :**

```shell
cd ./test_spipy/image
open test_classify.py
python test_classify.py   #some scripts need command line parameters
```