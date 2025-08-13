# vpc module
This module is developed for joindevops company. Projects inside joindevops follow this module to create their VPC.

## inputs
* project (required) - users should specify their project name 
* environment (required) - users should specify their environment name 
* cidr_block (optional) - users can provide their cidr_block. Default is 10.0.0.0/16