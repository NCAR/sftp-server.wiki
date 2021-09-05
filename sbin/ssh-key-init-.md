```text
NAME            
        ssh-key-init - Set up ssh key files for a container

SYNOPSIS
        ssh-key-init -c|--client=name [-a|--auth-keys=auth_keys_file] keydir
        ssh-key-init -s|--server [-k|--known-host-keys=known_host_keys] keydir
        ssh-key-init -h|--help

DESCRIPTION
        This script is generally run as a command passed to "docker run".
        It is used to set up ssh keypairs in a directory for use by server-
        and client-side containers, when neither of the containers runs
        as root. It is generally run from a container to ensure the ownership
        of the keys is consistent with the container user.

        The "keydir" argument is the directory into which the keypairs will
        be written. The directory and any missing intermediate directories
        will be created as necessary.

        The script generates keypairs for each of the following types:

            rsa ecdsa ed25519

        The following flags are supported:

        -c|--client=name
            Create user keypairs; each keypair has a name of the form
            "<name>-id_<type>", where <name> is the given name and <type> is
            one of the supported keytypes. By convention, <name> should be a
            username.

        -a|--auth-keys=auth_keys_files
            When used with -c|--client, build an "authorized_keys" file with
            the given name using the generated public keys. The directory must
            exist.

        -s|--server
            Create host keypairs; each keypair has a name of the form
            "ssh_host_<type>_key", where <type> is one of the supported
            keytypes.

        -k|--known-host-keys=known_host_keys
            When used with -s|--server, build a "known_host_keys" file with
            the given name using the generated public keys. The directory must
            exist. This can be converted to a "known_hosts" file by inserting
            IP addresses/hostnames.

        -h|--help
             Disply help text and quit.

```
