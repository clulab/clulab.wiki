## Welcome to the clulab! Its a great place to be.

These are qns we usually get from a new student joining the lab. Hope this FAQ that might help you catch up with what goes on in the lab. If you still have questions, feel free to ask anyone. Also if you find answer to it, please do add it here so it helps the progeny.

Qn) What are the names of our servers? 

Ans: (as of Nov 2018): {jenny, amy, river, clara}.cs.arizona.edu

Qn) Why those names?

Ans: These are all lead female characters in Dr. Who

Qn) How do I login to these servers?
Ans: They are all firewalled from public internet. Your best bet is to ssh into lectura and then ssh into any of these. Talk to mihai about getting you an account in any of the servers.

Qn) SSH-ing every time is a pain. What do I do?

Ans: two options. 1) create [aliases](https://www.hostingadvice.com/how-to/set-command-aliases-linuxubuntudebian/) in your .bashrc + [create](https://serverfault.com/questions/277774/how-to-export-my-sshs-public-key) public-private key pair + export to servers.
2)ssh [tunnels](https://drupal.star.bnl.gov/STAR/blog/jeromel/creating-ssh-tunnel-linux)

Qn) Which server should I use?
Ans: Depends. Clara is our biggest/strongest beast with around 80 cores and tons of GPU and memory. However for the same reason almost everyone uses it. So if your job is light weight, run it in other servers. If your job is light weight but needs GPU, run it in jenny.



Qn) How do I run a terminal in one of the servers, without having to baby sit or can I close my laptop after starting a job, but still want it to run.

Ans: Your one stop shop for all these is [Tmux](https://hackernoon.com/a-gentle-introduction-to-tmux-8d784c404340?gi=e8e4a7d4730c). Tmux is like a virtual terminal that keeps running even after you have detached from it. 

If you don't have time to read the entire documentatin, here are some easy commands.

login to server.
command line type : `tmux`
run your job/do your stuff
Note down the terminal number at the bottom left corner of the tmux window
Now do `ctrl+b+d` -disconnects you from that session but the job will keep running
Note: its Ctrl+b, then leave both the keys, and just press d alone immediately

So later/say you lost your internet connection/want to check what happened to the job, just ssh to same server, do:
`tmux ls` (which will show you list of all currently running tmux terminal sessions)
then do 
`tmux attach -t 0` (where 0 is the terminal number)


Qn) Github: how do I make tab fill up my github branch name?

Ans:
Copy this script to: 
~/.git-completion.bash

and then add this to your .bash_profile (or maybe .bashrc is prob just as good?)
(it does some color too, but also the git-completion...

#get highlighting in bash shell
export CLICOLOR=1
export LSCOLORS=GxFxCxDxBxegedabagaced
#export TERM=xterm-256color


#to display branch in prompt
# first, copy scripts/git-completion.bash to ~/.git-completion.bash
source ~/.git-completion.bash
if [ "$USER" = "root" ]; then
  PS1='\e[1;31m[\u@\h \W$(__git_ps1 " (%s)")]\$\e[0m '
else
  PS1='\u@\h \w$(__git_ps1 " (%s)")]\$ '
fi

# enable color support of ls and also add handy aliases
if [ -x /usr/bin/dircolors ]; then
    test -r ~/.dircolors && eval "$(dircolors -b ~/.dircolors)" || eval "$(dircolors -b)"
    alias ls='ls --color'
    #alias ls='ls --color=auto'
    #alias dir='dir --color=auto'
    #alias vdir='vdir --color=auto'

    alias grep='grep --color=auto'
    alias fgrep='fgrep --color=auto'
    alias egrep='egrep --color=auto'
fi