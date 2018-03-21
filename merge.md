### (1) spipy.merge.emc

*--> " EMC merging algorithm implemetation "*

```text
+ config_essential:dict

+ config_advanced:dict

+ :void = new_project (data_path:str, inh5:str, #path:str/None, #name:str/None)

+ :void = config (params:dict)

+ :void = run (num_proc:int, num_thread:int, iters:int, #nohup:bool/False, #resume:bool/False, #cluster:bool/True)

+ :void = use_project (project_path:str)
```
--
* **config\_essential** : dict of important parameters
	* **keys** : refer to [Examples](#example)
		* 'parameters|detd' : distance between sample and detector [unit : mm]
		* 'parameters|lambda' : wave length of laser [unit : angstrom]
		* 'parameters|detsize' : detector size in width/height [unit : pixel]
		* 'parameters|pixsize' : pixel size of detector [unit : mm]
		* 'parameters|stoprad' : radius of a circle region at the center of pattern that will not be used in orientation recovery, but will be merged to final scattering volume [unit : pixel]
		* 'parameters|polarization' : correction due to incident beam polarization, value from 'x', 'y' or 'none'
		* 'emc|num_div' : level that used to generate quaternions, also known as n, where M<sub>rot</sub>=10(n+5n<sup>3</sup>)
		* 'emc|need\_scaling' : whether need to scale patterns' intensities
		* 'emc|beta' : beta value of emc method
		* 'emc|beta\_schedule' : for example, if 'emc|beta\_schedule' = '1.414 10', that means for every 10 iterations, beta = beta * 1.414
		
--
* **config\_advanced** : dict of advanced parameters
	* **keys** : refer to [Example](#example)
		* 'parameters|ewald\_rad' : radius of ewald sphere, used to control oversampling rate
		* 'make\_detector|in\_mask\_file' : path of mask file that operate on input patterns, masked pixels will not be used for both orientation recovery and merging. **Usually, most experiments need mask file**
		* 'emc|sym_icosahedral' : bool (0/1), whether to force icosahedral symmetry in orientation recovery
		* 'emc|selection' : 'even', 'odd' and 'None', where 'even' / 'odd' means only patterns whose index is even / odd will be used. 'None' means all patterns will be used
		* 'emc|start\_model\_file' : path of file that store initiate model which will be used at the start of emc program

--
* **new\_project : create a new project at your given path**, NO return
	* data_path : path of your dataset file, MUST be h5 file
	* inh5 : path of patterns inside h5 file, patterns should be stored in a numpy.ndarray, shape=(Nd,Nx,Ny)
	* #path : create work directory at your give path, set None to use current dir, default=None
	* #name : give a name to your project, set None to let program choose one for you, default=None
	
--
* **config : edit configure file**, NO return
	* params : dict, parameters that you want to modified. refer to [example code](#example)

--
* **run : start emc**, NO return
	* num_proc : int, how many processes to run in parallel
	* num_thread : int, how many threads in each process
	* iters : int, how many reconstruction iterations
	* #nohup : bool, whether run in the background, default=False
	* #resume : bool, whether run from previous break point, default=False
	* #cluster : bool, whether you will submit jobs using job scheduling system, if True, the function will only generate a command file at your work path without submitting it, and ignore nohup value; if False, the program will run directly. default=True
	* **[Notice] As this program costs a lot of memories, use as less processes and much threads as possible. Recommended strategy : num\_proc * num\_thread ~ number of cores in all of your CPUs. Let one cluster node support 1~2 processes. (Mentioned, using too many processes may cause low precision in merging result)**

--
* **use\_project : switch to a existing project**, NO return
	* project_path : str, the path of project directory that you want to switch to