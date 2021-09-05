```text
NAME
        make-ssh-key-parms - Define convenient parmdb parameters for SSH keys

SYNOPSIS
        make-ssh-key-parms [-h|--help]
        

DESCRIPTION
        This script looks in $SECRETS_DIR for filenames of the form

          <username>-id_<type>.pub
 
        where <username> is the login name of the current user, and <type>
        is a SSH key type; for each such file, the script creates a parmdb
        parameter of the form

          ID_<TYPE>

        where <TYPE> is <type> in upper-case; the value of the parameter is
        the path of the private key counterpart of the original .pub file.

```
