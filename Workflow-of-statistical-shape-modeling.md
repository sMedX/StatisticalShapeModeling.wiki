
###Extract surface from 3D mask images of the livers
```
%exe%  -mask %dbase%\001\liver-seg001.nrrd  -surface %out%\surface.vtk  -potential %out%\potential.nrrd  %vars%
```

##Surface to image registration
```
%exe%  -surface %inp%\001-surface.vtk  -potential %inp%\potential.nrrd  -output %out%\001-surface-moved.vtk  %report%  %vars%
```

##Gaussian process model to surface registration
```
%exe%  -model %inp%\gpmodel.h5  -surface %inp%\010-surface-moved.vtk  -output %out%\010-surface-gp-moved-100.vtk %report% %vars%
```

##Building statistical shape model of the liver