Below is a very short and basic description of how we downscale the global EMAC model using WRF-Chem at MPIC.

There are two steps: meteorological & chemical.
## 1. Build the wrfinput & wrfbdy
Use wps_unnetcdf_emac.py (similar to ungrib.exe) to extract EMAC output into the intermediate format. Next, run WPS normally using provided METGRID.TBL. I.e., run metgrid.exe, real.exe and so on.
## 2. Prescribe chemical IC & BC
Preprocess using emac_pp.py, if the first time step at 03:00. 

Configure and run emac2wrf_main.py (from Merra2BC project) to prescribe IC \& BC conditions. The mapping depends on the chem_opt choice. Current implementation support chem_opt 100 (106 and 108 should work). It is relatively easy to adopt the script for your chem_opt (see emac2wrf_config.py).
3. Aux \& Hints.
### List of variables mapped from EMAC to WRF
Meteorological variables are prescribed via _FIELD_MAP_EMAC_2_WRF in wps_unnetcdf_utils.py
Chemical variables are provided by get_emac2wrf_mapping() in emac2wrf_config.py

Save EMAC output daily per file. Drop the first day due to 03:00 hour issue in the file name.

### Example for AQABA 2017 campaign
This example prepares 2017 (and similarly 2050) WRF simulation downscaled from EMAC for the Eastern Mediterranean and the Middle East (EMME) region. The file paths are on Mistral and need to be adjusted for your own setup.

Unnetcdf EMAC output

`gogomammba  # initialize python`

`python -u ${CLIMPY}/climpy/wrf/WPS_netcdf_ungrib/wps_unnetcdf_emac.py --emac_in=/work/mm0062/b302011/script/Osipov/simulations/AQABA/ --out=/work/mm0062/b302074/Data/AirQuality/EMME/IC_BC/2017/unnetcdf/ --emac_sim_label=MIM_STD________ --start_date=2017-06-15 --end_date=2017-10-01 >& log.unnetcdf_emac_2017`

Prep WRF BCs & ICs

```
run metgrid
run real
```

Impose chemical IC & BC

Pre-processing step to deal with the 03:00 hours output instead of 00:00 for the first file.
Remember to edit the dates in the file

```
python -u ${CLIMATE_MODELLING}/Papers/EMME/emac_pp.py
```

```
gogomamba
year=2017
data_dir=/work/mm0062/b302074/Data/AirQuality/EMME/${year}/IC_BC/
python -u ${MERRA2BC}/emac2wrf/emac2wrf_main.py --hourly_interval=3 --do_IC --do_BC --zero_out_first --emac_dir=${data_dir}/emac/ --wrf_dir=${data_dir} --wrf_met_dir=${data_dir}/met_em/ --wrf_met_files=met_em.d01.${year}-* >& log.emac2wrf
```

prescribe CH4 to IC & BC
```
year=2017
data_dir=/work/mm0062/b302074/Data/AirQuality/EMME/${year}/IC_BC/
python -u ${CLIMATE_MODELLING}/Papers/AQABA/IC_BC/adjust_wrf_chem_IC_BC.py --wrf_dir=${data_dir} --do_IC --do_BC >& log.adjust_wrf_chem_IC_BC
```


