**Covert label images into polydata format**
```
labelToSurface -label liver-seg001.nrrd  -surface 001-surface.vtk -spacing 1 -radius 5 -sigma 5 -iteration 100 
labelToSurface -label liver-seg002.nrrd  -surface 002-surface.vtk -spacing 1 -radius 5 -sigma 5 -iteration 100 

labelToSurface -label liver-seg020.nrrd  -surface 020-surface.vtk -spacing 1 -radius 5 -sigma 5 -iteration 100 
```

**Alignment of shapes, the file sliver07.txt contains a list of filenames of meshes.**
```
alignmentOfSurfaces -list sliver07.txt -surface aligned.vtk
```

**Build Gaussian process model for the reference shape 003-surface-aligned.vtk**
```
statismo-build-gp-model -r 003-surface-aligned.vtk -o gpmodel.h5 -k gaussian -s 100 -p 30 -n 250
```

**Registration of the Gaussian process model to each surface of the database**
```
shapeModelToSurfaceRegistration -model gpmodel.h5 -surface 001-surface-aligned.vtk -output 001-surface-gpaligned.vtk
shapeModelToSurfaceRegistration -model gpmodel.h5 -surface 002-surface-aligned.vtk -output 001-surface-gpaligned.vtk

shapeModelToSurfaceRegistration -model gpmodel.h5 -surface 020-surface-aligned.vtk -output 001-surface-gpaligned.vtk
```

**Build statistical shape model of the liver, the file sliver07-gpaligned.txt contains a list of filenames for alignment meshes with GP model.**
```
statismo-build-shape-model -p GPA -l sliver07-gpaligned.txt -o pcamodel.h5
```

**Run cross validation test**
```
crossValidationTest -list sliver07-gpaligned.txt  -report report-cross-validation.csv 
```