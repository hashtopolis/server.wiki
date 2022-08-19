## Classic Setup

There are two ways to get the source of Hashtopolis: 

- Clone the full repository to the location on the web server where it should run, protect the directories which are outside of `src` and keep the git repository intact.
- Download the bundled version (https://archive.hashtopolis.org/server) which only contains the files which are required to run Hashtopolis (without CI and doc folder), extract it at the desired location.

NOTE: If you don't use one of these ways, updates will not be possible to applied directly. If you're hesitating to download the bundled version, you can bundle it yourself from the repository by navigating into the `ci/` directory and run `./bundle.sh`. With the created zip you then can proceed the same as with the bundle download.

Please check that you have the proper permissions set on files and folders within Hashtopolis' webroot.

After the above is complete navigate to your Hashtopolis URL with your favorite browser and you should automatically be forwarded to the installation procedure.

## Docker Setup

TBD
