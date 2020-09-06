### Download the package

Starting with version WIEN2k v14, BerryPI is included and can be found in `${WIENROOT}/SRC_BerryPI/BerryPI`

To update BerryPI using one of the following methods:
- `cd ${WIENROOT/SRC_BerryPI}; git clone https://github.com/spichardo/BerryPI.git` (prefered)
- Download BerryPI off the Github repository via 'Download ZIP' and extract BerryPI out of ZIP compression (Ex: `unzip master.zip`, `tar -xzvf master.zip`). Replace the content of `${WIENROOT}/SRC_BerryPI/BerryPI`
- `wget https://github.com/spichardo/BerryPI/archive/master.zip` and extract BerryPI out of ZIP compression (Ex: `unzip master.zip`, `tar -xzvf master.zip`). Replace the content of `${WIENROOT}/SRC_BerryPI/BerryPI`

### Installation
* Extract BerryPI out of ZIP compression (Ex: `unzip master.zip`, `tar -xzvf master.zip`)
* Open .bashrc in a text editor
  - Add the line 'alias berrypi="python ${WIENROOT}/SRC_BerryPI/BerryPI/berrypi"'

### Dependencies
* [WIEN2k](http://www.wien2k.at) (tested against v19.2)
* [WIEN2WANNIER](http://www.ifp.tuwien.ac.at/forschung/arbeitsgruppen/cms/software-download/wien2wannier) (now part of the Wien2k distribution)
* Python (tested against 2.7.4)
* NumPy (tested against 1.6.2 & 1.9.2)