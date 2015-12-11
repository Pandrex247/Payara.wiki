Health Check Services offer 4 admin commands to enable/disable health check, list all available services or do configuration per service basis.

## `healthcheck-configure`
__Usage:__ `./asadmin healthcheck-configure --enabled=true|false`

__Aim:__ Enables/Disables the whole health check system

## `healthcheck-list-services`
__Usage:__ `./asadmin healthcheck-list-services`

__Aim:__ Lists the service names of all health check services

## `healthcheck-configure-service`
__Usage:__ `./asadmin healthcheck-configure-service --serviceName=healthcheck-cpu --enabled=true|false`

__Aim:__ Enables/Disables service specified with a given service name.

## `healthcheck-configure-service-threshold`:
__Usage:__ `./asadmin healthcheck-configure-service-threshold --serviceName=healthcheck-cpu --thresholdCritical=90 --thresholdWarning=50 --thresholdGood=0`

__Aim:__ Configure threshold values for a service specified with its name.