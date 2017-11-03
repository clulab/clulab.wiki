This document explains how to set up an FTP server on an EC2 instance
that stores data in an S3 bucket.

First, create an S3 bucket. We will use one called `clulab-bucket`
located in `us-west-2`.

Next, launch an EC2 instance, we will use the Amazon Linux AMI 2017.09.0.
You need to configure the security group to open ports 20-21 for FTP,
and 15393-15592 for the passive port range. Ensure that "Auto-assign Public IP" is enabled.

Connect to your instance and install some requirements:

    sudo yum update
    sudo yum install automake fuse fuse-devel gcc-c++ git libcurl-devel libxml2-devel make openssl-devel
    git clone https://github.com/s3fs-fuse/s3fs-fuse.git
    cd s3fs-fuse
    ./autogen.sh
    ./configure --prefix=/opt/s3fs
    make
    sudo make install

Then configure your AWS credentials. We will store it at `/etc/passwd-s3fs`.

    echo AWS_ACCESS_KEY_ID:AWS_SECRET_ACCESS_KEY > /etc/passwd-s3fs
    chmod 600 /etc/passwd-s3fs

Make a directory to mount the S3 bucket. We will use `/var/s3ftp`.
Now mount the bucket into the directory. We don't need to specify the password file manually if we store it in `/etc/passwd-s3fs`, otherwise we need to add `-o passwd_file=<path to password file>`.

    sudo /opt/s3fs/bin/s3fs clulab-bucket /var/s3ftp -o allow_other

Next, install vsftpd and open the configuration file.

    sudo yum install vsftpd
    sudo vi /etc/vsftpd/vsftpd.conf

Adjust the FTP server configuration (note we use the ports we opened when we launched our instance):

    anonymous_enable=NO
    chroot_local_user=YES
    pasv_enable=YES
    pasv_min_port=15393 
    pasv_max_port=15592 
    pasv_address=<ec2 instance's public ip address>

Create an FTP user (note that the home is set to the mounted bucket):

    sudo useradd -d /var/s3ftp -s /sbin/nologin ftpuser
    sudo passwd ftpuser  # this will prompt for a password

Launch the server:

    sudo /etc/init.d/vsftpd start