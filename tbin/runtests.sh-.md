```text
NAME
        runtests.sh - Run unit and integration test suite with minimal dependencies

SYNOPSIS
        runtests.sh [-h|--help]

DESCRIPTION
        Run all unit tests and integration tests for sftp-server.

        The script does *not* use docker-compose.

        The script can be run from CircleCI, which uses a "remote docker"
        service which precludes the use of conventional docker volumes and
        bind mounts; volume data is therefore shared using the
        "--volumes-from" option of "docker run" (see
        sftp-server/sbin/run-test-server for details).

```
