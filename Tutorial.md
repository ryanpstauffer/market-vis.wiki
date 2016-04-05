## Getting the Prototype Working

### Dependencies
* Python 2.7
* Pandas
* NumPy
* Mayavi 4.4.0
* (MoviePy for animated GIF creation; not necessary for the Mayavi visualization)

Mayavi does not support Python 3+ yet.  Some users have reported issues getting VTK up and running 

### Test Conditions

I'm currently running OS X El Capitan (10.11.3).

For the Python install, I use an Anaconda Python 2.7 environment. 

Instructions for clean Python 2.7 install to Market-vis functionality:
1. From a clean install of a minimal anaconda environment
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
   'conda install pandas'

This will get conda to install the following:

    mkl:             11.3.1-0          
    numpy:           1.11.0-py27_0     
    pandas:          0.18.0-np111py27_0
    python-dateutil: 2.5.2-py27_0      
    pytz:            2016.3-py27_0     
    six:             1.10.0-py27_0    

   'conda install mayavi'

The following NEW packages will be INSTALLED:

    apptools:   4.2.1-py27_0    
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

    numpy:      1.11.0-py27_0 --> 1.9.3-py27_1   

Unfortunately, this downgrade of bumpy triggers the falling error upon runtime:

'Traceback (most recent call last):
  File "main.py", line 14, in <module>
    import pandas as pd
  File "/Users/Ryan/anaconda3/envs/py27_test/lib/python2.7/site-packages/pandas/__init__.py", line 25, in <module>
    from pandas import hashtable, tslib, lib
  File "pandas/src/numpy.pxd", line 157, in init pandas.hashtable (pandas/hashtable.c:38509)
ValueError: numpy.dtype has the wrong size, try recompiling'

So we re-update numpy to  'numpy: 1.9.3-py27_1 --> 1.11.0-py27_0'
   'condo update numpy'


2. Clone the repository
   `git clone https://github.com/ryanpstauffer/market-vis.git`

3. 


Some users have reported issues getting the Python VTK module working on OS X