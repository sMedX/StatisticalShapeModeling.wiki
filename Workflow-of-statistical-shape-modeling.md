
###Extract surfaces from 3D images of target segmentations
```
maskToSurfaceConstructor  -mask liver-seg001.nrrd  -output 001-surface.vtk  -spacing 1  -sigma 10  -iteration 100
```

##Run registration of surface to potential image of the base surface
```
surfaceToImageRegistration -surface 001-surface.vtk  -potential potential.nrrd  -output 001-surface.vtk -iterations 100
```

##Gaussian process model to surface registration
```
%exe%  -model %inp%\gpmodel.h5  -surface %inp%\010-surface-moved.vtk  -output %out%\010-surface-gp-moved-100.vtk %report% %vars%
```

##Building statistical shape model of the liver