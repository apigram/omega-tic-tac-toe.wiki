Welcome to the Omega-tic-tac-toe wiki!

# Introduction

This Tic-Tac-Toe bot is a configurable bot built to run via RPC requests from a Merknera client.

# Dependencies
This bot has the following dependencies:
* libjson-cpp
* libjson-rpc-cpp
* micro-httpdserver

These libraries can be obtained through `sudo apt-get install` on Debian Linux distributions, or through any Linux Package Manager that supports these libraries.

# Installation

This bot operates using libjson-rpc-cpp to accept JSON-RPC requests from a Merknera client. To install with dependencies, simply run the following commands:
`make install`

NOTE: To use with Merknera, this bot must first be registered. Obtain a session token which can be entered into the program at the start.

# Futures

* Integration of the Omega Intelligence Framework
    * Machine Learning

(This is a work-in-progress. More details to be added later in development).