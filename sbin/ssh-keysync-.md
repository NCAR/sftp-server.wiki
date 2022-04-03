```text
NAME            
        ssh-keysync - Generate SSH keys for client/server containers

SYNOPSIS
        ssh-keysync -c|--client=name
        ssh-keysync -h|--help

DESCRIPTION
        This script will generate SSH keypairs for either the server or client
        side. The script assumes that if the executing user is
        "sftp" or "sshd", it should (re)generate the host keys, but if
        it is anything else, it should (re)generate the client keys. Keypairs
        will be written to

          /mnt/${PACKAGE}/${SERVICE}/${RUN_ENV}

        while the authorized_keys and known_hosts files will be written to

          /mnt/${PACKAGE}/${RUN_ENV}

        with the expectation that the volume mounted to /mnt will
        be used subsequently as $SECRETS_VOL in other containers.

        The following flags are supported:

        -c|--client=name
            Create user keypairs with names of the form "<name>-id_<type>",
            where <name> is the given name and <type> is one of the supported
            keytypes. By convention, <name> should be a username. If this
            option is not included, the username of the executing user is used.

        -h|--help
             Disply help text and quit.

```
