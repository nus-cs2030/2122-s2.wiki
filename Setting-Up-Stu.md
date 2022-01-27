# Setting Up Stu and Accessing PE Nodes

<br>

From this tutorial, you should be able to access the PE nodes via Stu via SSH.

<details>
<summary><strong> Basic Requirements</strong> </summary>

1. You will need to have an SoC UNIX Account. If you do not have an SoC UNIX Account, please apply for it [here](https://mysoc.nus.edu.sg/~newacct/)

2. Once you have an SoC UNIX Account, you will need to enable access to the SoC Compute Cluster [here](https://mysoc.nus.edu.sg/~myacct/services.cgi)

3. You will then need an `ssh` client. For Windows Users, you may use the built-in `ssh` client by opening the command prompt/powershell. If there is no built-in `ssh` client, you should set up Windows Subsystem for Linux. You can find the link [here](https://github.com/nus-cs2030/2021-s2/wiki/Setting-Up-Unix-For-Windows). 

4. Alternatively, if you wish to have a Graphical User Interface (GUI), you can download either [XShell with Xftp](https://www.netsarang.com/en/free-for-home-school/), [PuTTY](https://www.putty.org/). **Do note that only Windows users are able to install XShell or PuTTY.**

</details>

<details>
<summary><strong> SSH into PE Nodes Using Terminal</strong> </summary>

**The Following Instructions can be done in both Windows and Mac Terminals.**

1. To SSH into the ssh remote server, type in `ssh YOUR_UNIX_SIC_USERNAME@stu.comp.nus.edu.sg`. The Username should have been your **SoC UNIX Account Username.**

![SSH1](https://user-images.githubusercontent.com/49238386/151372821-cce71bfd-9328-436e-b62e-2d0e29312055.png)

From there, you should be able to see this screen.

![SSH2](https://user-images.githubusercontent.com/49238386/151372926-63affc37-dd9a-474a-a934-2d82226f3e7e.png)

2. To then access the pe-nodes when they are up, do the same thing. Type in `ssh plabXXXX@peYYY` where XXXX and YYY are your userid and hostname given to you by the account slip respectively.

**NOTE: You do not need to ssh from stu if you are connected to NUS wifi. From your local computer, you should be able to directly ssh into your plab account!!!** 

![SSH3](https://user-images.githubusercontent.com/49238386/151373077-19f619d2-813f-4aac-a936-e2764b66a6ed.png)

3. Once done, you are able to access the files.

4. If you wish to exit, please type in the `exit` command. **DO NOT** close your terminal without exiting from the remote server.

</details>

<details>
<summary><strong> SSH into PE Nodes Using Port Forwarding</strong> </summary>

Alternatively, You can use SSH Tunnels via Port Forwarding.

1. Local port forwarding means that a port of the SSH client (your machine) is forwarded to the SSH server (`stu.comp.nus.edu.sg`), which opens a connection to a preset destination server (e.g. `pe107`). This method causes the host to seem as if it is hosted on a local port, e.g. `localhost:PORT_NUMBER`.

2. To use local port forwarding, execute the following command: <br/> `ssh -L PORT_NUMBER:peYYY.comp.nus.edu.sg:22 YOUR_UNIX_SIC_USERNAME@stu.comp.nus.edu.sg`
   <br/> where the `PORT_NUMBER` has to be defined by you. (e.g: 2030) and `peYYY` is the hostname mentioned in your plab slip.

![Tunnel1](https://user-images.githubusercontent.com/42912708/89701974-d9af5d80-d96e-11ea-9e89-124885177de7.png)

3. Following which, you will need to to open a separate SSH connection from your machine to `localhost` at port `PORT_NUMBER` which you defined earlier. THis can be done via the following command: <br /> `ssh plabXXXX@localhost -p PORT_NUMBER` where `plabXXXX` is the userid given to you in your plab slip and `PORT_NUMBER` is the port number which you defined earlier.

![Tunnel2](https://user-images.githubusercontent.com/42912708/89701975-d9af5d80-d96e-11ea-8033-76bdb4e24411.png)

</details>

<details>
<summary><strong> Getting files from Remote Server to Local Server</strong> </summary>

1. For example, if you wish to retrieve files from stu to your local directory or vice versa, you can use the `scp` command.

2. There are a few commands that you will need to learn to copy files. These can all be found [here](https://haydenjames.io/linux-securely-copy-files-using-scp/).

3. For example, I would wish to transfer `Test.java` from stu into my local directory:

![SSH4](https://user-images.githubusercontent.com/42912708/89701971-d7e59a00-d96e-11ea-8546-3eb393fecfe9.png)

I would need to use the following command: `scp (YOUR_UNIX_SOC_USERNAME)@stu.comp.nus.edu.sg:Test.java /home/seanlowjk`

4. From here, you should be able to view it inside your local directory.

![SSH5](https://user-images.githubusercontent.com/42912708/89701973-d916c700-d96e-11ea-8aae-62c545bbfbb9.png)

</details>
