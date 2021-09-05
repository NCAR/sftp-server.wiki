```text
NAME
        getAuthKeys - An AuthorizedKeysCommand script

SYNOPSIS
        getAuthKeys user
        getAuthKeys -h|--help

DESCRIPTION
        AuthorizedKeysCommand programs are used by sshd to retrieve authorized
        keys for a given user.

        This script just returns all public user keys, since sftp-server
        always runs as $SFTPUSER. Public user keys are assumed to have names
        of the form "<user>-id_<type>.pub".

```
