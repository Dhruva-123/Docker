
## Why Docker?

- Gives the exact same environment for every single user. Just like JVM but this is different because it does the same for every single language and tool and database etc... anything.
- Dependency management is absolutely golden in here. Say we have a project where we have to have a certain version of mysql, python, numpy, requests etc etc. We can deal with this by having a requirements.txt for the python related stuff, but it only works for that. It doesn't work for any other eco system. But docker works for every single ecosystem together at once and it is automated. 
- Docker makes our projects very very portable.
- Docker stores the images of the previous versions of your code and the environment related to it. Note that this in no way replaces github, because, you do not have the capacity to go in there and see where the bug is. You can just restore it. Github is mainly used for it's branching capabilities in the wild it's version control.

![[Pasted image 20261125090127.png]]

- Docker is considered essential for cloud usage because, imagine you have a cloud server. Your cloud server will run many applications by many people at once. This is clearly gonna be version conflicting. Therefore, we need to use docker to be able to run our program on the cloud. Companies moved from a single server entity based situation to a VM situation to give the user exactly what they need, an independant enviornment for them to play around in, have any OS they want, and most importantly, run any program they want. It is isolated. This also makes it easy to charge clients depending upon the cloud they are using. 

NOTE:
A hypervisor is a software that sits under different VMs and handles their resource allocation and organizes these VMs inside a single server. So the top layer is VM -> hypervisor -> system hardware


Problems with the VM:

- Every VM needed it's own operating system. Which isn't cheap. 
- Each OS needs maintainance as well, they need their own resources and some of these operating systems are like 50GB now a days, which is a lot of storage and a lot of RAM in use. 
- Boot times are considerdably longer for VMs than this. 
- There is some lag when VMs are used. 
- This VM cannot be moved (portability problem) between hypervisors because of compatibility problems.

Solution? A *container*

What a container does is, it takes a process and isolates it inside a single operating system. Say if 10 processes are running and are containerized, then, they all have 10 different isolations, but run inside the same OS. 

![[Pasted image 20261212110224.png]]

The image suggests a better understanding of how containers work. Each container shares a Kernel.

Benefits of containers over VMs : 

- Less memory is consumed by duplicated OS components.
    
- Less storage is required.
    
- Startup is faster because we aren't booting an entire guest OS.
    
- Less OS maintenance is required.
    
- More applications can potentially run on the same hardware.

A containerized application can move between a developer's laptop, a cloud environment, a VM, or bare-metal infrastructure, provided the destination supports the required container environment.

Problem with containers:

Say you have a container running in a linux kernel. Ofc it makes system calls that a linux kernel would understand. You cannot bring that container to a windows server and use it there. Because, these system calls are different. That is the only problem with containers. And that is partially fixed now a days too. 

some people use micro kernels in containers so they can run anywhere. That micro kernel acts as a translater. But I don't know what the use of that is because, put plainly, it will become a VM. But yea, that problem does exist. 


