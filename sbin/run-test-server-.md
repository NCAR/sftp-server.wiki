```text
NAME            
        run-test-server - Start a test SFTP server container with temporary keys

SYNOPSIS
        run-test-server [-u|--user=user:grp] [-l|--login=name] [-s|--server=svcont]
                 [-n|--network=network] [-i|--image=clientimage]
        run-test-server [-h|--help]
        

DESCRIPTION
        Configure and start a test SFTP container with generated server- and
        client-side keys. It is meant to be used with run-test-client.

        The SFTP container is always assigned a name. The name can be given
        on the command line, but if it is not, "testsftp" is used.
        The container will run detached. Use "docker logs <name>"
        to view logs. Use "docker kill <name>" to stop/remove the server
        container.

        A client container can access the generated keys if the
        "--volumes-from <containername>" argument is included in the
        "docker run" command. Specifically, the volumes shared from
        the server container include "/run/secrets" (which contains shared
        keys), "/mnt" (which is the volume that SFTP will serve), and
        "/var/data" (which is not used by the sftp server, but is ofter used
        by other containers). Note that since "/mnt" is shared, a client can
        bypass the SFTP interface to either seed the data that can be
        downloaded or verify data that is uploaded. See "run-test-client".

        This script intentionally shuns volume mounts and docker-compose.
        It is designed for testing in remote CI environments (CircleCI in
        particular) and for use by external packages.

        The following flags are supported:

        -u|--user=user:grp
            If given, the username:groupname or uid:gid that the client will
            run as. Default is sweetuser:sftp.

        -l|--login=name
            If given, the name the client will log in as; this is part of the
            name of eack the client keypair. Default is sweetuser.

        -s|--server=svcont
            The name to assign to the SFTP server container; if not given,
            "testsftp" is used.

        -n|--network=network
            The name of the network to use. Default is "<container>_net".

        -i|--image=clientimage
            The name of the docker image that will be used for the client
            container. The image must either be based on "ncar/sftp-server",
            or be based on "ncar/sweet" and have "ncar/sftp-server" scripts
            installed under "/usr/local/sftp-server". Default is
            "ncar/sftp-server". Note that run-test-server will generate
            client keys using this image, but you must use run-test-client
            to run actual tests using the image.

        -w|--wait=secs
            Do not return until the server container is listening for
            connections or the number of secons have elapsed; in the later
            case, kill the container and return an error.

        -h|--help
            Display help text and exit.

```
