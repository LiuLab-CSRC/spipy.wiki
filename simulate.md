### (1) spipy.simulate.sim_adu
> Simulation by atom scattering calculation, and return adu/photon patterns. SLOWER but ACCURATE & FLEXIBLE

> The program takes 3~4 seconds to generate a pattern, MPI parallel is highly recommended.

```text
+:void = multi_process (save_dir:str, pdb_file:str, param:dict, euler_mode:str/'random', euler_order:str/'zxz', euler_range:numpy.2darray/None, predefined:numpy.2darray/None, njobs:int/2, verbose:bool/True)

+:dict = single_process (pdb_file:str, param:dict, euler_mode:str/'random', euler_order:str/'zxz', euler_range:numpy.2darray/None, predefined:numpy.2darray/None, save_dir:str/None, verbose:bool/True)
```

> * **parameters** : This function contains all parameters that [spipy.simulate.sim](https://github.com/LiuLab-CSRC/spipy/wiki/simulate#2-spipysimulatesim) has, and **three more**. You can refer to [Example](https://github.com/LiuLab-CSRC/spipy/wiki/Examples-Tutorials#6-simulation)
>	* `"make_data|scatter_factor"` : bool, whether consider scattering factors of different atoms. default is False
>	* `"make_data|ram_first"` : bool, whether try to save memory while running. As this program is **very memory costing**, we recommend to enable this attribute, although it may lose some calculation speed when detector size is large. But **in most cases, it will save both memory and cpu time**. default is True.
>	* `"make_data|poisson"` : bool, wether add poisson noise on the final patterns, default is False

--
* **multi\_process : simulation in parallel.**

* *[NOTICE]: Use mpi **which you used to compile spipy** to start simulation*

	* `save_dir` : path to save simulation result, a directory path
	* `pdb_file` : path of your input pdb file
	* `param` : simulation parameters, the same with 'spipy.simulate.sim' module
	* _`euler_mode`_ : how to genreate euler angles, str, chosen from 'random', 'helix' and 'predefined', default='random'
	* _`euler_order`_ : rotation order, such as 'zxz' or 'zyz'..., default='zxz'
	* _`euler_range`_ : the range of euler angles to rotate object, numpy.array([ [alpha\_min,alpha\_max], [beta\_min,beta\_max], [gamma\_min,gamma\_max] ]), shape=(3,2)), default=None
	* _`predefined`_ : if euler\_mode is 'predefined', then you have to specify all euler angles used for object rotation, shape=(Ne,3), default=None
	* _`verbose`_ : whether to show detailed information, default=True

* **single_process : simulation entrance function, using a single process**, return simulated dataset, a dict containing all information and result of the simulation, **only if you set 'save\_dir=None'**
	* `pdb_file` : path of your input pdb file
	* `param` : simulation parameters, the same with 'spipy.simulate.sim' module
	* _`euler_mode`_ : how to genreate euler angles, str, chosen from 'random', 'helix' and 'predefined', default='random'
	* _`euler_order`_ : rotation order, such as 'zxz' or 'zyz'..., default='zxz'
	* _`euler_range`_ : the range of euler angles to rotate object, numpy.array([ [alpha\_min,alpha\_max], [beta\_min,beta\_max], [gamma\_min,gamma\_max] ]), shape=(3,2)), default=None
	* _`predefined`_ : if euler\_mode is 'predefined', then you have to specify all euler angles used for object rotation, shape=(Ne,3), default=None
	* _`save_dir`_ : path to save simulation result, a directory path, default is None and then result will be returned
	* _`verbose`_ : whether to show detailed information, default=True

### (2) spipy.simulate.sim
> Simulation by direct Fourier transform of electron density map, and return photon-count patterns

```text
+ work_dir:str

+ config_default:dict

+ :void = generate_config_files (pbd_file:str, workdir:str/None, params:dict/{})

+ :void = run_simulation(skip_check:bool/False)
```
> * **parameters** : refer to [Example](https://github.com/LiuLab-CSRC/spipy/wiki/Examples-Tutorials#6-simulation)
>	* `"parameters|detd"` : float, distance between sample and detector [unit : mm]
>	* `"parameters|lambda"` : float, wave length of laser [unit : angstrom]
>	* `"parameters|detsize"` : int, detector size in width and height (square detector) [unit : pixel]
>	* `"parameters|pixsize"` : float, pixel size of detector [unit : mm]
>	* `"parameters|stoprad"` : int, radius of a circle region at the center of pattern that to be masked out [unit : pixel]
>	* `"parameters|polarization"` : correction due to incident beam polarization, value from 'x', 'y' or 'none'
>	* `"make_data|num_data"` : how many patterns do you want to generate
>	* `"make_data|fluence"` : laser fluence [unit : photons/pulse], usually 1.0e13 ~ 1.0e16 is reasonable for most situations

--
* **work\_dir** : directory you project locates
	
--
* **config\_default** : default configuration parameters, a dict:
```
         {'parameters|detd' : 200.0, 'parameters|lambda' : 2.5,
         'parameters|detsize' : 128, 'parameters|pixsize' : 0.3,
         'parameters|stoprad' : 0, 'parameters|polarization' : 'x',
         'make_data|num_data' : 100, 'make_data|fluence' : 1.0e14}
```
--
* **generate\_config\_files : configure simulation parameters, make project dir and copy neccessary files to your work_dir**, NO return
	* `pdb_file` : path of your pdb file used in simulation [/..../xx.pdb]
	* _`workpath`_ : choose a path to set up your project, ABSOLUTE PATH ! default is current dir
	* _`name`_ : give your project a name, default is None, program will choose a name for you
	* _`params`_ : parameters dict, { "section\_1|param\_1": value_1, ... }, for default program will use 'config\_default'

--
* **run\_simulation : start simulation after configuing**, NO return
	* _`skip_check`_ : skip checking files' overwriting and unusual oversampling, default = False

