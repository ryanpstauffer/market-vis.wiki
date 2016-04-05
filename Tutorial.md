## Getting the Prototype Working

### Dependencies
* Python 2.7
* Pandas
* NumPy
* Mayavi 4.4.0
* (MoviePy for animated GIF creation; not necessary for the Mayavi visualization)

Mayavi does not support Python 3+ yet.  Some users have reported issues getting VTK up and running 

### Test Conditions
I currently run OS X El Capitan (10.11.3).
I use an Anaconda Python 2.7 environment.

Some users have reported issues getting the Python VTK module working on OS X.  Following the below steps should solve this problem.

1. Create a new, minimal anaconda environment:
   `$ conda create -n py27_test python=2.7 anaconda`

This is what the new environment contains:
- anaconda=custom=py27_0
- openssl=1.0.2g=0
- pip=8.1.1=py27_1
- python=2.7.11=0
- readline=6.2=2
- setuptools=20.3=py27_0
- sqlite=3.9.2=0
- tk=8.5.18=0
- wheel=0.29.0=py27_0
- zlib=1.2.8=0 

2. We then install the other dependencies:
   `conda install pandas`

This will get conda to install the following:

    `mkl:             11.3.1-0          
    numpy:           1.11.0-py27_0     
    pandas:          0.18.0-np111py27_0
    python-dateutil: 2.5.2-py27_0      
    pytz:            2016.3-py27_0     
    six:             1.10.0-py27_0`  

   `conda install may've`

The following NEW packages will be INSTALLED:

    `apptools:   4.2.1-py27_0    
    configobj:  5.0.6-py27_0    
    envisage:   4.4.0-py27_1    
    freetype:   2.5.5-0         
    libpng:     1.6.17-0        
    mayavi:     4.4.0-np19py27_0
    pyface:     4.4.0-py27_0    
    pyqt:       4.11.4-py27_1   
    python.app: 1.2-py27_4      
    qt:         4.8.7-1         
    sip:        4.16.9-py27_0   
    traits:     4.4.0-py27_0    
    traitsui:   4.4.0-py27_0    
    vtk:        5.10.1-py27_0   

The following packages will be DOWNGRADED:

    numpy:      1.11.0-py27_0 --> 1.9.3-py27_1`

Unfortunately, the downgrade of numpy triggers the falling error upon runtime:

`Traceback (most recent call last):
  File "main.py", line 14, in <module>
    import pandas as pd
  File "/Users/Ryan/anaconda3/envs/py27_test/lib/python2.7/site-packages/pandas/__init__.py", line 25, in <module>
    from pandas import hashtable, tslib, lib
  File "pandas/src/numpy.pxd", line 157, in init pandas.hashtable (pandas/hashtable.c:38509)
ValueError: numpy.dtype has the wrong size, try recompiling`

So we re-update numpy to  'numpy: 1.9.3-py27_1 --> 1.11.0-py27_0'
   `condo update numpy`

Finally, install MoviePy (which is not indexed under the Anaconda distort, so we use pip)

`pip install moviepy`
 

2. Clone the repository
   `git clone https://github.com/ryanpstauffer/market-vis.git`

3. Run main.py
`python main.py`

The tickers for the S&P 500 will print across the screen as their data is downloaded via the Google Finance API
Once data is pulled, a Mayavi scene will launch showing a 3-D visualization of the market data.

Below is a listing of my final test environment:
- anaconda=custom=py27_0
- apptools=4.2.1=py27_0
- configobj=5.0.6=py27_0
- envisage=4.4.0=py27_1
- freetype=2.5.5=0
- libpng=1.6.17=0
- mayavi=4.4.0=np19py27_0
- mkl=11.3.1=0
- numpy=1.11.0=py27_0
- openssl=1.0.2g=0
- pandas=0.18.0=np111py27_0
- pip=8.1.1=py27_1
- pyface=4.4.0=py27_0
- pyqt=4.11.4=py27_1
- python=2.7.11=0
- python-dateutil=2.5.2=py27_0
- python.app=1.2=py27_4
- pytz=2016.3=py27_0
- qt=4.8.7=1
- readline=6.2=2
- setuptools=20.3=py27_0
- sip=4.16.9=py27_0
- six=1.10.0=py27_0
- sqlite=3.9.2=0
- tk=8.5.18=0
- traits=4.4.0=py27_0
- traitsui=4.4.0=py27_0
- vtk=5.10.1=py27_0
- wheel=0.29.0=py27_0
- zlib=1.2.8=0
- pip:
  - decorator==4.0.9
  - imageio==1.5
  - moviepy==0.2.2.11
  - tqdm==3.8.0

