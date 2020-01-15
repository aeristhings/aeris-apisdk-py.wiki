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

## Test command
This is the most simple command you can run without any configuration

## Configuration command
For nearly all commands, you will need to configure the sdk with information about your Aeris account.
Run the config command and log into the AerPort portal in order to identify your account number and API key.
You must configure the tool with at least one device ID in order to complete the configuration.
~~~
$ aeriscli config
~~~

