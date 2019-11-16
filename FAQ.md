## Welcome to the clulab! Its a great place to be.

These are qns we usually get from a new student joining the lab. Hope this FAQ that might help you catch up with what goes on in the lab. If you still have questions, feel free to ask anyone. Also if you find answer to it, please do add it here so it helps the progeny.

**Qn) What are the names of our servers?** 

Ans (as of Nov 2018): {jenny, amy, river, clara}.cs.arizona.edu

<br><br>
**Qn) Why those names?**

Ans: These are all lead female characters in Dr. Who . And no, becky's kids are not named after the servers or vice versa :-D

<br><br>
**Qn) How do I login to these servers?**

Ans: They are all firewalled from public internet. Your best bet is to ssh into lectura and then ssh into any of these. Talk to mihai about getting you an account in any of the servers.

Eg:., `ssh mithunpaul@lectura.cs.arizona.edu` and `ssh mithunpaul@amy.cs.arizona.edu`
<br><br>

**Qn) What is Lectura?**

Ans: It is the one stop server for any communication to and from the CS dept machines. If you are a CS dept student, you are automatically given a lectura account. If not, talk to mihai and/or email : `lab@cs.arizona.edu`


**Qn) SSH-ing every time is a pain. What do I do?**

Ans: two options. 
- create [aliases](https://www.hostingadvice.com/how-to/set-command-aliases-linuxubuntudebian/) in your .bashrc + [create](https://serverfault.com/questions/277774/how-to-export-my-sshs-public-key) public-private key pair + export to servers.
- ssh [tunnels](https://drupal.star.bnl.gov/STAR/blog/jeromel/creating-ssh-tunnel-linux)

<br><br>
**Qn) Which server should I use?**

Ans: Depends. Clara is our biggest/strongest beast with around 80 cores and tons of GPU and memory/RAM. However for the same reason almost everyone uses it. So if your job is light weight, run it in other servers. If your job is light weight but needs GPU, run it in jenny.


<br><br>
**Qn) I keep seeing Kate when I do `pwd` on these servers. What is Kate?**

Ans: Kate is the name of the file system that is reflected/mounted in all of these servers. So if you create a file in one of the servers, it will be visible in all the others in the same location.


<br><br>

**Qn) How do I run a terminal in one of the servers, without having to baby sit or How do I close my laptop after starting a job, but I still want it to run?**

Ans: Your one stop shop for all these is [Tmux](https://hackernoon.com/a-gentle-introduction-to-tmux-8d784c404340?gi=e8e4a7d4730c). Tmux is like a virtual terminal that keeps running even after you have detached from it. 

If you don't have time to read the entire documentation, here are some easy commands.

Once you login to server at the command line type : `tmux`

run your job/do your stuff. Note down the terminal number at the bottom left corner of the tmux window.

Now do `ctrl+b+d` -disconnects you from that session but the job will keep running

Note: its `ctrl+b`, then leave both the keys, and just press `d` **alone** immediately.

So later/say you lost your internet connection/want to check what happened to the job, just ssh to same server, do:

`tmux ls` (which will show you list of all currently running tmux terminal sessions)
then do 

`tmux attach -t 0` (where 0 is the terminal number you had noted down before.)
<br><br>
**Qn) How do I push my code from my laptop/desktop to one of the servers?**

Ans: two options
1) push to github (`git push`) from your laptop. Then go to server pull (`git pull`) it down.
2) [rsync](https://rsync.samba.org/)
<br><br>

**Qn) No, but I just want to move one big file from server to my laptop. It won't fit in github.**

Ans: [SCP](https://haydenjames.io/linux-securely-copy-files-using-scp/) it to lectura from our server. Then from lectura to your machine/laptop. Here are some examples:

to scp from jenny to lectura: 

`scp afp_eng_199405.xml.gz  mithunpaul@lectura.cs.arizona.edu:/home/mithunpaul/junk/`

<br><br>
**Qn) Now how do I scp desktop to one of jenny/amy etc ?**

Ans: In desktop's terminal, first upload file from desktop to lectura:

`scp /lhome/zhengzhongliang/CLU_Projects/2018_CSC585/Lucene_Extract_ARC.tar.gz zhengzhongliang@lectura.cs.arizona.edu:/home/zhengzhongliang/Desktop`

Then scp file from lectura to amy:

`scp Lucene_Extract_ARC.tar.gz zhengzhongliang@amy.cs.arizona.edu:/work/zhengzhongliang/2018_QA`

<br><br>
**Qn) Now how do I scp from lectura to my laptop ?**

From your laptop command line type: 

`scp mithunpaul@lectura.cs.arizona.edu:/home/12JSfunctions.js /Users/mithun/Desktop/junk/`

note: the path in lectura needs to be exact.

note2: lectura might have a maximum file size limit.

note3: SCP is simply `scp source destination`. So to send from laptop to lectura, you just need to swap things above.

note4: In lectura, you can use a dot to specify you home directory . For example the below one also works because the dot replaced the `/home/mithunpaul` part.

`scp afp_eng_199405.xml.gz  mithunpaul@lectura.cs.arizona.edu:./junk/`

<br><br>
**Qn) While in a github folder, how do I find out which branch I am in, or I forgot the exact name of the new branch, can I do autocomplete by just pressing tab?**

Ans: Check out [this](https://github.com/git/git/blob/master/contrib/completion/git-completion.bash) great resource and follow the instructions.

<br><br>
**Qn) What is the memory limit I can utilize in these servers?**

Ans: Be nice. Look who all are using a given particular server. If lots of people are using it (usually happens on clara) , switch to a low load one. A good thumb rule is to make sure none of your jobs ever exceed 50% of the available memory/RAM of a server.

<br><br>
**Qn) How do I find out how much memory my jobs are using? How do I find out what other jobs/who all are running them in a given server?**

Ans: type `top/htop`

<br><br>
**Qn) What is the maximum hard disk space I can use in a server?**

Ans: Again, be nice. While we have tera bytes of space, we recommend you moving the data you don't use regularly into `/data1/home` folder of each of the servers. Note that unlike your home directory on Kate (`/work/username`) , this folder is not replicated in all the servers. Also do note that most of the big corpora (like Gigaword, Glove etc) are already available on Kate at:`/data/nlp/corpora`

<br><br>
**Qn) I keep hearing about ODIN. What is it? Do I have to learn norse mythology?**

Ans: Well, with all due respect to [Odin's runes](https://norse-mythology.org/tales/odins-discovery-of-the-runes/), [ODIN](https://github.com/clulab/processors/wiki/ODIN-(Open-Domain-INformer)) for us is a rule based information extraction system which was developed in house by the (great?) Marco and Gus :-)

<br><br>
**Qn) I quickly want to find out what the POS tags or syntactic parse of a given sentence is. How do I do that?**

Ans: Odin has a web [interface](http://agathon.sista.arizona.edu:8080/odinweb/open/submit), known as open domain rule visualizer. Paste your text in the text box, pick any rule rule set (doesn't matter/extra info), click submit. 

<br><br>

**Qn) I keep hearing about Processors. What is it?**

Ans: [Processors](https://github.com/clulab/processors) is yet another in-house package/tool/umbrella, which contains tons of most of the cutting edge parsers, including ODIN. 

<br><br>
**Qn) What language do you guys code in?**

Ans: Well, depends. Most of our heavy weight stuff (including Processors) are in Scala. But we usually use Python for its quick turn around time and support/compatibility with many of the open source code bases.
<br><br>

**Qn) What Deep Learning frameworks do you use?**

Ans:  We have used Keras and/or Tensorflow in the past. However, we now recommend DyNet or PyTorch.
<br><br>

**Qn) What IDE do you recommend?**

Ans: `PyCharm` for Python and `IntelliJIDEA` for Scala. Unless you just want to go commando. Then `Emacs` or `Vim` is your buddy.
<br><br>

**Qn) I don't know X command in linux. What do I do?**

Ans: type `man X` on the command line. or as you know google is the answer to life universe and everything (after 42).
<br><br>

**Qn) I have to install n packages that I need to run for python. Do I have to install it in the home folder?**

Ans: Welcome [Conda/Anaconda](https://www.anaconda.com/). Its an environment which lets you customize what all packages you need to run a given task. 

Note: for all practical purposes you just need a miniconda. Can save some space that way.
<br><br>
**Qn) But what if I need to run my code, with all the packages in a different operating system.**

Ans: Refer [Docker](https://www.docker.com/) or [Singularity](https://singularity.lbl.gov/user-guide)
<br><br>

**Qn) But I need more resources than can be delivered by our servers. What option do I have?**

Ans: Our university has a huge cluster called [hpc](https://it.arizona.edu/service/high-performance-computing). Talk to mihai, we usually get some free hours on it. If that also doesn't help, amazon web services is probably your best bet.
<br><br>

**Qn) How do I know which meetings I should attend?**

Ans: Most of the meetings of our lab are shown in the [clulab calendar](https://calendar.google.com/calendar/b/1/embed?src=nr0hgcuq44rq3gc3cuj2em3ajo@group.calendar.google.com&ctz=America/Phoenix). Note that you need to be logged in using catmail login if you even have to see the meetings in this calendar. However, to get permissions to add a meeting you need to email mihai.

**Qn) Who is Mihai?**

Ans: Ah well, now that is a different discussion altogether :-)