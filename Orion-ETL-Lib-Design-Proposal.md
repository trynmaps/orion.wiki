orion-etl-lib is a Python package that allows for easy access of data fetched by Orion.

Category: Data Engineering
Tools: Python, Spark, Cassandra, Pyramid, Swagger, Kubernetes

## Usage

orion-lib intended to be used only by services running in production, like tryn-api or tryn-reliaiblity. For now, tryn-api will be our only publicly-facing backend service.

This library will also enable us to write standalone Python scripts intended to answer a specific question for which tryn-api isn't a suitable option, for example:

- > how many hours did bus #8636 run in the past 2 months? 

We could use Tryn-API, but it can only return vehicles in a time span of about a day in a few seconds. And running this locally, the data usage would be significant. Since Tryn-API doesn't have a function for this (as it's not needed by Tryn-React), we'd need to use orion-etl-lib and run it on a devbox in the same region/network as the databases.
- > what was the average lateness between a route 44 bus arrival at stop #1234 in the last month?
- > what was the average time route 38 buses going outbound on Geary spend waiting at the light at Powell between afternoon peak in the past month?

As we add more features to Tryn-React, some Python scripts might prove useful, and so they could be adapted for production usage and called by the API.

## Milestone 1:
1. Given agency, startTime, endTime, vehicle-IDs, and route-IDs are provided. (Tryn-Api does have this, but only for about a day at most), return all relevant vehicles (as rows from Cassandra)

2. Function 1 but in a format similar to tryn-api (such that tryn-api can get by using just this function)

Tools: Python, Cassandra, Kubernetes, Spark (could be delayed to Milestone 2)

## Milestone 2:
- StopReliability, SpeedViz data, Vehicles based on coordinates, ...

## Milestone 3:
- make this an actual ETL service (orion-etl) by putting it into an API, deploying it, and using the swagger-spec, generating a clientlib (orion-etl-clientlib) that can be used in place of the to-be-deprecated orion-etl-lib.
Tools: Pyramid, Swagger

## Comments:
