```text
NAME            
        run-test-server - Start a test SFTP server container with temporary keys

SYNOPSIS
        run-test-server [-u|--user=user:grp] [-s|--server=svcont] [-n|--network=network]
                 [-p|--package=clientpackage]
        run-test-server [-h|--help]
        

DESCRIPTION
        Configure and start a test SFTP container with generated server- and
        client-side keys.

        The SFTP container is always assigned a name. The name can be given
        on the command line, but if it is not, "testsftp" is used.
        The container will run detached. Use "docker logs <name>"
        to view logs. Use "docker kill <name>" to stop/remove the server
        container.

        A client container can access the generated keys if the
        "--volumes-from <containername>" argument is included in the
        "docker run" command. Specifically, the volumes shared from
        the server container include "/run/secrets", and "/mnt"; the
        former contains the shared keys, and the later is the volume that
        SFTP will serve: this allows a client to bypass the SFTP interface to
        either seed the data that can be downloaded or verify data that is
        uploaded. See "run-test-client".

        This script intentionally shuns volume mounts and docker-compose.
        It is designed for testing in remote CI environments (CircleCI in
        particular) and for use by external packages.

        The following flags are supported:

        -u|--user=user:grp
            If given, the username:groupname or uid:gid that the client will
            use. Default is sweetuser:sftp.

        -s|--server=svcont
            The name to assign to the SFTP server container; if not given,
            "testsftp" is used.

        -n|--network=network
            The name of the network to use. Default is "<container>_net".

        -p|--package=clientpackage
            The name of the client package. The client keys will be installed
            under /run/secrets/<package>/client/test. Default is
            "sftp-server".

        -w|--wait=secs
            Do not return until the server container is listening for
            connections or the number of secons have elapsed; in the later
            case, kill the container and return an error.

        -h|--help
            Display help text and exit.

```
