# Example of splitmerge use

## Import splitmerge
`import splitmerge_00_02_04 as sm`

## Create a splitmerge-class instance
### Using only centroids (splitmerge supposes clusters have same count)
`merger = sm.splitmerge(centroids=centroids)`

### Using centroids and cluster volumes
`merger = sm.splitmerge(centroids=centroids, volumes=volumes)`

### Using centroids cluster volumes and cluster radii
`merger = sm.splitmerge(centroids=centroids, volumes=volumes, radii=radii)`

## Statistics of the step-wise cluster merging
`ms = merger.measure_steps()`
`print(ms)`

## To get map between initial (source) and merged clusters
`cluster_map = merger.get_label_map(37)`
`print(cluster_map)`

## To research cluster distances customly  
`centr_dist = merger.get_centroid_distances()`
`print(centr_dist)`
