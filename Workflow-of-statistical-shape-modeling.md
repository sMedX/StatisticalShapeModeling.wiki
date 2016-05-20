**Select relevant example of the shape and extract base surface and potential**
```
maskToSurfaceConstructor -mask liver-seg001.nrrd -output surface.vtk -potential potential.nrrd -spacing 1 -sigma 10 -iteration 100
```

**Extract surfaces from 3D images of target segmentations**
```
maskToSurfaceConstructor -mask liver-seg001.nrrd -output 001-surface.vtk -spacing 1 -sigma 10 -iteration 100
```


**Run registration of surface to potential image of the base surface**
```
surfaceToImageRegistration -surface 001-surface.vtk -potential potential.nrrd -output 001-surface.vtk -iteration 100
```

**Build Gaussian process model of the base surface**
```
statismo-build-gp-model -r surface.vtk -o gpmodel.h5 -k gaussian -s 50 -p 50 -n 100
```


**Gaussian process model to surface registration**
```
shapeModelToSurfaceRegistration -model gpmodel.h5 -surface 001-surface.vtk -output 001-surface-gp.vtk -mscale 3 -iteration 100 -regularization 0.1
```

**Building statistical shape model of the liver**
```
statismo-build-shape-model -p GPA -l sliver07.txt -o pcamodel.h5
```