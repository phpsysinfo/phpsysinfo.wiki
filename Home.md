# phpSysInfo documentation

## Installation

* [Download latest release](https://github.com/phpsysinfo/phpsysinfo/releases)
* or track stable branch with git: 
`git clone -b stable https://github.com/phpsysinfo/phpsysinfo.git` or `git clone -b stable git@github.com:phpsysinfo/phpsysinfo.git`
* or track main (unstable) branch with git: `git clone https://github.com/phpsysinfo/phpsysinfo.git` or `git clone git@github.com:phpsysinfo/phpsysinfo.git`

* Copy phpsysinfo.ini.new to phpsysinfo.ini
* Open the page in a web browser!

## Docker

* `sudo docker build -t phpsysinfo github.com/phpsysinfo/phpsysinfo#main`
* `sudo docker run -i -p 8080:80 -t phpsysinfo`
* go to [http://localhost:8080/phpsysinfo/](http://localhost:8080/phpsysinfo/)

## Build

* stable [![Build Status](https://secure.travis-ci.org/phpsysinfo/phpsysinfo.png?branch=stable)](https://travis-ci.org/phpsysinfo/phpsysinfo)
![example workflow](https://github.com/phpsysinfo/phpsysinfo/actions/workflows/phplint.yml>/badge.svg)

[![example workflow](https://github.com/github/docs/actions/workflows/main.yml/badge.svg)]
* main [![Build Status](https://secure.travis-ci.org/phpsysinfo/phpsysinfo.png?branch=main)](https://travis-ci.org/phpsysinfo/phpsysinfo)