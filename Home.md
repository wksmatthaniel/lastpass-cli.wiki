Welcome to the lastpass-cli wiki!

# Installation

FYI: These instructions are not yet totally complete, so proceed with caution. 

## Download Files
### Debian Linux/Google Cloud Shell (Maybe even MacOS, haven't tested yet)
#### Install Complier Dependencies
` sudo apt-get install linux-headers-generic build-essential git dkms`
#### Clone repository to a local folder (assuming home folder for this example):
`git clone https://github.com/wksmatthaniel/lastpass-cli`
#### Navigate to folder:
`cd lastpass-cli`
#### Compile Source:
`make`
#### Install:
`sudo make install`

