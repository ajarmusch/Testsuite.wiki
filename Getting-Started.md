In order to run the suite, we have provided a Python script, infrastructure.py that can be run. It is recommended to use Python 3.3 or later. Once Python has been loaded into your environment, the script can be invoked with the command

`python infrastructure.py -c=<config_input_file> -o=<output_file>`

An input configuation file with instructions can be found in the repository as well in init_config.txt. A single, non-existent file should be given for the output and the testsuite will be run according to the settings in the configuration file.

In addition, the infrastructure can be run with

`>python infrastructure.py -env=<env_output_file>`

The file generated can be passed to the script through the configuration file and can be used to save an environment for a specific run of the testsuite.