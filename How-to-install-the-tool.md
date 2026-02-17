The tool is written in Maude, and therefore it is distributed as a collection of Maude files, which you'll have to load into Maude to run it. 

The Maude Formal Environment can be used both on the [official distribution of Maude](http://maude.cs.illinois.edu) (or [at GitHub](https://github.com/maude-lang/Maude)) or on the [Maude++ extended version](https://maude.ucm.es/strategies/maudext/).
The extended version is compiled by R. Rubio ([@ningit](https://github.com/ningit)) from UCM, and extends the official distribution of Maude with the [CETA library](https://github.com/fadoss/ceta) (a library for Combining Equational Tree Automata), which is key for the analysis performed by the sufficient completion checker (SCC). 
The SCC requires the extended version, so we strongly recommend using this extended version if you want to have access to all the functionality of the tools. 
On the official version, CRC and ChC are still fully operational. 

You can get the Maude files of the MFE tool by cloning this repo or from [the releases section](https://github.com/maude-team/MFE/releases/tag/mfe-3.5.1).

## Installation

Download the files (or the zip and uncompress it) to your directory of choice. 
After that, you are ready to [use it](https://github.com/maude-team/MFE/wiki/How-to-use-the-tool).

<!---
The Maude Termination Tool requires the installation of external backend termination tools that follow the rules of the termination competition (the AProVE tool, in its 1.2 pre-release version is available in the Downloads section.

## Termination Back-ends

Automatic termination checks by the MTT will require back-end tools, like CiME, AProVE, MuTerm, etc. If there are not back-end tools configured properly, then a advisory message will be displayed by the MFE whenever a check of termination is requested. In principle, any tool that adheres to the [specification for participants into the annual termination competition](http://termcomp.uibk.ac.at/2011/rules.html).

The interaction with the different termination tools is carried out following ideas already in the MTT (see more details).

## Configuration of Back-end Tools

The information of the available back-end tools is read from the file

`mfe.config`

The MFE searches for this file in maude++'s executable directory and then in the directory referenced by the shell variable MAUDE_LIB. Such a configuration file must contain one text line per tool, and with the following syntax:

    < name with which you will refer to the tool inside MFE > < path of the batch of the tool > < extension of the files to load >

For instance, the `mfe.config` file could look like this: 

    aprove /usr/local/share/runme .trs ttc /usr/local/share/runmepar

The third parameter in each text line is optional. See the `mfe.config` file included in `maude++.tar.gz` for more details.

## Some Back-end Tools

Termination tools should provide a script which gets as only arguments the name of the TRS-file and the timeout in seconds.

* `AProVE` is a termination tool with webpage at [http://aprove.informatik.rwth-aachen.de](http://aprove.informatik.rwth-aachen.de). The MFE uses the 2006 Termination Competition version of `AProVE`, available in the Downloads section. The zip file in the Downloads section includes both the java jar file of AProVE and an script to execute it. Make sure you edit it and provide the right location of the jar file.
--->