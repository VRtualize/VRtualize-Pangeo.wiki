## Database Schema Name: 

**map_data**


## Tables:

**usgs_header_data**

latlongid - int(11) PK

ncols - int(11)

nrows - int(11)

xllcorner - double

yllcorner - double

cellsize - double

NODATA_value - double

byteorder - varchar(45)

elevation_data - longblob

| NCOLS        | NROWS     | XLLCORNER                             | YLLCORNER                             | CELLSIZE | NODATA_VALUE | BYTEORDER | elevation_data | latlongid |
|--------------|-----------|---------------------------------------|---------------------------------------|----------|--------------|-----------|----------------|----|
| # of columns | # of rows | X-coordinate of the lower left corner | Y-coordinate of the lower-left corner |          |              |           |                |    |