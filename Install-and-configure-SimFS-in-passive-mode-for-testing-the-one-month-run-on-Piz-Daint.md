
# Installing SimFS

1) SSH to Piz Daint

2) Install LUA
```
mkdir <dir where you want to install SimFS -- better NOT in $SCRATCH>
cd <dir where you want to install SimFS> 
wget https://www.lua.org/ftp/lua-5.3.4.tar.gz
tar -xvf lua-5.3.4.tar.gz
cd lua-5.3.4
make linux
export LUA_PATH=$(pwd)
cd ..
```

3) Clone this repo (ask Salvo to give you access rights)
```
git clone https://github.com/SalvatoreDiGirolamo/SimFS -b testing
cd SimFS
```

4) Configure SimFS
```
cat PATHS.in.daint | sed -e "s%__SDAVI_DIR__%$(pwd)/%" > PATHS.in
```

4) Compile DV and DVLib
```
./build_dv.sh
./build_dvlib_x86.sh --netcdf /opt/cray/pe/netcdf/4.4.1.1.3/generic
echo "PATH=\$PATH:$(pwd)/build/" >> ~/.bashrc
```

# Virtualizing COSMO 2km

1) Clone Salvo's cosmo-pompa (small change to run script in 04_lm_f -- needs PR)
```
cd <dir where you want cosmo -- probably somewhere in $SCRATCH>
git clone https://github.com/SalvatoreDiGirolamo/cosmo-pompa -b crclim
```

2) Generate files. The way I usually do it is:
```
cd cosmo-pompa/cosmo/test/climate/crClim2km_DVL/
./run_daint.sh 
#wait that the script submit all the jobs -- there may be errors when launching the analysis tools

#stop the all jobs
scancel $USER
```
but probably there is a better way.




### Processing Logs




