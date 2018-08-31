Welcome to the basil_asl wiki!*Welcome to the basil_asl wiki**!\
This code is adapted from [BASIL](https://github.com/ibme-qubic/asl-docs/blob/master/basil.rst) but some features were added to suit our preprocessing steps with the lab's [xcpEngine](https://github.com/PennBBL/xcpEngine). It can be use just like [BASIL](https://github.com/ibme-qubic/asl-docs/blob/master/basil.rst) but the registration is done by [ANTs](http://stnava.github.io/ANTs/). The FLIRT and FNIRT  registration methods of FSL were suppressed. 

The main code is  [perfusion_basil](https://github.com/a3sha2/basil_asl/blob/version2/perfusion_basil) similar to [oxford_asl ](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/oxford_asl) in FSL and BASIL . If you are planning on using this code, it requires ANTs and FSL but there is singularity container that does not require prior installation of dependencies. There  codes  available to build container but requires prior installation of [Singularity](https://singularity.lbl.gov/) and [Neurodocker](https://github.com/kaczmarj/neurodocker).

The code is run the same way like [oxford_asl ](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/oxford_asl) but need to do --more for more information. If you want to  do Partial Volume (PV) corrections, grey  and white matters' partial volume estimates or probability maps are required. In addition, the transformation matrix (struct2asl)  is  required to coregistered  GM and WM to asl data space. The transformation matrix is arranged as shown below for ANTs registration: 

`Transform: MatrixOffsetTransformBase_double_3_3
Parameters: 1 0 0 0 1 0 0 0 1 0 0 0
FixedParameters: 0 0 0`

 `_not always 0, some are negatives values_`


This is obtained from coregistration of structural image and asl data. 
If user want the result in structural space, a transformation matrix (asl2struct)  is required as well as structural image for the purpose of registration.

To be continued 