### Download the package

Download BerryPI using one of the following methods
- Download BerryPI off the Github repository via 'Download ZIP'
- `wget https://github.com/spichardo/BerryPI/archive/master.zip`
- `cd ${WIENROOT}; git clone https://github.com/spichardo/BerryPI.git`

### Automated Installation
* Extract BerryPI out of ZIP compression (Ex: `unzip master.zip`, `tar -xzvf master.zip`)
* Rename the folder whatever you want and place the folder in any directory you want
* Execute the bash script `init.sh` in the BerryPI folder following all prompts until completion
* Source .bashrc file: `$ source ~/.bashrc`
* Optional checks:
 - verify that in config.py both DEFAULT_BIN_PATH and DEFAULT_PYTHON_PATH are not empty
 - verify that .bashrc has BerryPI related enviroment variables:
    * export BERRYPI_PATH=/path/to/BerryPI
    * export BERRYPI_PYTHON=/path/to/your/python2.7
    * alias berrypi="${BERRYPI_PYTHON} ${BERRYPI_PATH}/berrypi"


### Manual Installation:

* Open config.py in a text editor
  - Change DEFAULT_BIN_PATH to your BerryPI root directory (Ex: DEFAULT_BIN_PATH='~/share/BerryPI/')
  - Change DEFAULT_PYTHON_PATH to your Python 2.7 root directory (Ex: DEFAULT_PYTHON_PATH='/usr/bin/python2.7')

* Open .bashrc in a text editor
  - Add the line 'export BERRYPI_PATH= *Insert the same path you used in config.py for DEFAULT_BIN_PATH*'
  - Add the line 'export BERRYPI_PYTHON= *Insert the same path you used in config.py for DEFAULT_PYTHON_PATH*'
  - Add the line 'alias berrypi="${BERRYPI_PYTHON} ${BERRYPI_PATH}/berrypi"'


### Dependencies
* [WIEN2k](http://www.wien2k.at) (tested against 14.2 Release 15/10/2014)
* [WIEN2WANNIER](http://www.ifp.tuwien.ac.at/forschung/arbeitsgruppen/cms/software-download/wien2wannier) (now part of the Wien2k distribution)
* Python (tested against 2.7.4)
* NumPy (tested against 1.6.2 & 1.9.2)