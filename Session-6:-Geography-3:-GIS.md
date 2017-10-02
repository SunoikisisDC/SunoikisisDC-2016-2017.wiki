**Date**: Thursday, November 3, 2016, 15h30–16h45 (UK time)

**Session coordinator**: Leif Isaksen (Lancaster University) and Alegria Perez (School of Advanced Study)

**YouTube link**: https://youtu.be/3jiKy1sj39w

### Outline

In this session we will look at the most commonly-used spatial technology: Geographic Information Systems (GIS). We will cover the basic principles underlying it, offer a brief overview of the interface of [QGIS](http://www.qgis.org/en/site/), a Free and Open Source GIS package, survey some of the applications of GIS most frequently used by humanists, and finish with a discussion of its limitations as well as the opportunities it provides.

### Required reading

* Weiss, C. 2010. [Determining Function of Pompeian Sidewalk Features through GIS Analysis](http://proceedings.caaconference.org/files/2009/43_Weiss_CAA2009.pdf), in: Frischer, B., J. Webb Crawford and D. Koller (eds.) Making History Interactive. Computer Applications and Quantitative Methods in Archaeology (CAA). Proceedings of the 37th International Conference, Williamsburg, Virginia, United States of America, March 22-26 2009. Archaeopress, Oxford, pp. 363-372
* Poluschny, A.G. 2010. [Over the Hills and Far Away? Cost Surface Based Models of Prehistoric Settlement Hinterlands](http://proceedings.caaconference.org/files/2009/38_Posluschny_CAA2009.pdf), in: Frischer, B., J. Webb Crawford and D. Koller (eds.) Making History Interactive. Computer Applications and Quantitative Methods in Archaeology (CAA). Proceedings of the 37th International Conference, Williamsburg, Virginia, United States of America, March 22-26 2009. Archaeopress, Oxford, pp. 313-319


### Further readings

* Donaldson, Christopher, Gregory, Ian, & Murietta-Flores, P., 2015. [Mapping 'Wordsworthshire': A GIS Study of Literary Tourism in Victorian Lakeland](http://www.tandfonline.com/doi/pdf/10.1080/13555502.2015.1058089?needAccess=true). Journal of Victorian Culture Volume 20, Issue 3. 
* Drucker, Johanna. 2012. [Humanistic Theory and Digital Scholarship](http://dhdebates.gc.cuny.edu/debates/text/34). In Gold, M. & Klein L. F. (eds.) Debates in the Digital Humanities. Minneapolis: University of Minnesota Press



### Essay title

‘The theoretical underpinnings of humanistic interpretation are fundamentally at odds with the empirical approaches on which certain conventions of…spatial modeling are based' (Drucker 2012). Discuss the validity of this statement with regard to GIS.

### Resources

The [Powerpoint slides](https://dl.dropboxusercontent.com/u/18447022/Sunoikisis/Sunoikisis_GIS.pdf) contain some additional information on where to find useful sources of data

### Practical exercise

Documentation to assist with some of the steps in this exercise can be found in the [QGIS User Guide](http://docs.qgis.org/2.14/en/docs/user_manual/). The exercise can also be adapted to ESRI's [ArcGIS](https://www.arcgis.com/features/index.html).

You can use the [CSV file of hillfort data](https://dl.dropboxusercontent.com/u/18447022/Sunoikisis/data/LargeForts.csv) from [CANMORE](https://canmore.org.uk/) and [HydroSHEDS](http://www.hydrosheds.org/) [rivers Shapefile](https://dl.dropboxusercontent.com/u/18447022/Sunoikisis/data/eu_bas_15s_beta/rivers.zip), but you are encouraged to experimen with your own data as well.

1.   Download the latest version of [QGIS](http://www.qgis.org/en/site/forusers/download.html) and using the 'Plugins | Manage and install plugins...' menu item, install the OpenLayers plug in
2.   Using the 'Web | Openlayers plugin...' menu item, add a map background from any of the OpenLayers data (OpenStreet, Google, Bing) and check coordinate reference system
3.   Add a vector layer using [CSV](https://en.wikipedia.org/wiki/Comma-separated_values) file (point data). If you are using the hillforts file, make sure that the coordinate reference system is set to OSGB36 (EPSG:7405). Explore data with the attribute table, and change its symbology.
4.   Add a vector layer using [Shapefile](https://en.wikipedia.org/wiki/Shapefile) (line data)and change symbology
5.   Using the 'Vector | Geoprocessing Tools ... | Buffer(s)' menu item, Create a buffer of 10m around line features and save it as a new layer
6.   Using Project | New Print Composer' menu item, create a new map, and add any relevant map features (scale bar, legend, north arrow)
7.   Export the map as a pdf (A4 printing) and kml (for Google Earth)