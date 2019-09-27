The Computational Language Understanding Lab (CLULab) has four research servers available to its members. They are named Clara, Jenny, Amy, and River. This page contains information about them, how to connect to them, and the key etiquettes for using them.

## Server Usage Policy

### Store only important files in your home directory

Your home directory should be under the `/work/<YOUR USER NAME>` path. If it is not, please contact Mihai immediately. This directory is stored on our file server, is shared between all compute servers, and is accessed by all servers over the network. Our file server has a RAID configuration, so we are protected from (some) disk crashes. Because of this, only store important files that you need to be preserved in your home directory or the `corpora` directory (see below for details).

### Store temporary files under the `/data1/` partition

Because of the above limitations on your home directory, please store all temporary files created during your experiments, e.g., log files or intermediate results,  under the `/data1/` partition. See the Local File System below for details on how to use it.

### Help `sbt` to go light on `/tmp` and other directories

`sbt` tends to write lots of files to the `/tmp` directory and abandon them there. This is especially problematic because `sbt` and other programs refuse to run properly if space is not available at this default location.  It additionally writes files of "managed dependencies" to `~/.ivy2` where some operating systems arrange for them to escape notice.  The problems can be addressed in at least two ways.

The `sbt` command itself and the global configuration file `sbtopts` on both amy and river have been modified to use other directories, specifically `/work/<you>/sbttmp` (via `$HOME/sbttmp`) for temporary files and `/work/<you>/sbtivy` (via `$HOME/sbtivy`).  These are located on a large, but somewhat slower, network drive.  You can help by periodically deleting these directories, and their in your face presence is intended to encourage that.

Until the above procedure is adopted on other machines, an alternate location for temporary files can be specified with the `java.io.tmpdir` parameter. Sidestep the problem like so: <code>sbt&nbsp;-Djava.io.tmpdir=/work/&lt;you&gt;/sbttmp</code>. (You'll need to create the directory beforehand.)  The `/tmp` directory on some servers is cleaned periodically, but you would need to do this yourself if you use an alternate location, and of course you can remove your own files from `/tmp` to free up space if you have forgotten to use the option.  For the dependency directory, use `-ivy` as in <code>sbt&nbsp;-ivy /work/&lt;you&gt;/sbtivy</code> to prevent files from being hidden and forgotten in `~/.ivy2`.  Of course you are encouraged to use both options and your fellow users will thank you.

### Use the server most appropriate for your task

- Clara and Jenny have GPUs, so use these if you have GPU experiments. However, for large GPU experiments, you should try very hard to use HPC.
- If you have a task that requires vast amounts of memory and CPU then feel free to use Clara. Otherwise, please check if the other servers will suit the task just fine. Just because Clara is the most powerful server should not imply that it should be used for majority of tasks. Be mindful of fellow lab members; they might need a particular server more than you do (e.g., for GPU experiments). 

### Be mindful of other students in the lab

If you need to run a job on a server that will take most of its computing resources, then please let everyone know. A simple email to clulab@list.arizona.edu asking if you can use the server is appropriate. The reason for this should be obvious.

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

## File Systems on our Servers

### Shared File System

Note that all the servers above are independent machines. Each has its own users (although they use the same user and group names and ids across machines). However, all these machines are also connected to a shared file system that is located on a machine called `kate`. The shared file system is mounted as `/net/kate/storage` on each server. There are two key subdirectories under this file system:
- `/net/kate/storage/data`, which is designated for the storage of external corpora and other static resources. For example, all the corpora we use for our research is available under `/net/kate/storage/data/nlp/corpora`. For simplicity, this long path is also linked to `/data` on each server. Thus, the corpora directory is also  accessible on every server under `/data/nlp/corpora`.
- `/net/kate/storage/work`. For simplicity, this path is linked to `/work` on each server. This directory contains the home directories for all the lab users.

Overall, the `/net/kate/storage/data` has a capacity of 20TB, and it uses a RAID system. I don't remember which RAID we ended up using, but it is one that has redundancy included. Thus, we are (somewhat) protected if there is a disk crash. This partition is also backed up, although at the moment (December 2018) the backup script is not running automatically.

Importantly, although this shared file system is reasonably large, it is shared for the whole lab. So, a good etiquette that you should follow is to **only store important files that you need to be preserved in your home directory or the corpora directory**. Further, it is important to note the obvious fact that this file system is accessed over the network, which, is, of course, also shared between all servers. Thus, **please refrain from storing very large files, e.g., hundreds of GB or larger, in your home directory **(unless they are critical to some research effort). Accessing large files over the network has the potential of overloading it, which will impact the functionality of all machines. For the storage of large and/or temporary files please see below.

### Local File System

Each server has a scratch partition called `/data1` that is local. Thus, even though all servers contain a `/data1/` directory, this directory is local to each server, and will potentially contain different information across machines. These directories have a capacity between 2 - 3TB. Thus, they are not very large either... But they are useful placeholders for temporary files that tend to be generated during research experiments and have limited lifetime. 

In general, the policy in the lab is to create your personal subdirectory under `/data1/home` called `/data1/home/<YOUR-USER-NAME>`. Organize this directory as you wish.

Please note that the `/data1/` directories do not use a RAID system, and are never backed up. Thus, **please do not use to store critical information that you want preserved for a long time**.

## Connecting to Servers

First, you need to have permission to connect to the lab servers. Permission is given to CLULab members by contacting the CS department lab administrators via email at lab@cs.arizona.edu.

Once you have permission then you can connect through ssh. You will need to create (or edit) your local machine's ssh config file. In a Mac, this can be done as follows:

1 Create an ssh config file

    $ vi ~/.ssh/config

2 Edit the config file as follows (note that you need to replace yournetid with your own UANetID):

    Host lectura
      User yournetid
      Hostname lectura.cs.arizona.edu
     
    Host jenny
      User yournetid
      ForwardX11Trusted yes
      ProxyCommand ssh -q -W %h:%p lectura
    
    Host amy
      User yournetid
      ForwardX11Trusted yes
      ProxyCommand ssh -q -W %h:%p lectura
    
    Host river
      User yournetid
      ForwardX11Trusted yes
      ProxyCommand ssh -q -W %h:%p lectura
    
    Host clara
      User yournetid
      ForwardX11Trusted yes
      ProxyCommand ssh -q -W %h:%p lectura                                       

3 Connect to a server!

    $ ssh clara

  The above command should connect you to Clara. You might have to enter your password, but that should be it.