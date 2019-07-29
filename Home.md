# RD4F-Database and RD4F-Tool wiki !

## About RD4F-Database

### What is RD4F Database?
>Reaction/Diffusion for Fusion (RD4F) is a database of properties for diffusion and trapping paramaters of light atoms (hydrogen, deuterium, tritium or helium) in materials(tunsgten, beryllium, carbon, stainless steel...).

### What is the scientific background?
>Basis of diffusion and trapping of atoms in materials could be find in scientific litterature and technical reports. See for example: Longhurst, G.R. [Tritium permeation model for plasma facing components](https://doi.org/10.2172/10127606) (1992).

### What is the database format?
>Database is store in JSON files. There is one different file per atome/material couple and per source of data. For example: a file for hydrogen in tungsten from Frauenfelder et al. publication and another file for hydrogen in tunsgten from Fernandez et al. publication.


### Which data are include in the database files?
>Properties include in database are grouped in 4 categories:
>* Coefficients values: intertitial diffusivity, solubility and recombinaison coefficients (pre-exponential and activation energy for Arrhenius law).
>* Material: name, atomic number and sybmbol of adatom and material ; lattice type and mean parameter of material ; density of atom and melting temperature of material.
>* Source (in order to identify the bibliographic source of data): author name, doi, publication year and late edition date.
>* Traps: Density, detrapping energy and frequency of traps.

## About RD4F-Tools

### What is RD4F-Tools?
>This tool allows to manage (read and create) JSON files of the Reaction-Diffusion 4 Fusion database, compare easly data of those files and convert data for inputs of Raction-Diffusion codes (e.g. TMAP). 
