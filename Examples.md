> All test codes can be found in $SPIPY_HOME/test_spipy/*

### 1. io example
```python
from spipy.image import io
```

**(1) pdb to density map transfer**
```python
density = io.pdb2density(pdb_file='1N0U1.pdb', resolution=1.5)
```
![](https://user-images.githubusercontent.com/10257966/39116409-f68d9c2e-4716-11e8-912c-a955a99b0a79.jpg)

**(2) write/read ccp4**
```python
io.writeccp4(volume=volume, save_file='1N0U1.ccp4')
```

**(3) read pdb (only atom coordinates, index and mass)**
```python
atoms = io._readpdb(pdb_file='$YOUR_PDB_FILE')
```

### 2. pre-process example
```python
from spipy.image import preprocess
```

**(1) hit find**
```python
hits = preprocess.hit_find(dataset=data, background=background, radii_range=[10, 100], mask=mask, cut_off=10)
```

**(2) fix artifact and transfer adu to photon counts**
```python
data = np.load("test_adu.npy")
artifact = np.load("artifacts.npy")
artifact = np.where(artif==1)
artifact = np.vstack((artif[0], artif[1])).T
mask = np.load("mask.npy")
fix_data = preprocess.fix_artifact(dataset=data, estimated_center=np.array(data[0].shape)/2, artifacts=artifact, mask=mask )
adu, newdata = preprocess.adu2photon(dataset=fix_data, mask=mask, photon_percent=0.1, nproc=1, transfer=True, force_poisson=False)
```
![](https://user-images.githubusercontent.com/10257966/39118419-f762b71a-471b-11e8-8552-07acfcdbc3e4.png)

**(3) fix artifact without any artifacts location provided**
```python
# make sure the the input dataset is large enough and thus pattern numbers in each bin are no less than 100
newdata = preprocess.fix_artifact_auto(dataset=data, estimated_center=np.array(data[0].shape)/2, njobs=2, mask=mask, vol_of_bins=50)
```
![fix_art_auto_](https://user-images.githubusercontent.com/10257966/39118768-b4701a50-471c-11e8-82b3-3a5d1f31d0a0.png)