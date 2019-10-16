GenePiper is a stand alone R shiny application which based on a virtual environment. 

### Software requirements:
* [VirtualBox](https://www.virtualbox.org)
* [Vagrant](https://www.vagrantup.com)


### Installation:
1. Download the [Vagrantfile](https://github.com/raytonghk/genepiper/blob/master/Vagrantfile) (press ALT + click "Raw" at top right corner)
2. Create a working directory and copy the `Vagrantfile` to it.
3. If `Vagrantfile` contains any extension, e.g. `.txt`, remove it.
4. Run `vagrant up` on the working directory in terminal (Linux / Mac) or command prompt (Windows).
5. After installation, using any web browser to host machine `http://localhost:4002`.

Installation involves building virtual environment, installing operation system (Linux), essential tools and packages, R Shiny server setup and configuration of environment. It may take over 30 minutes.