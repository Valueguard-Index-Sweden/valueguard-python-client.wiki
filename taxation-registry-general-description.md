# Taxation registry
The data here comes from tables 40M and 40O in the official Taxation Regsistry of the Swedish land registry. It consists of information used to set taxation values for properties. In Valueguard's API you can only access information about single-family homes. Do you want to know what construction year was used in the taxation of a specific house? Look no further!

In order to access this data you need an extra licence. Contact info@valueguard.se for more information.

## Structure
It consists of three tables:
* Taxation Registry Units (01A at Swedish Land Regsitry) - used to match between tables
* Taxation Registry Lands (43M at Swedish Land Regsitry) - taxation information regarding the plot of land the home is built on
* Taxation Registry Buildings (43OA at Swedish Land Regsitry) - taxation information regarding the actual building