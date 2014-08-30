# phpSysInfo documentation

## Installation

* [Download lastest release](https://github.com/phpsysinfo/phpsysinfo/releases)
* or track stable branch with git: `git -b stable clone git@github.com:rk4an/phpsysinfo.git`
* or track master (unstable) branch with git: `git git@github.com:rk4an/phpsysinfo.git`

* Copy phpsysinfo.ini.new to phpsysinfo.ini
* Open the page in a web browser!

## Docker

* sudo docker build -t phpsysinfo github.com/phpsysinfo/phpsysinfo
* sudo docker run -i -p 8080:80 -t phpsysinfo
***!!!or!!!***
* sudo docker run -d -p 8080:80 -t phpsysinfo
* [http://localhost:8080/phpsysinfo/](http://localhost:8080/phpsysinfo/)

## Build

* stable [![Build Status](https://secure.travis-ci.org/phpsysinfo/phpsysinfo.png?branch=stable)](https://travis-ci.org/phpsysinfo/phpsysinfo)
* master [![Build Status](https://secure.travis-ci.org/phpsysinfo/phpsysinfo.png?branch=master)](https://travis-ci.org/phpsysinfo/phpsysinfo)