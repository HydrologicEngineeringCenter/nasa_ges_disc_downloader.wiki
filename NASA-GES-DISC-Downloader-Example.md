In this example we'll download NASA Global Precipitation Measurement (GPM) data from the NASA GES DISC [site](https://disc.gsfc.nasa.gov/).

To download data from the NASA GES DISC site you will need a NASA Earthdata [account](https://urs.earthdata.nasa.gov/home). You will also need to sign the End User Licensing Agreement for the NASA GESDISC data archive.

Download the **nasa_ges_disc_downoader.exe** artifact. You can get the latest release [here](https://github.com/HydrologicEngineeringCenter/nasa_ges_disc_downloader/releases).

1. Browse to the NASA GES DISC [site](https://disc.gsfc.nasa.gov/). Search for "GPM":
![](https://github.com/HydrologicEngineeringCenter/nasa_ges_disc_downloader/blob/master/images/gpm_data_search.png)

2. Select the GPM IMERG Final Precipitation v.06 30 minute dataset:
![](https://github.com/HydrologicEngineeringCenter/nasa_ges_disc_downloader/blob/master/images/gpm_data_select.png)

3. Select Subset / Get Data:
![](https://github.com/HydrologicEngineeringCenter/nasa_ges_disc_downloader/blob/master/images/gpm_subset_get_data.png)

4. Select a subset of the data. In this case I selected dates for September 2017. I drew a spatial subset polygon over the continental United States. I selected the calibrated precipitation parameter: _precipitationCal_. I selected the _HDF5_ file format.
![](https://github.com/HydrologicEngineeringCenter/nasa_ges_disc_downloader/blob/master/images/gpm_subset.png)

5. Select _Download links list_ to get a text file of links. Save the links list to a local directory. I saved mine to _C:/Temp/gpm_.
![](https://github.com/HydrologicEngineeringCenter/nasa_ges_disc_downloader/blob/master/images/gpm_download_links_list.png)

6. Now use the NASA GES DISC Downloader utility to download links from the list. For this example I put a copy of **nasa_ges_disc_downloader.exe** in _C:/Temp/gpm_.

Program arguments are:<br/>
-l, --path_to_links : text file having list of download links<br/>
-d, --destination : download location of files<br/>
-u, --username : NASA Earthdata username<br/>
-p, --password : NASA Earthdata password<br/>
-n, --threads : amount of threads for download<br/>

An example command:
```bat
nasa_ges_disc_downloader -l=C:/Temp/gpm/subset_GPM_3IMERGHH_06_20191022_174009.txt -d=C:/Temp/gpm -u=majortom -p=rocketman321 -n=10
```
Be sure to use your credentials for username and password. You can execute the command from the command line or create a batch script.

After executing the command, files should start downloading:
![](https://github.com/HydrologicEngineeringCenter/nasa_ges_disc_downloader/blob/master/images/gpm_files_downloaded.png)

Once the files have downloaded, you can read data in to HEC-DSS with [vortex](https://github.com/HydrologicEngineeringCenter/Vortex).







