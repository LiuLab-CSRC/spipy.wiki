> All test codes can be found in $SPIPY_HOME/test_spipy/*

### 1. io example

(1) pdb to density map transfer
```python
density = spipy.image.io.pdb2density(pdb_file='1N0U1.pdb', resolution=1.5)
```
![](https://user-images.githubusercontent.com/10257966/39116409-f68d9c2e-4716-11e8-912c-a955a99b0a79.jpg)

(2) write/read ccp4
```python
spipy.image.io.writeccp4(volume=volume, save_file='1N0U1.ccp4')
```

(3) read pdb (only atom coordinates, index and mass)
```python
spipy.image.io._readpdb(pdb_file='$YOUR_PDB_FILE')
```

### 2. pre-process example

(1) 