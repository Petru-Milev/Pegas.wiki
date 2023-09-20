# How to run? 

Running this program is pretty simple. On a supercomputing system, the whole folder MUST necesarilly be put in the ```$HOME``` directory. After this in the mail folder we run the following command: 

```bash
$ sbatch main.jog *path_to_geometry* *name_for_final_folder*
```

For example: 

```
$ sbatch main.jog geometries/water.txt water
```

The geometry input files is of the Gaussian format. I.e., each line is a separate atom with the following structure 

```
Atom1_name x y z
Atom2_name x y z 
...
AtomN_name x y z
```

Where *atomn_name* is the name of the atom, and *x, y, z* is the x, y, z position of the atoms. <br> 

Variation of the electric field is the following: 

```
+- (0.0002, 0.0004, 0.0008, 0.0016, 0.0032, 0.0064, 0.0128
```

Variation of the displacement of atoms along x, y, and z axis is the following: 

```
+- (0.005, 0.01, 0.02, 0.04, 0.08)
```

All of the above values can be changes in the script in the *electric_field* folder. 

# Limitations 

* This program was tested only on the Wroclaw Supercomputing Center. On another supercomputing centers there might be problems starting from the architecture of the supercomputing system, finishing by some minor differences in bash. I tried running this program on the Donostia Supercomputing Center (https://scc.dipc.org/docs/), but unfortunately during the execution of the script, some of the ls commands where displacing the files in the wrong order comparing to Wroclaw supercomputing center, and this was messing up with computation of derivatives. Unfortunately, during coding this program I did not take into account to avoid similar problems.

* Also, the beginning of the main.job script needs to be changed according to the supercomputer architecture. 

* The program is very static. You need to change the code itself to make different changes in the program. This is a mistake I did not take into account when coding this program. 

* Also, there might be a lot of management/architecture/coding mistake, as this was my first *big* program that I coded. 
