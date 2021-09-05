```text
NAME
        ssh-keysync - Generate SSH keys for client/server containers

SYNOPSIS
        ssh-keysync [-h|--help]
        

DESCRIPTION
        This script will generate SSH keypairs for either the server or client
        side. The script assumes that if the executing user is
        "sftp" or "sshd", it should (re)generate the host keys, but if
        it is anything else, it should (re)generate the client keys. Keypairs
        will be written to

          ${DATA_DIR}/${PACKAGE}/${SERVICE}/${RUN_ENV}

        while the authorized_keys and known_hosts files will be written to

          ${DATA_DIR}/${PACKAGE}/${RUN_ENV}

        with the expectation that the volume mounted to $DATA_DIR will
        be used subsequently as $SECRETS_VOL in other containers.

        If the -h|--help option is given, the script will display help
        text and quit.

ENVIRONMENT
        DATA_DIR
            Application data volume mount-point. The permissions on this
            directory should be 1777.


```
