Welcome to the Particle Rate Plotter wiki!

##Prerequisites
This guide assumes you are running a **GridPP CernVM**. This is a <a href='https://www.scientificlinux.org/' target='_blank'>Scientific Linux 6</a> Virtual Machine provided by <a href='http://cern.ch' target='_blank'>CERN</a> contextualised for use with GridPP computing resources. You'll also need to run the following commands in order to add a few bits of software we'll need:

```bash
[gridpp@localhost ~]$ cd ~
[gridpp@localhost ~]$ sudo pip install --upgrade pip
[gridpp@localhost ~]$ sudo pip install nose2
[gridpp@localhost ~]$ sudo yum install eog.x86_64 dvipng.x86_64
```

##Getting the code
```bash
[gridpp@localhost ~]$ git clone https://github.com/CERNatschool/particle-rate-plotter.git
[gridpp@localhost ~]$ cd particle-rate-plotter
[gridpp@localhost particle-rate-plotter]$ 
```

##The test data sets

##The unit tests
```bash
[gridpp@localhost particle-rate-plotter]$ nose2
....
----------------------------------------------------------------------
Ran 4 tests in 0.887s

OK
```

##Processing the frames
For the MX-10 data set (chip ID B06-W0212):
```bash
[gridpp@localhost particle-rate-plotter]$ mkdir ../tmp-mx10/
[gridpp@localhost particle-rate-plotter]$ python process-frames.py ./testdata/B06-W0212/2014-04-02-150255/ ../tmp-mx10/
*
*======================================*
* CERN@school - local frame processing *
*======================================*
*
* Input path          : 'testdata/B06-W0212/2014-04-02-150255/'
* Output path         : '../tmp-mx10/'
*
```

##Plotting the cluster frequency
```bash
[gridpp@localhost particle-rate-plotter]$ python estimate-rate.py ../tmp-mx10/ ../tmp-mx10/
*
*=================================*
* CERN@school - estimate the rate *
*=================================*
*
* Input path          : '../tmp-mx10/'
* Output path         : '../tmp-mx10/'
*
* Plotting complete.
* View your results by opening '../tmp-mx10/frameplots/index.html' in a web browser, e.g.
* $ firefox ../tmp-mx10/frameplots/index.html &
```

##Plotting the time profile
First convert the data set into a binary file of the frame start times, acquisition times, and number of hit pixels in the frame with the following command:
```bash
[gridpp@localhost particle-rate-plotter]$ python get-pixel-rate-binary.py testdata/B06-0212/2014-04-02-150255/ ../tmp-mx10/
*
*==================================================*
* CERN@school - Getting the pixel rate binary file *
*==================================================*
* Conversion complete.
* A binary file of start time, acquisition time and the
* number of hit pixels can be found in:
* '../tmp-mx10/B06-W0212_2014-04-02-140255.bin'
```
Then make a plot of the hit pixels per second with the following command:
```bash
[gridpp@localhost particle-rate-plotter]$ python profile-data-by-day.py ../tmp-mx10/B06-W0212_2014-04-02-140255.bin ../tmp-mx10/ 2014-04-02-UTC -1 0
[...output...]
* Profile plots made for Wed Apr  2 00:00:00 2014.
* These can be viewed with the following command:
* $ firefox ../tmp-mx10/2014-04-02-UTC/pixel-profile.html &
```