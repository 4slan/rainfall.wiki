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