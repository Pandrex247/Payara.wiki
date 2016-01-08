Health Check Services offer 4 admin commands to enable/disable health checking, list all available services or do configuration per service basis.

## `healthcheck-configure`
__Usage:__ `./asadmin healthcheck-configure --enabled=true|false --dynamic=true|false`

__Aim:__ Enables/Disables the whole health check system. Command updates the domain.xml with provided configurations but does not apply changes directly to the working service by default. _dynamic_ attribute should be set to _true_ in order to apply the changes directly.

## `healthcheck-list-services`
__Usage:__ `./asadmin healthcheck-list-services`

__Aim:__ Lists the service names of all configured health check services.

## `healthcheck-configure-service`
__Usage:__ `./asadmin healthcheck-configure-service --serviceName=<service.name> --enabled=true|false --dynamic=true|false --time=<integer.value> --unit=MICROSECONDS|MILLISECONDS|SECONDS|MINUTES|HOURS|DAYS`

__Aim:__ Enables/Disables or configures the execution timing of a given service specified with a name.  Command updates the domain.xml with provided configurations but does not apply changes directly to the working service by default. _dynamic_ attribute should be set to _true_ in order to apply the changes directly.

## `healthcheck-configure-service-threshold`
__Usage:__ `./asadmin healthcheck-configure-service-threshold --serviceName=<service.name> --dynamic=true|false --thresholdCritical=90 --thresholdWarning=50 --thresholdGood=0`

__Aim:__ Configures critical, warning and good threshold values for a service specified with its name. Command updates the domain.xml with provided configurations but does not apply changes directly to the working service by default. _dynamic_ attribute should be set to _true_ in order to apply the changes directly.