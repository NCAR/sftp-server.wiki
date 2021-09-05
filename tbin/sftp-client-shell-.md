```text
NAME
        sftp-client-shell - Script for testing sftp-server

SYNOPSIS
        sftp-client-shell [-h|--help]

DESCRIPTION
        This script is meant to be run as the main command in a container
        that tests connectivity to a "sftp-server" container.
 
        The container must source "sftp-cl-entrypoint.rc" as part of its
        ENTRYPOINT, and the SFTP_SERVER environment variable must be set to
        the name of the sftp server host/container.

        If arguments are provided, they are assumed to specify a shell command
        to run in the container. If no arguments are provided and the
        INTERACTIVE environment variable has a "truthy" value, this script
        will enter an infinite sleep loop with the expectation that someone
        will "docker exec" into the container. If no arguments are provided
        and $INTERACTIVE is not truthy, the script will run all test scripts
        in /usr/local/sftp-server/tbin then exit.

```
