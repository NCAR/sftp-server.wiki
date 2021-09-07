```text
NAME
        sftp-client-shell - Script for testing sftp-server

SYNOPSIS
        sftp-client-shell command ...

DESCRIPTION
        This script is meant to be run as the main command in a container
        that tests connectivity to a "sftp-server" container.
 
        The container must source "sftp-cl-entrypoint.rc" as part of its
        ENTRYPOINT, and the SFTP_SERVER environment variable must be set to
        the name of the sftp server host/container.

        If no arguments are provided and the INTERACTIVE environment variable
        has a "truthy" value, this script assumes it is being run from docker
        compose; it will enter an infinite sleep loop with the expectation that
        someone will "docker exec" into the container. If no arguments are
        provided and $INTERACTIVE is not truthy but standard input is a
        terminal, the script will exec "/bin/bash -i". Otherwise, if no
        arguments are provided, the script will run all test scripts in
        /usr/local/sftp-server/tbin, shutdown the server, and exit.

        If arguments are provided, they are assumed to specify a command
        to run in the container. Note that in this case, it is possible to
        take advantage of environment variables set in the container by using
        "eval" and quoting/escaping "$" characters. For example, the
        following command arguments will connect to the server and shut it down:

          eval 'ssh -i  -p  sftp@ shutdown'
        

```
