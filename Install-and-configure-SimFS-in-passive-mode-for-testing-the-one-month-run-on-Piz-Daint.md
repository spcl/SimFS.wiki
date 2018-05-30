
# Installing

1) SSH to Piz Daint

2) Install LUA
```
mkdir <dir where you want to install SimFS>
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
```

Open PATHS.in and set SDAVI_DIR (line 43) to the current directory



# Running SimFS

## Passive Mode

### Plotting Data

## Active Mode


