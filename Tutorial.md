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
1. Create a new clean anaconda environment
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




Some users have reported issues getting the Python VTK module working on OS X