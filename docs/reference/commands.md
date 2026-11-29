# Command Reference — polecenia DFIR

**[Oryginalny zapis wszystkich poleceń z notatek](original-commands.md)** — wersje dosłowne, z zachowaniem literówek i parametrów. Poniższe bloki to opracowane przykłady i nie zawsze są identyczne z zapisem z zajęć.

Polecenia odnoszą się do autoryzowanych kopii i labów; nie kopiuj identyfikatorów dysków ani PID bez sprawdzenia. Historyczne narzędzia mogą wymagać starszego środowiska.

## Narzędzia i środowiska forensic

[Pełne objaśnienia](../01-introduction/toolsets-environments.md)

```bash
exiftool photo.jpg
sha256sum photo.jpg
```

## Pozyskiwanie dysków, formaty i integralność

[Pełne objaśnienia](../04-data-acquisition/disk-imaging.md)

```bash
lsblk
mkdir -p /mnt/F
sudo mount /dev/sdc1 /mnt/F
sudo dd if=/dev/sdb of=/mnt/F/capture.dd bs=4096 conv=sync,noerror
sha256sum /mnt/F/capture.dd
```

```bash
qemu-img info evidence.vmdk
qemu-img convert -f vmdk -O raw evidence.vmdk evidence.dd
```

## Pozyskiwanie pamięci RAM i maszyn wirtualnych

[Pełne objaśnienia](../04-data-acquisition/memory-capture.md)

```cmd
pscp.exe -P 22 memdump.mem sansforensics@10.0.4.20:/tmp
```

```bash
sha256sum /tmp/memdump.mem
vol.py -f /tmp/memdump.mem imageinfo
```

## Procesy, Prefetch, MRU, Shimcache i Jump Lists

[Pełne objaśnienia](../05-windows-live/process-registry-prefetch.md)

```powershell
Get-Process
Get-CimInstance Win32_Process | Select-Object ProcessId,ParentProcessId,ExecutablePath,CommandLine
Get-NetTCPConnection
Get-ChildItem "$env:SystemRoot\Prefetch" -ErrorAction SilentlyContinue
```

## Windows Live — USB, DNS i przeglądarki

[Pełne objaśnienia](../05-windows-live/usb-browser-dns.md)

```cmd
ipconfig /displaydns
```

## ADS, MFT extraction, file carving i magic numbers

[Pełne objaśnienia](../06-windows-dead/ads-carving.md)

```cmd
dir /r
```

```powershell
Get-Item -Path .\example.txt -Stream *
Get-Content -Path .\example.txt -Stream extra
Get-ForensicAlternateDataStream -Path 'C:\Users\Public\ADS.txt'
```

```cmd
pscp.exe -P 22 desktop_E01.E01 sansforensics@10.0.4.20:/tmp
```

```bash
mkdir -p /mnt/ewf_mount
sudo ewfmount desktop_E01.E01 /mnt/ewf_mount/
mmls /mnt/ewf_mount/ewf1
icat -o 128 /mnt/ewf_mount/ewf1 0 > rawMFT1.mft
analyzeMFT.py -f rawMFT1.mft -o parsed_MFT.csv
```

```bash
file sample.bin
xxd -l 128 sample.bin
binwalk sample.bin
```

## Windows Dead — MBR, GPT, NTFS, MFT i PowerForensics

[Pełne objaśnienia](../06-windows-dead/ntfs-mft.md)

```powershell
Find-Module PowerForensics
Install-Module -Name PowerForensics
Import-Module PowerForensics
Get-ForensicPartitionTable -Path '\\.\PHYSICALDRIVE1'
Get-ForensicAttrDef -VolumeName '\\.\F:'
$mft = Get-ForensicFileRecord -VolumeName '\\.\E:'
$deleted = $mft | Where-Object {$_.Deleted -like 'True'}
$xampp = $mft | Where-Object {$_.FullName -like 'E:\xampp\*'}
$xampp.Count
$xampp | Group-Object {$_.FNModifiedTime.ToString('yyyy-MM-dd')}
$xampp_filtered = $xampp | Where-Object {$_.FNModifiedTime.ToString('yyyy-MM-dd') -eq '2015-09-03'}
```

## Memory forensics — Volatility, procesy, sieć, injection i dump

[Pełne objaśnienia](../07-memory-analysis/volatility.md)

```bash
vol.py -f cridex.vmem imageinfo
vol.py -f cridex.vmem --profile=WinXPSP2x86 volshell
vol.py imagecopy -f MEMORY.DMP -O crashdump.raw --profile=Win10x64_17134
vol.py -f crashdump.raw imageinfo
```

```bash
vol.py imageinfo -f wcry.vmem
vol.py pslist -f wcry.vmem --profile=WinXPSP2x86
vol.py pstree -f wcry.vmem --profile=WinXPSP2x86
vol.py psxview -f wcry.vmem --profile=WinXPSP2x86
vol.py psscan -f wcry.vmem --profile=WinXPSP2x86
vol.py connscan -f wcry.vmem --profile=WinXPSP2x86
vol.py sockets -f wcry.vmem --profile=WinXPSP2x86
strings wcry.vmem | grep -E '^http://' | sort -u
vol.py pstree -f stuxnet.vmem --profile=WinXPSP2x86
vol.py pstree -f stuxnet.vmem --profile=WinXPSP2x86 | grep -E 'lsass\.exe' --color
vol.py dlllist -f stuxnet.vmem -p 680 --profile=WinXPSP2x86
vol.py dlllist -f stuxnet.vmem -p 680 --profile=WinXPSP2x86 | wc -l
vol.py malfind -f stuxnet.vmem --profile=WinXPSP2x86 -p 868
mkdir -p stux
vol.py malfind -f stuxnet.vmem --profile=WinXPSP2x86 -p 868 --dump-dir stux
md5sum stux/*.dmp
```

```bash
vol.py -f zeus.vmem --profile=WinXPSP2x86 dlllist -p 856
vol.py -f zeus.vmem --profile=WinXPSP2x86 filescan | head -n 40
vol.py -f zeus.vmem --profile=WinXPSP2x86 envars -p 856
vol.py -f zeus.vmem --profile=WinXPSP2x86 printkey -K 'Microsoft\Windows NT\CurrentVersion\Winlogon'
```

## Linux FS — ext4, inodes, journal i TSK

[Pełne objaśnienia](../08-linux-forensics/filesystem.md)

```bash
sudo losetup --find --show --read-only --partscan Web_Server.dd
sudo mount -o ro,noload -t ext4 /dev/loop0p1 /mnt/dd
ls -la /mnt/dd
df -T
```

```bash
unrar x 'DFIR-08-L2 Hacked.rar'
mmls Hacked.dd
fsstat -f ext4 -o 2048 Hacked.dd
ils -f ext4 -o 2048 Hacked.dd
jls -f ext4 -o 2048 Hacked.dd
jcat -f ext4 -o 2048 Web_Server.dd 4009 | strings
```

```bash
for inode in $(ils -f ext4 -o 2048 Hacked.dd | awk -F '|' '$1 ~ /^[0-9]+$/ {print $1}'); do
  ffind -f ext4 -o 2048 Hacked.dd "$inode"
done
for jnode in $(jls -f ext4 -o 2048 Hacked.dd | grep -v Unallocated | awk -F: '$1 ~ /^[0-9]+$/ {print $1}'); do
  jcat -f ext4 -o 2048 Hacked.dd "$jnode" | strings
  echo -e "\n----$jnode----\n"
done
```

## Linux Live Forensics — statyczne binaria, netcat i akwizycja

[Pełne objaśnienia](../08-linux-forensics/live-acquisition.md)

```bash
git clone https://github.com/static-linux/static-binaries-i386
cd static-binaries-i386
# Oryginalnie usuwano *.src przy przygotowaniu nośnika; wykonuj wyłącznie w kopii katalogu narzędzi.
rm *.src
sudo apt install net-tools
sudo service ssh start
scp RescueCD.iso adam@10.0.2.15:/home/adam/Desktop
# alternatywny katalog:
scp RescueCD.iso adam@10.0.2.15:/home/adam/Pulpit
ls -al
sudo mount -o loop,ro RescueCD.iso /mnt
ls -al /mnt
```

```bash
nc -lp 1337 > net1.txt
```

```bash
/mnt/busybox-1.23.2/bin/netstat -ant | /mnt/netcat-0.7.1/netcat -c 10.0.2.11 1337
```

```bash
sudo /mnt/lsof-4.88/lsof -n -P -l
sudo /mnt/lsof-4.88/lsof -n -P -l | /mnt/netcat-0.7.1/netcat -c 10.0.2.11 1337
cat /proc/modules
cat /etc/os-release
ps aux
```

## Linux RAM, swap i /proc

[Pełne objaśnienia](../08-linux-forensics/memory-process.md)

```bash
swapon -s
# przykładowe historyczne polecenia, tylko na labie z pasującym modułem:
sudo ./run.sh
sudo dd if=/dev/fmem of=/tmp/memdump.raw bs=1024 count=1024000
sudo make
sudo insmod lime-4.15.0-74-generic.ko 'path=/tmp/memdump.raw format=raw'
```

```bash
ps aux
sudo netstat -naltp
cat /proc/3930/comm
tr '\0' ' ' < /proc/3930/cmdline
ls -la /proc/3930/fd
cat /proc/3930/maps
readlink /proc/3930/exe
sudo cp /proc/3930/exe /tmp/recovered
md5sum /tmp/recovered
md5sum /bin/nc
sudo apt install binutils
```

## Log Analysis — Windows, Linux i timeline

[Pełne objaśnienia](../09-log-analysis/windows-linux-logs.md)

```powershell
Get-EventLog -LogName Security | Where-Object {$_.Message -like '*failure*'} | Select-Object -Property TimeGenerated
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625}
Get-WinEvent -Path .\Security.evtx -FilterXPath '*[System[EventID=4624]]'
```

```cmd
LogParser.exe -i:EVT -o:csv "SELECT * FROM Security.evtx WHERE EventID = '4624' and Message like '%Logon Type: 3%'" > success_logins_net.csv
```

```bash
head -n 5 flavours.txt
tail -n 10 /var/log/auth.log
less /var/log/auth.log
grep -i 'failed' /var/log/auth.log
awk '{print $1,$2,$3}' /var/log/auth.log
journalctl --utc --since '2024-05-11 00:00:00'
```

## DFIR Simulation — Capture the Flag

[Pełne objaśnienia](../10-dfir-simulation/investigation-ctf.md)

```bash
sha256sum hackerWindows.ova
file memdump.mem pagefile.sys hackerWindows.ova
bulk_extractor MEMORY.DMP -o Results
```

## Static Malware Analysis — typy malware, hash i narzędzia

[Pełne objaśnienia](../12-static-malware/static-analysis.md)

```bash
file lab2.exe
sha256sum lab2.exe
md5sum lab2.exe
xxd -l 128 lab2.exe
strings -a lab2.exe
binwalk lab2.exe
```

```cmd
certutil -hashfile ExeFile.exe MD5
strings64.exe malicious.exe > Malware.txt
```

## Network Forensics — tcpdump, Wireshark, proxy i metodologia

[Pełne objaśnienia](../14-network-forensics/pcap-proxy.md)

```bash
sudo tcpdump -D
sudo tcpdump -i eth0 -nn -s 0 -w traffic.pcap
sudo tcpdump -i eth0 -c 100 -v 'host 192.168.23.130 and port 80'
tcpdump -nn -r traffic.pcap
```

```text
ip.src == 192.168.23.130 && http
ip.addr == 192.168.23.129
http.request
dns || icmpv6
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

## Zeek Network Security Monitor — instalacja, logi i DNS tunneling

[Pełne objaśnienia](../14-network-forensics/zeek.md)

```bash
sudo apt-get install cmake make gcc g++ flex libfl-dev bison libpcap-dev libssl-dev python3 python3-dev swig zlib1g-dev
sudo apt-get install python3-git python3-semantic-version
git clone --recurse-submodules https://github.com/zeek/zeek
cd zeek
./configure
make
sudo make install
export PATH=/usr/local/zeek/bin:$PATH
zeek --version
```

```bash
mkdir -p investigation
mv investigate_me.pcap investigation/
cd investigation
zeek -r investigate_me.pcap
zeek -Cr investigate_me.pcap policy/frameworks/files/hash-all-files.zeek
```

```bash
cat dns.log | zeek-cut ts id.resp_h query | sort -k2,2
zeek-cut ts service resp_bytes id.resp_h < conn.log | awk '$2=="ssl" && $3>1000 {print $4}'
zeek-cut -d ts rx_hosts tx_hosts mime_type md5 < files.log
zeek-cut -d ts rx_hosts tx_hosts mime_type md5 < files.log | grep -i 'dos'
```

## APT, persistence, anti-forensics i reverse engineering

[Pełne objaśnienia](../15-malware-defense/apt-anti-forensics.md)

```bash
upx -t program.exe
upx -d -o unpacked.exe program.exe
sha256sum program.exe unpacked.exe
```

## Final Project — Investigate an Attacked Machine

[Pełne objaśnienia](../projects/final-project.md)

```cmd
ipconfig
ipconfig /release
ipconfig /renew
ping 10.0.2.15
```

```bash
ifconfig
ip addr
ping 10.0.2.7
```

```bash
sudo service ssh start
service ssh status
```

```cmd
"C:\Program Files\PuTTY\pscp.exe" -P 22 investigate_me.pcap sansforensics@10.0.2.15:/home/sansforensics
pscp.exe -P 22 investigate_me.pcap sansforensics@192.168.1.5:/home/sansforensics/Desktop
pscp.exe -P 22 zeek-installer.sh sansforensics@192.168.1.5:/home/sansforensics/Desktop
```

```bash
zeek --version
mkdir -p investigation
mv investigate_me.pcap investigation/
cd investigation
```

```bash
zeek -r investigate_me.pcap
```

```bash
zeek -Cr investigate_me.pcap /home/hakka/zeek/scripts/policy/frameworks/files/hash-all-files.zeek
```

```bash
cat files.log | zeek-cut -d ts rx_hosts tx_hosts mime_type md5
cat files.log | zeek-cut -d ts rx_hosts tx_hosts mime_type md5 | sort -uk3,3
cat files.log | zeek-cut -d ts rx_hosts tx_hosts mime_type md5 | sort -uk3,3 | grep dos
```

```text
ip.addr == 40.81.120.45 or ip.addr == 40.81.120.44
```

```text
ip.addr == 192.168.23.129 && ip.addr == 192.168.23.130
http
ip.src == 192.168.23.130 && dns
```

```cmd
strings64.exe malicious.exe > Malware.txt
net user
```

```powershell
Get-LocalUser
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\SpecialAccounts\UserList'
```

[Spis wiedzy](../index.md)
