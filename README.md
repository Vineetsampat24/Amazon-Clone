# DIGITAL FORENSICS PRACTICAL NOTES

## EXPERIMENT 4 – PASSWORD RECOVERY USING JOHN THE RIPPER / CAIN

### PART A – JOHN THE RIPPER (KALI LINUX)

**1. Create a User**

    sudo useradd testuser
    sudo passwd testuser

Set password: password

**2. Extract the Wordlist**

    sudo gzip -d /usr/share/wordlists/rockyou.txt.gz

**3. Extract Password Hashes**

    sudo unshadow /etc/passwd /etc/shadow > /tmp/crack.txt

**4. Crack the Password**

    john --wordlist=/usr/share/wordlists/rockyou.txt /tmp/crack.txt

**5. Display the Result**

    john --show /tmp/crack.txt

Expected output: testuser:password

### PART B – CAIN (WINDOWS)

1. Open Cain as Administrator.
2. Go to the Cracker tab.
3. Select LM & NTLM Hashes.
4. Import the password hashes.
5. Select the appropriate wordlist.
6. Start the dictionary attack.
7. Check the recovered password.

### VIVA

John the Ripper is mainly used in Linux, whereas Cain is an older Windows password recovery tool. Both are used to recover passwords by testing password candidates against hashes.

---

## EXPERIMENT 11 – NETWORK ANALYSIS USING KALI LINUX

Target: google.com

**1. Ping – Check Network Connectivity**

    ping -c 4 google.com

**2. Traceroute – Trace the Network Path**

    traceroute google.com

If not installed:

    sudo apt install traceroute -y

**3. Netstat – Check Listening Ports**

    netstat -tuln

Alternative:

    ss -tuln

**4. DNS Lookup – Find IP Address**

    nslookup google.com

**5. Check Network Configuration**

    ip a

To check the default gateway:

    ip route

### VIVA

- Ping checks network connectivity.
- Traceroute identifies the path taken by network packets.
- Netstat displays listening ports and network connections.
- Nslookup checks DNS information.
- IP displays network interface information.

---

## EXPERIMENT 12 – FORENSIC EXAMINATION: CRACKING MD5 AND SHA-256 HASHES

### PART 1 – GENERATE HASHES

**1. Generate MD5 Hash**

    echo -n "password" | md5sum

Expected hash:

    5f4dcc3b5aa765d61d8327deb882cf99

**2. Generate SHA-256 Hash**

    echo -n "password" | sha256sum

Expected hash:

    5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8

### PART 2 – SAVE HASHES INTO FILES

**MD5:**

    echo -n "5f4dcc3b5aa765d61d8327deb882cf99" > /tmp/md5.txt

**SHA-256:**

    echo -n "5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8" > /tmp/sha256.txt

### PART 3 – CRACK USING JOHN THE RIPPER

**Crack MD5:**

    john --format=Raw-MD5 --wordlist=/usr/share/wordlists/rockyou.txt /tmp/md5.txt

**Crack SHA-256:**

    john --format=Raw-SHA256 --wordlist=/usr/share/wordlists/rockyou.txt /tmp/sha256.txt

**Display Results:**

    john --show /tmp/md5.txt
    john --show /tmp/sha256.txt

### PART 4 – CRACK USING HASHCAT (OPTIONAL)

**MD5:**

    hashcat -m 0 /tmp/md5.txt /usr/share/wordlists/rockyou.txt

**SHA-256:**

    hashcat -m 1400 /tmp/sha256.txt /usr/share/wordlists/rockyou.txt

- -m 0 = MD5
- -m 1400 = SHA-256

### PART 5 – FORENSIC REPORT

1. Case Details – Date, Examiner Name, System Name.
2. Evidence – Hash file location and hash type.
3. Tools Used – John the Ripper and Hashcat.
4. Procedure – Commands used for hash generation and cracking.
5. Result – The recovered password was password.

### VIVA

MD5 and SHA-256 are one-way hash functions. They cannot be directly reversed. Password recovery is performed by generating candidate hashes and comparing them with the original hash.

John the Ripper and Hashcat are tools used for password recovery through dictionary attacks and other cracking techniques.

---

## EXPERIMENT – FTK IMAGER: CREATING AN E01 DISK IMAGE

### PROCEDURE

1. Open FTK Imager.
2. Click File → Create Disk Image.
3. Select Logical Drive.
4. Select the required drive (e.g., C:).
5. Click Add.
6. Select E01 as the image type.
7. Click Next.
8. Enter the case details:
   - Case Number
   - Evidence Number
   - Description
   - Examiner
   - Notes
9. Select the destination folder on another drive (e.g., D:).
10. Enter the image file name: win_image
11. Set Image Fragment Size to 8000 if specified.
12. Set Compression to 6 if specified.
13. Click Finish.
14. Click Start to begin creating the image.

The E01 image will be saved in the selected destination folder.

### VIVA

FTK Imager is a forensic imaging tool used to create forensic copies of storage devices. E01 is a forensic image format that supports metadata and integrity verification.

---

## EXPERIMENT – PHOTOREC: RECOVERING DELETED FILES

### PROCEDURE

**1. Create a Test Folder**

- Create a folder named Test on the Desktop.
- Add a photo to the folder.

**2. Delete the Photo**

- Delete the photo from the folder.
- Delete it from the Recycle Bin as well.

**3. Open PhotoRec**

- Download PhotoRec.
- Extract the downloaded ZIP file.
- Open qphotorec_win.exe.

**4. Select the Drive**

- Select the drive containing the deleted photo.

**5. Select the Partition**

- Select the relevant partition (e.g., NTFS / MS Data).

**6. Select File System**

- Select FAT/NTFS/HFS+/ReiserFS.

**7. Select Scan Option**

- Free – Scans unallocated space.
- Whole – Scans the entire partition.

Select Whole if instructed in the practical.

**8. Select Destination**

- Click Browse.
- Select a separate folder or drive to save recovered files.

**9. Start Recovery**

- Click Search.
- Wait for the scanning process to complete.

**10. Check Recovered Files**

- Open the destination folder.
- Check the recovered photos.

### VIVA

PhotoRec is a file recovery tool used to recover deleted files. It uses file carving techniques to identify and recover files based on their file signatures.

---

## EXPERIMENT – AUTOPSY: FORENSIC EXAMINATION

### PROCEDURE

**1. Open Autopsy**

- Open Autopsy on Windows.

**2. Create a New Case**

- Click New Case.
- Enter the case name (e.g., Test_Case).
- Click Next.

**3. Add Data Source**

- Click Add Data Source.

**4. Select Source Type**

- Select Disk Image or VM File.
- Click Next.

**5. Select Image File**

- Click Browse.
- Select the forensic image file provided.
- Click Next.

**6. Configure Ingest Modules**

- Select the required ingest modules.
- Keep the default selections if instructed.
- Click Next → Finish.

**7. Wait for Analysis**

- Allow Autopsy to process the image.
- Wait for the ingest process to complete.

**8. View Deleted Files**

Navigate to:

Views → File Views → Deleted Files

**9. Extract Deleted Files**

- Select the required deleted file.
- Right-click and select Extract File(s) or the available export option.
- Choose the destination folder.

**10. Generate Report**

- Click Generate Report.
- Select HTML.
- Configure the report and click Generate.

### VIVA

Autopsy is a digital forensic investigation tool used to examine disk images, recover deleted files, analyse file systems, and investigate digital evidence.

FTK Imager creates forensic images, whereas Autopsy analyses those images.
