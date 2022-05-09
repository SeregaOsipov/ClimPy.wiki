# Steps to setup LBLRTM and simulated TOA radiances for TOMS
## Setup LNFL
1. Go to the LNFL run dir: /work/mm0062/b302074/workspace/fortran/AER-RC/lnfl/run_toms_ash
2. Setup TAPE5: TODO: correct wls range, TODO: turn on/off molecules
3. run lnfl. The log MUST say "LINFIL COMPLETE". Otherwise, you forgot to include something (like extra broadening parameters)
3. TAPE3 is output, that you will use later with LBLRTM

## Setup LBLRTM
1. Go to the run dir: /work/mm0062/b302074/workspace/fortran/AER-RC/LBLRTM/run_toms_ash
2. Link TAPE3 from lnfl
3. Edit TAPE5 FOR LBLRTM (LNFL also uses TAPE5, but these files are different)
4. run lblrtm



