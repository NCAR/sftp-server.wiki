## Welcome to the NCAR/sftp-server wiki!

Many documents in the wiki are generated automatically when a new version
of NCAR/sftp-server is released.

The latest build version is **1.0.21**.

- [Intro](./Intro-) - SFTP Server Container
- [Testing-Support](./Testing-Support-) - Running Tests Against a sftp-server Server Container
- sbin/
  - [getAuthKeys](./getAuthKeys-) - An AuthorizedKeysCommand script
  - [make-ssh-key-parms](./make-ssh-key-parms-) - Define convenient parmdb parameters for SSH keys
  - [run-test-client](./run-test-client-) - Run a client container counterpart to the run-test-server container
  - [run-test-server](./run-test-server-) - Start a test SFTP server container with temporary keys
  - [sftp-cl-entrypoint](./sftp-cl-entrypoint-) - ENTRYPOINT script for an sftp-server client
  - [sftp-client-shell](./sftp-client-shell-) - Script for testing sftp-server
  - [sftp-sv-entrypoint](./sftp-sv-entrypoint-) - ENTRYPOINT script for sftp-server
  - [ssh-key-init](./ssh-key-init-) - Set up ssh key files for a container
  - [ssh-keysync](./ssh-keysync-) - Generate SSH keys for client/server containers
- tbin/
  - [run-all-tests](./run-all-tests-) - Run unit and integration test suite with minimal dependencies
