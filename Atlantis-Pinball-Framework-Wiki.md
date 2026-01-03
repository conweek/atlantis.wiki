# Atlantis Pinball Framework Wiki
This wiki is intended to provide documentation for the Atlantis Pinball Framework. You will be able to find details on the usage as well as implementation of the Atlantis system.

## Where should I start?
You should start by looking at the Zephyr install guide for your system. Zephyr works best on Linux-based systems (Ubuntu is the most officially supported distribution) in my personal experience however both Windows and MacOS are supported officially. A link to the Zephyr getting started page is located [here](https://docs.zephyrproject.org/latest/develop/getting_started/index.html).

## How does Atlantis work?
Atlantis is implemented as a Zephyr module. This means that even though it is not a part of the official Zephyr repository, it can be cloned from this repository and used as if it was within the official repo. This allows flexibility for Atlantis in development and increases the development speed as we don't have to wait for our pull requests to get accepted in order to push new code for you to use.