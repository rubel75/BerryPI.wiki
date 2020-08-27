### Download the package

Download BerryPI using one of the following methods
- Download BerryPI off the Github repository via 'Download ZIP'
- `wget https://github.com/spichardo/BerryPI/archive/master.zip`
- `cd ${WIENROOT}; git clone https://github.com/spichardo/BerryPI.git`

### Automated Installation
* Extract BerryPI out of ZIP compression (Ex: `unzip master.zip`, `tar -xzvf master.zip`)
* Open BerryPI/config.py in a text editor
  - Change DEFAULT_BIN_PATH to your BerryPI root directory (Ex: DEFAULT_BIN_PATH='/path/to/BerryPI')
  - Change DEFAULT_PYTHON_PATH to your Python 2.7 root directory (Ex: DEFAULT_PYTHON_PATH='/path/to/your/python2.7')
* Open .bashrc in a text editor
  - Add the line 'export BERRYPI_PATH= *Insert the same path you used in config.py for DEFAULT_BIN_PATH*'
  - Add the line 'export BERRYPI_PYTHON= *Insert the same path you used in config.py for DEFAULT_PYTHON_PATH*'
  - Add the line 'alias berrypi="${BERRYPI_PYTHON} ${BERRYPI_PATH}/berrypi"'

### Dependencies
* [WIEN2k](http://www.wien2k.at) (tested against v19.2)
* [WIEN2WANNIER](http://www.ifp.tuwien.ac.at/forschung/arbeitsgruppen/cms/software-download/wien2wannier) (now part of the Wien2k distribution)
* Python (tested against 2.7.4)
* NumPy (tested against 1.6.2 & 1.9.2)