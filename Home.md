# aerisapisdk python package wiki

This package is intended to provide both an SDK and CLI for the Aeris connectivity apis.

## Installation

OS environments tested so far: 
* Ubuntu 18 on Windows 10
* Windows 10 cmd shell

Python environments tested so far:
* Python 3.7.5 / pip 19.3.1

Installation / upgrade:
~~~
$ pip install aerisapisdk
$ pip install --upgrade aerisapisdk
~~~


Run:
~~~
$ aeriscli (Runs this way because aericli script gets installed in python/bin or python/scripts directory)
$ python -m aerisapisdk.cli (Run via module command)
~~~

## Usage information
The --help option can be used at any level to get more information about usage

~~~
$ aeriscli --help
Usage: aeriscli [OPTIONS] COMMAND [ARGS]...

Options:
  -v, --verbose             Verbose output
  -cfg, --config-file TEXT  Path to aservices config file.
  --help                    Show this message and exit.

Commands:
  aeradmin    AerAdmin API Services
  aerframe    AerFrame API Services
  aertraffic  AerTraffic API Services
  config      Set up the configuration for using this tool
  ping        Simple ping of the api endpoints
~~~

## Ping command
This is the most simple command you can run without any configuration.

~~~
$ aeriscli ping
Checking all api endpoints ...
Endpoint is alive: https://aeradminapi.aeris.com/AerAdmin_WS_5_0/rest/
Endpoint is alive: https://aertrafficapi.aeris.com/
Endpoint is alive: https://api.aerframe.aeris.com/registration/v2/1/applications
~~~

## Configuration command
For nearly all commands, you will need to configure the sdk with information about your Aeris account.
Run the config command and log into the AerPort portal in order to identify your account number and API key.
You must configure the tool with at least one device ID in order to complete the configuration.
~~~
$ aeriscli config
~~~

## AerAdmin command
Used to interact with the AerAdmin API

~~~
$  aeriscli aeradmin --help
Usage: aeriscli aeradmin [OPTIONS] COMMAND [ARGS]...

  AerAdmin API Services

Options:
  --help  Show this message and exit.

Commands:
  device   AerAdmin get device details
  network  AerAdmin get device network details
~~~

## AerTraffic command
Used to interact with the AerTraffic API

~~~
$  aeriscli aertraffic --help
Usage: aeriscli aertraffic [OPTIONS] COMMAND [ARGS]...

  AerTraffic API Services

Options:
  --help  Show this message and exit.

Commands:
  devicesummaryreport
~~~

