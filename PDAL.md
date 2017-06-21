# Pre-processing

Before working with the point cloud data we wanted to

1) Merge tiles for each watershed

2) Remove outliers

3) Convert units to metric


## Merge

Merging the Bronx Wash tiles

```
docker run -v ${PWD}:/data pdal/pdal:1.5 pdal merge /data/14S13E01_LDRY08.las /data/14S14E06_LDRY08.las /data/bronx_ldry08.las
```

```
docker run -v ${PWD}:/data pdal/pdal:1.5 pdal merge /data/14S13E01_LDRY15.las /data/14S14E06_LDRY15.las /data/bronx_ldry15.las
```


Merging the High School Wash tiles

```
docker run -v ${PWD}:/data pdal/pdal:1.5 pdal merge /data/14S14E05_LDRY15.las /data/14S14E06_LDRY15.las /data/14S14E07_LDRY15.las /data/14S14E08_LDRY15.las /data/14S14E09_LDRY15.las /data/14S14E17_LDRY15.las /data/14S14E18_LDRY15.las /data/high_school_ldry15.las
```

Alternately, I can use a `pipeline` with `*.json`

```
docker run -v ${PWD}:/data pdal/pdal:1.5 pdal pipeline /data/merge_hsw_y15.json
```

merge_hsw_y15.json:

```
{
  "pipeline": [
    "/data/14S14E05_LDRY15.las",
    "/data/14S14E06_LDRY15.las",
    "/data/14S14E07_LDRY15.las",
    "/data/14S14E08_LDRY15.las",
    "/data/14S14E09_LDRY15.las",
    "/data/14S14E17_LDRY15.las",
    "/data/14S14E18_LDRY15.las",
    {
      "type":"filters.merge"
    },
    "/data/high_school_wash_ldry15.las"
   ]
}
```

## Outlier removal

I used PDAL to remove the outliers

```
docker run -v ${PWD}:/data pdal/pdal:1.5 pdal pipeline /data/outlier_hsw_y15.json
```

outlier_hsw_y15.json:

```
{
  "pipeline":[
    "/data/high_school_wash_ldry15.las",
    {
      "type":"filters.outlier",
      "method":"statistical",
      "mean_k":12,
      "multiplier":2.2
    },
    "/data/high_school_wash_ldry15_filt.las"
  ]
}

```

## Conversion

Reprojecting the data into metric...

The data are in units of International Feet, projection is Arizona Central State Plane.

### DEM creation

First,  I stripped out the LAS ground classified points "class = 2" using libLAS `las2las`:

```
las2las -i high_school_wash_ldry15.las -o high_school_wash_ldry15_ground.las --keep-classes 2
```

Next, I produced a series of DEMs using PDAL's [writer.gdal](https://www.pdal.io/stages/writers.gdal.html) pipeline.

```
docker run -v ${PWD}:/data pdal/pdal:1.5 pdal pipeline /data/gdal_ground.json
```

gdal_ground.json

```

```

### DSM Creation

Following a similar procedure as the DEM generation I created digital surface models, this time using the full (filtered) cloud.

```
docker run -v ${PWD}:/data pdal/pdal:1.5 pdal pipeline /data/gdal_dsm.json
```

gdal_dsm.json

```

```
