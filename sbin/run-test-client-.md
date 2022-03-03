```text
NAME            
        run-test-client - Run a client container counterpart to the run-test-server container

SYNOPSIS
        run-test-client [-u|--user=uid:gid] [-s|--server=svcont] [-c|--client=clcont]
                 [-n|--network=network] [-i|--image=clientimage] command...
        run-test-client -h|--help
        

DESCRIPTION
        Start a test SFTP client container that connects to a container
        started using run-test-server and runs the "NCAR/sftp-server" test
        suite. The client container gets its volumes from the server container
        (using the "--volumes-from" docker create option); the volumes include
        "/run/secrets", "/mnt", and "/var/data".

        The client container uses the "sftp-cl-entrypoint.rc" as part of its
        ENTRYPOINT, and uses "sbin/sftp-client-shell" to run the final
        command. This implies that:

          - if no alternate docker image is specified, the command will run
            in the /usr/local/sftp-server directory;
          - special environment variables defined by the sftp-server package
            are set (see ENVIRONMENT  below);
          - if a command is provided on the command line, the command is
            executed in the client container; otherwise, if standard input is
            attached to a terminal, an interactive shell is created in the
            client container; otherwise, all known ncar/sftp-server test
            scripts are run.

        The following arguments are supported:

        -h|--help
            Display help text and exit.

        -u|--user=user:group
            If given, the username:groupname or uid:gid that the client will
            use. Default is sweetuser:sftp. This must match the corresponding
            argument passed to "run-test-server".

        -s|--server=svcont
            The name to assign to the SFTP server container; if not given,
            "testsftp" is used. This must match the corresponding
            argument passed to "run-test-server".

        -n|--network=network
            The name of the docker network to use. Default is "<svcont>_net".

        -i|--image=clientimage
            The name of the docker image to use for the client container.
            Default is "ncar/sftp-server:latest".

        -d|--detach
            If given, the container will run detached.

        --rm
            If given, the container will removed when it stops.

        -c|--client=clcont
            If given, the name to assign to the client container. Default is
            the server container name with "_cl" appended.

ENVIRONMENT
        The following special environment variables are all set automatically
        in the client container:

        SFTP_CLIENT
            Set to 1.

        SFTP_PORT
            The SFTP server container network port to connect to.

        SFTP_SERVER
            The name of the SFTP server container

        SFTP_SERVER_IS_UP
            Set to "yes" if and only if "sbin/sftp-client-shell" detected
            that the SFTP server is up.

        SFTPGROUP
        SFTPGROUPID
        SFTPUSER
        SFTPUSERID
            The group/user names/id of the user to log in as on the SFTP server

        ID_ED25519
        ID_RSA
        ID_ECDSA
             The paths to SSH identity files for the various key types.

        The following environment variables will be copied to the script's
        environment to the client container environment:

        STDOUT
        STDERR
             Names of standard output and erorr files.

Checking for container "testsftp"
```
