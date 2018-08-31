Welcome to the numpy-posit wiki!

## Installation
```bash
pip install Cython
git clone https://github.com/xman/numpy-posit.git

cd numpy-posit
git submodule init numpy/core/src/npymath/softposit
git submodule update
python setup.py build -j8
python setup.py build -j8
python setup.py install
```