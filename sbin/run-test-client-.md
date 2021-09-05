```text
NAME            
        run-test-client - Run a client container counterpart to the run-test-server container

SYNOPSIS
        run-test-client [-u|--user=uid:gid] [-s|--server=svcont]
        run-test-client -h|--help
        

DESCRIPTION
        Start a test SFTP client container that connects to a container
        started using run-test-server and runs the "NCAR/sftp-server" test
        suite.

        This script is intentionally simple to act as a guide to writing other
        client test scripts.

        The following arguments are supported:

        -h|--help
            Display help text and exit.

        -u|--user=user:group
            If given, the username:groupname or uid:gid that the client will
            use. Default is sweetuser:sftp. This must match the corresponding
            argument passed to "run-test-server".

        -s|--server=name
            The name to assign to the SFTP server container; if not given,
            "testsftp" is used. This must match the corresponding
            argument passed to "run-test-server".

        -n|--network=network
            The name of the network to use. Default is "<container>_net".

```
