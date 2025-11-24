# Setting up encrypted Backup using Public Key Infrastructure
In this test project I was responsible for the backup of a web server and a database server. The goal was to implement an automatic, regular, and encrypted backup solution based on Public Key Infrastructure (PKI). For this purpose, I used [Bacula](https://www.bacula.org/), a tool designed for enterprise environments. The OS was Ubuntu Server 24.04.3, run on a VM using the VMWare hypervisor.

## Installation and Basic Configuration
I installed and configured Bacula on a dedicated backup server (under /etc/bacula/). The configurations were done using nano in the following components:
* Director (bacula-dir.conf)
* Storage Daemon (bacula-sd.conf)
* File Daemon (bacula-fd.conf)

These components must communicate with each other, which requires properly configured and matching passwords.
In the Director, I created backup and restore jobs, each pointing to the correct client and storage device within the Storage Daemon. I also defined the FileSet, specifying which files and directories should be included in the backup.
In the Storage Daemon, I configured the storage directories (/backups/bacula/), and in the Director jobs I specified a restore directory (/tmp/bacula/). Once the configuration was complete, backup operations could be executed via Bacula s console (bconsole).

## Network Backup Testing
The next step was to test backup and restoration over the network using a test machine within the same hypervisor. A separate job and client were created in the Director, pointing to the correct IP address (100.118.10.19).
Bacula was installed on the test machine, and the File Daemon was configured to communicate with the Director. After this, both backup and restoration were successfully verified.
Implementation on Production Servers
After successful testing, the backup system was implemented on:
* The web server (100.67.32.65)
* The database server (100.110.154.68)

Installation and configuration of Bacula on these servers were performed via SSH, following the same procedure used for the test machine.

## Automated Backup
To test automated execution, I adjusted the schedule in the Director to a time when the servers were guaranteed to be active. This confirmed that automated backups were functioning correctly.

## Encryption Using PKI
For encryption, I implemented PKI in the File Daemon. Certificates and keys were generated using OpenSSL. Certificate were self signed and used the x509 standard. RSA encryption was used. I created two key pairs, both containing private and public key :
1. One key pair for the File Daemon, used for encrypting backup data.
2. A master key pair, intended to be stored in a secure external location to enable recovery in case the primary keys are lost.
