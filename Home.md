Welcome to the clulab!

Here are some tips/FAQ that might help you catch up with what goes on in the lab.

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


