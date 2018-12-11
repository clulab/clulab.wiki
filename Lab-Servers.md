The Computational Language Understanding Lab (CLULab) has four research servers available to its members. They are named Clara, Jenny, Amy, and River. This page contains information about them, how to connect to them, and the key etiquettes for using them.

## Server Specs

Each server has different system specifications, and knowing them is essential for choosing a server for a task.

### Clara

- CPUs: 72 CPUs (36 physical cores with 2 threads per core)
- Memory: 264GB of RAM
- GPUs: 3 NVIDIA Tesla P4 GPUs (8GB of memory)

### Jenny

- CPUs: 48 CPUs (24 physical cores with 2 threads per core)
- Memory: 264GB of RAM
- GPUs: 1 NVIDIA Tesla k20m GPU (5120MB of memory)

### Amy

- CPUs: 20 CPUs (10 physical cores with 2 threads per core)
- Memory: 198GB of RAM

### River

NOTE: This machine is reserved for public demos. Please talk to Mihai before running heavy jobs on it.

- CPUs: 16 CPUs (8 physical cores with 2 threads per core)
- Memory: 132GB of RAM

## File System

Note that all the servers above are independent machines. Each has its own users (although they use the same user and group ids). However, all these machines are also connected to a shared file system. TODO


## Connecting to Servers

First, you need to have permission to connect to the lab servers. Permission is given to CLULab members by contacting the CS department lab administrators via email at lab@cs.arizona.edu.

Once you have permission then you can connect through ssh. You will need to create (or edit) your local machine's ssh config file. In a Mac, this can be done as follows:

1 Create an ssh config file

    $ vi ~/.ssh/config

2 Edit the config file as follows (note that you need to replace yournetid with your own UANetID):

    Host lectura
    2   User yournetid
    3   Hostname lectura.cs.arizona.edu
    4 
    5 Host jenny
    6   User yournetid
    7   ForwardX11Trusted yes
    8   ProxyCommand ssh -q -W %h:%p lectura
    9 
    10 Host amy
    11   User yournetid
    12   ForwardX11Trusted yes
    13   ProxyCommand ssh -q -W %h:%p lectura
    14 
    15 Host river
    16   User yournetid
    17   ForwardX11Trusted yes
    18   ProxyCommand ssh -q -W %h:%p lectura
    19 
    20 Host clara
    21   User yournetid
    22   ForwardX11Trusted yes
    23   ProxyCommand ssh -q -W %h:%p lectura                                       

3 Connect to a server!

    $ ssh clara

  The above command should connect you to Clara. You might have to enter your password, but that should be it.

## Etiquette

I think these are the key guidelines:

### Use the server most appropriate for your task.

If you have a task that requires vast amounts of memory and cpu then feel free to use Clara. Otherwise, please check if the other servers will suit the task just fine. Just because Clara is the most powerful server should not imply that it should be used for majority of tasks. Be mindful of fellow lab members; they might need a particular server more than you do. This brings us to the second point.

### Be mindful of other students in the lab.

If you need to run a job on a server that will take most of its computing resources, then please let everyone know. A simple email to clulab@list.arizona.edu asking if you can use the server is appropriate. The reason for this should be obvious.