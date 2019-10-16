### Can I do this easier?

The principal of GenePiper is simple - **Make our life easier**.

NGS data mining involves many packages, many tools, many commands and many data formats. We need to switch between different data format, transform different data table with different tools to fit the data into different command which provides different analytical test. The routine data transformation works occupy more than half of the working time. 

GenePiper is designed to get rid of the routine data transformation. The data was imported once and saved. GenePiper will take care all the process between raw data to the result of different analysis. User can easily subset their data and save for the future use or user can subset data ad hoc for each analysis. 

GUI of GenePiper was based on R Shiny package which seamlessly connect the interactive interface to the data analysis process. GenePiper provides different parameters for user to fine tune the analysis and test different grouping setting.

### xxxx:error exit status 1?

NGS data mining involves many packages and tools. Installation of packages and tools sometimes causes more trouble than using them. New package may conflict with the existing one. Installation fails because missing library. Package versioning is not compatible.

To address the above problem, GenePiper was built on a clean virtual environment via VirtualBox. The isolated environment provides consistency during installation. With Vagrant, installation of GenePiper becomes easier. Building virtual environment, installation of library and packages and environment configuration will be done with only one command.


