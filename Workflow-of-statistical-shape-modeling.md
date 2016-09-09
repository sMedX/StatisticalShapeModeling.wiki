**Covert label images into polydata format**
```
labelToSurface -label liver-seg001.nrrd  -surface 001-surface.vtk -spacing 1 -radius 5 -sigma 5 -iteration 100 
labelToSurface -label liver-seg002.nrrd  -surface 002-surface.vtk -spacing 1 -radius 5 -sigma 5 -iteration 100 

labelToSurface -label liver-seg020.nrrd  -surface 020-surface.vtk -spacing 1 -radius 5 -sigma 5 -iteration 100 
```

**Alignment of shapes, the file data.txt contains a list of filenames of meshes.**
```
alignmentOfSurfaces -list data.txt  -surface aligned.vtk  -transform 2 -iteration 500
```

**Build Gaussian process model for the shape 003-surface-aligned.vtk**
```
statismo-build-gp-model -r 003-surface-aligned.vtk -o gpmodel.h5 -k gaussian -s 50 -p 50 -n 100
```


**Extract surfaces from each 3D images of target segmentations of the database**
```
maskToSurfaceConstructor -mask liver-seg001.nrrd -output 001-surface.vtk -spacing 1 -sigma 10 -iteration 100
```


**Run registration of each surface of the database to the potential image**
```
surfaceToImageRegistration -surface 001-surface.vtk -potential potential.nrrd -output 001-surface.vtk -iteration 100
```

**Registration of the Gaussian process model to each surface of the database**
```
shapeModelToSurfaceRegistration -model gpmodel.h5 -surface 001-surface.vtk -output 001-surface-gp.vtk -mscale 3 -iteration 100 -regularization 0.1
```

**Build statistical shape model of the liver**
```
statismo-build-shape-model -p GPA -l sliver07.txt -o pcamodel.h5
```

**Run cross validation test**
```
crossValidationTest  -list sliver07.txt -report report-cv.csv
```