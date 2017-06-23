# Pre-processing

Before working with the point cloud data we wanted to:

1) Merge the 1<sup>2</sup> mi tiles for each of the two watersheds

   * this was done by hand - but it could be automated, i.e. a script which uses a watershed polygon to select which tiles to merge.

2) Remove outliers

   * Use PDAL to remove outlier points

3) Convert units to metric

   * this step is optional in the pre-processing or post-processing


## Merge

Merging the Bronx Wash tiles, we used a command line interface (CLI) with the PDAL `pipeline` processing option.

PDAL (v1.5) was run in [Docker](https://www.pdal.io/development/docker.html) containers. The `-v ${PWD}:/data` adds the present working directory to the Docker container as a volume called `/data/`, and starting the `pdal/pdal:1.5` [hub.docker.com container](https://hub.docker.com/r/pdal/pdal/), executing the `merge` command with two las files in the `/data/` directory.

```
docker run -v ${PWD}:/data pdal/pdal:1.5 pdal merge /data/14S13E01_LDRY08.las /data/14S14E06_LDRY08.las /data/bronx_ldry08.las
```

```
docker run -v ${PWD}:/data pdal/pdal:1.5 pdal merge /data/14S13E01_LDRY15.las /data/14S14E06_LDRY15.las /data/bronx_ldry15.las
```

Merging the High School Wash tiles:

```
docker run -v ${PWD}:/data pdal/pdal:1.5 pdal merge /data/14S14E05_LDRY15.las /data/14S14E06_LDRY15.las /data/14S14E07_LDRY15.las /data/14S14E08_LDRY15.las /data/14S14E09_LDRY15.las /data/14S14E17_LDRY15.las /data/14S14E18_LDRY15.las /data/high_school_ldry15.las
```

Alternately, we can use a `pipeline` with `*.json`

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

I used PDAL to remove the outliers. Outliers are already classified in the point cloud with classes >7, so I used a flag (`filters.range`) to remove those first.

```
docker run -v ${PWD}:/data pdal/pdal:1.5 pdal pipeline /data/outlier.json
```

outlier.json:

```
{
  "pipeline":[
    "/data/bronx_ldry15.las",
    {
      "type":"filters.outlier",
      "method":"statistical",
      "mean_k":12,
      "multiplier":2.2
    },
    {
      "type":"filters.range",
      "limits":"Classification![7:18]"
    },

    "/data/bronx_ldry15_filt.las"
  ]
}
```

## Conversion

Reprojecting the data into metric...

The data are in units of International Feet, projection is Arizona Central State Plane.

## DEM creation

First,  I stripped out LAS ground classified points "class = 2" using libLAS `las2las` in the CLI:

```
cd /home/tswetnam/Downloads/High_School/

las2las -i high_school_wash_ldry15.las -o high_school_wash_ldry15_ground.las --keep-classes 2
```

Next, I produced a series of DEMs using PDAL's [writer.gdal](https://www.pdal.io/stages/writers.gdal.html) pipeline.

For the final models I used a cell size of `3`, which in the units of data are international feet. The method was an average elevation for the bare earth (ground classified = 2) DEM surface. 

```
docker run -v ${PWD}:/data pdal/pdal:1.5 pdal pipeline /data/gdal_ground.json
```

gdal_ground.json

```
{
    "pipeline":[
    "/data/bronx_ldry08_ground.las",
    {
      "resolution": 3,
      "radius": 4.5,
      "filename":"/data/bronx_azstpln_ift_1ft_dem_08.tif",
      "output_type":"mean",
      "window_size": 60
    }
  ]
}
```

## DTM Creation

Following a similar procedure as the DEM generation I created digital surface models, this time using the full (filtered) cloud.

```
docker run -v ${PWD}:/data pdal/pdal:1.5 pdal pipeline /data/gdal_dtm.json
```

gdal_dtm.json

```
{
    "pipeline":[
        "/data/bronx_ldry15_filt.las",
        {
            "type":"writers.gdal",
            "resolution": 3,
            "filename":"/data/bronx_azstpln_ift_3ft_dtm_y15.tif",
            "output_type":"max"
        }
    ]
}
```
