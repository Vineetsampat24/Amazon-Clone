Experiment 1 – Footprinting using OSINT
1. Open Google → Search organization name.
2. Search Google Dorks → site:example.com
3. Open WHOIS → Enter domain name → Search.
4. Open DNS Checker → Enter domain → Check A, MX, NS records.
5. Open BuiltWith → Enter domain → Identify technologies.
6. Open LinkedIn → Search organization → Find employees.
7. Open Naukri → Search organization → Find job details.
8. Open Google Maps → Search organization → Find location.
9. Take screenshots → Write observations → Conclusion.
Remember: Google Dork syntax. Organization/domain: given by faculty or selected by you.

Experiment 4 – Password Cracking using John the Ripper
Step 1–6: Execute these commands in Kali Terminal in order.
# 1. Go to Desktop
cd ~/Desktop

# 2. Install John the Ripper
sudo apt install john -y

# 3. Generate MD5 hash and save it
echo -n 'password@1234' | md5sum | awk '{print $1}' > johnhash.txt

# 4. Create a wordlist
echo -e 'password@1234' > wordlist_john.txt

# 5. Perform dictionary attack
john --format=raw-md5 johnhash.txt --wordlist=wordlist_john.txt

# 6. Display cracked password
john --show --format=raw-md5 johnhash.txt


Remember: Commands. Password and wordlist are given or created by you.

Experiment 6 – Static Data Acquisition using FTK Imager
1. Open FTK Imager → Run as Administrator.
2. File → Create Disk Image.
3. Select Physical Drive → Next.
4. Select target drive → Finish.
5. Select E01 format → Next.
6. Enter Case Number, Evidence Number, Examiner Name → Next.
7. Select destination folder → Enter filename → Finish.
8. Click Add → Tick Verify Images → Start.
9. Wait for completion → Check MD5/SHA1 hashes → Confirm Match.
10. File → Add Evidence Item → Image File → Select E01 → Finish.
Remember: E01, Verify Images, MD5 and SHA1. No code.

Experiment 8 – Password Cracking using Hashcat
# 1. Go to Desktop
cd ~/Desktop

# 2. Install Hashcat
sudo apt install hashcat -y

# 3. Generate MD5 hash and save it
echo -n 'password123' | md5sum | awk '{print $1}' > hashes8.txt

# 4. Create wordlist
echo -e 'password123\nadmin123\npassword456' > wordlist8.txt

# 5. Perform dictionary attack
hashcat -m 0 -a 0 hashes8.txt wordlist8.txt

# 6. Display cracked password
hashcat -m 0 --show hashes8.txt


Remember: Commands. Hash and wordlist are generated using commands above.

Experiment 9 – Wi-Fi Traffic Analysis using Wireshark
1. Open Kali Linux → Open Terminal.
2. Type wireshark → Press Enter.
3. File → Open → Select PCAP file.
4. Enter MAC filter → Press Enter.
wlan.addr == 0c:f3:46:fd:e3:cd


5. Find Probe Requests.
wlan.fc.type_subtype == 0x04


6. Find Association Requests.
wlan.fc.type_subtype == 0x00


7. Find Deauthentication.
wlan.fc.type_subtype == 0x0c


8. Note MAC, SSID, BSSID and timestamps.
9. Create timeline → File → Export Specified Packets → Save.
Remember: 4 filters. PCAP file and target MAC are provided by faculty/capture.

Experiment 11 – Network Analysis using Kali Linux
Aim: To analyse a network using commands like Ping, Traceroute and Netstat.

Step 1: Open Kali Linux, terminal.

Step 2: Check network connectivity (PING)

Type:
ping -c 4 google.com


Step 3: Check the route (TRACEROUTE)

Type:
traceroute google.com


or
tracepath google.com


Step 4: Check network connections (NETSTAT)

Type:
netstat -tuln


If unavailable, type:
ss -tuln


Step 5: Result

Network analysis was successfully performed using Ping, Traceroute and Netstat commands.

Remember: Commands. Website is given or you can use google.com.

Experiment 12 – Hash Generation and Cracking using Hashcat
cd ~/Desktop

# 1. Generate MD5 hash
echo -n 'Password@1234' | md5sum | awk '{print $1}' > hashes.txt

# 2. Generate MD5 hash for dhruti2005
echo -n 'dhruti2005' | md5sum | awk '{print $1}' >> hashes.txt

# 3. Generate SHA-256 hash
echo -n 'abcde1234$' | sha256sum | awk '{print $1}' >> hashes.txt

# 4. Create wordlist
echo -e 'Password@1234\ndhruti2005\nabcde1234$' > wordlist.txt

# 5. Crack MD5 hashes
hashcat -m 0 -a 0 hashes.txt wordlist.txt

# 6. Crack SHA-256 hash
hashcat -m 1400 -a 0 hashes.txt wordlist.txt

# 7. Display cracked MD5 passwords
hashcat -m 0 --show hashes.txt

# 8. Display cracked SHA-256 password
hashcat -m 1400 --show hashes.txt
