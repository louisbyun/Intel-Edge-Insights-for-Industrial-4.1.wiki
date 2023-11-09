Login as the root user (use the su - or sudo -i command):
`sudo -i`

Cd into /var/lib/apt/lists:

`cd /var/lib/apt/lists/`

Remove all files using the rm:

`rm -rfv *`

Then run the following as you removed all the content of /var/lib/apt/lists directory to to download package information from all configured APT sources (apt clean to clears out the local repository of retrieved package files):

`apt clean && apt update`

Finally apply upgrades:

`apt upgrade`

Reboot the Debian/Ubuntu Linux when critical updates including a new kernel installed by the apt:

`reboot`

`sudo apt-get update -o Acquire::CompressionTypes::Order::=gz`


*****************************************************************

`sudo cp -r /var/lib/apt/lists/ /var/lib/apt/listscopy`

Remove apt list

`sudo rm -rf /var/lib/apt/lists/*`

`sudo apt update`
