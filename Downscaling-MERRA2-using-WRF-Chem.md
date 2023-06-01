Below are the steps to downscale MERRA2 and prescribe dynamical and chemical IC and BC that I use on Levante. While the approach is general, the exact details are specific to the supercomputer infrastructure. 

# AREAD (AQABA v2 ) campaign case

download and process MERRA2 data

```
cd /work/mm0062/b302074/Data/NASA/MERRA2/
./download_merra2.sh 2020-12-15 380 &> log.merra2_download.2017  # NCEC 2017
```

Unnetcdf (into intermediate WPS format)

`python -u ${CLIMPY}/climpy/wrf/WPS_netcdf_ungrib/wps_unnetcdf_merra2.py --start_date=2022-10-25 --end_date=2023-01-01 >& log.unnetcdf_aread`

```
run metgrid
run real
```

Impose chemical IC & BC

```
gogomamba
year=2022
data_dir=/work/mm0062/b302074/Data/AirQuality/AREAD/IC_BC/

python -u ${MERRA2BC}/merra2wrf.py --hourly_interval=3 --do_IC --do_BC --zero_out_first --wrf_dir=${data_dir} --wrf_met_dir=${data_dir}/met_em/ --wrf_met_files=met_em.d01.${year}-* >& log.emac2wrf
```

prescribe CH4 to IC & BC
```
data_dir=/work/mm0062/b302074/Data/AirQuality/AREAD/IC_BC/
python -u ${CLIMATE_MODELLING}/Papers/AQABA/IC_BC/adjust_wrf_chem_IC_BC.py --wrf_dir=${data_dir} --do_IC --do_BC>& log.adjust_wrf_chem_IC_BC
```