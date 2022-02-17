# Summary
This project is an introduction to the exploitation of [ELF-like binary](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format).


## Preamble
_[There is something wrong ...](https://www.youtube.com/watch?v=qedAzTA8nY8)_


## Introduction
As a developer, I might have to work on software that will be used by hundreds of persons.
I have learned to develop more or less complex programs without taking security into account.
With this project, I will realize that my programs are full of breaches that can be easily exploitable by some malicious users. But here’s a good news: I can avoid them very easily!
Once I am through with this project, not only will I have avoided these pitfalls, but I will have a clearer understanding of the RAM. And this will really help me design a bugless program!


## Description
Rainfall is an ISO challenge slightly more complex than Snow Crash. I will have to dive deep into reverse engineering, learn to reconstruct a code, and understand it to detect faults. Will I reach the last level?


## Objectives
This project aims to further my knowledge in the world of ELF-like binary exploitation in in i386 system.
The more or less complex methods I will use will give me a new perspective on IT in general but mostly raise my awareness on issues coming from programming common malpractice. I will be challenged during this project. I have to overcome these challenges by myself. The way I’ll be dealing with these challenges must be mines and MINES ONLY. The point is to help me develop some logic and acquire reflexes that will help
me all along my career. Before asking for help, ask myself if I have factored all the possibilities in.

For the mandatory part, I must complete 10 first levels.
The remaining 4 levels are the bonus part.


## Skills
* Adaptation & creativity
* Security
* Unix

# GENERAL INSTRUCTION
Sse the SSH connection available on port 4242

```shell
┌──$ [~/42/2021/rainfall]
└─>  ssh 192.168.0.26 -p 4242 -l level0
	  _____       _       ______    _ _
	 |  __ \     (_)     |  ____|  | | |
	 | |__) |__ _ _ _ __ | |__ __ _| | |
	 |  _  /  _` | | '_ \|  __/ _` | | |
	 | | \ \ (_| | | | | | | | (_| | | |
	 |_|  \_\__,_|_|_| |_|_|  \__,_|_|_|

                 Good luck & Have fun

  To start, ssh with level0/level0 on :4242
level0@192.168.0.26's password: **************************
  GCC stack protector support:            Enabled
  Strict user copy checks:                Disabled
  Restrict /dev/mem access:               Enabled
  Restrict /dev/kmem access:              Enabled
  grsecurity / PaX: No GRKERNSEC
  Kernel Heap Hardening: No KERNHEAP
 System-wide ASLR (kernel.randomize_va_space): Off (Setting: 0)
RELRO           STACK CANARY      NX            PIE             RPATH      RUNPATH      FILE
No RELRO        No canary found   NX enabled    No PIE          No RPATH   No RUNPATH   /home/user/level0/level0
```
Once logged-in, I will have to find a way to read the ".pass" file with the `levelX` user account of the next level (X = next level number).

This `.pass` file is located at the home root of each (`level0` exclu) user.

Once I’ve reached `level9` I will have to go towards the `bonusX` user.

Here is a session example:
```shell
level0@RainFall:~$ ./level0 $(exploit)
$ cat /home/user/level1/.pass
?????????????????????
$ exit
level0@RainFall:~$ su level1
Password:
level1@RainFall:~$ _
```

On some levels I'm gonna have to use external software/tools, so I to use the `scp` command.

`/tmp/` and `/var/tmp/` folders have limited rights and will be reset from time to time.

**Nothing is left to chance!** If there is a problem, I have start wondering if my code is not the cause.