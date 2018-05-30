
# Installing

1) SSH to Piz Daint

2) Clone this repo (ask Salvo to give you access rights)
```
cd <dir where you want to install SimFS>
git clone https://github.com/SalvatoreDiGirolamo/SimFS -b testing
cd SimFS
```

3) Configure SimFS
```
cat PATHS.in.daint | sed -e "s%__SDAVI_DIR__%$(pwd)/%" > PATHS.in
```

4) Compile DV and DVLib
```
./build_dv.sh
```

Open PATHS.in and set SDAVI_DIR (line 43) to the current directory



# Running SimFS

## Passive Mode

### Plotting Data

## Active Mode


