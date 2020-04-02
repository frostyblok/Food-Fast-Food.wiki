When having to work with Subdomains, it is easy to use services like Puma-dev: Puma-dev is the emotional successor to the pow. It provides a quick and easy way to manage apps in development on macOS and Linux.

# **Installation**
***

Follow the following steps to get puma-dev up and running

The first step is to update brew
*  `brew update`

***
The install puma using the command below

* ``brew install puma/puma/puma-dev``
***
Run this command to setup puma on your machine (For macOS)

``sudo puma-dev -setup``
***
Run the command below start up the puma services

``puma-dev -install``
***

# Starting up the application locally with Puma-dev
***

`cd` into the application directory (the Major app), and run the following command
***

Create the major app on puma-dev using
* `puma-dev link -n major .`
***

Restart the service and tail the development log
* `pkill -USR1 puma-dev && puma-dev -install && tail -f log/development.log`
***
That's it! Visit [major.test](major.text) to open up the application.
***


This guide is specifically for macOS users, for more information about installation on a different operating system, visit [Puma-dev](https://github.com/puma/puma-dev)
