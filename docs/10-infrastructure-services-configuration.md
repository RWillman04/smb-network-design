### 10 - Infrastructure Services (DNS, NTP, and HTTP)

#### Overview
This module configures essential enterprise infrastructure services on **Ubuntu-Server** (172.16.0.5):
1. **Authoritative DNS (BIND9):** Resolves internal .ecorp.local names and forwards external requests to 8.8.8.8.
2. **Network Time Synchronization (Chrony NTP):** Master clock reference for all campus switches.
3. **Corporate Intranet Web Server (Apache2):** Internal corporate portal.

---

#### Step 1: DNS Service Setup (Ubuntu-Server)
Install BIND9 on Ubuntu-Server:

Configure local zone ecorp.local with records for ns1 (172.16.0.5), server (172.16.0.5), mon (172.16.0.135), admin (192.168.99.10), core1 (192.168.99.2), and core2 (192.168.99.3).

---

#### Step 2: NTP Time Master Setup
Configure Chrony on Ubuntu-Server:

On all five Cisco switches, point time synchronization to the server:
enable .
enable :
enable [
enable alias
enable bg
enable bind
enable break
enable builtin
enable caller
enable cd
enable command
enable compgen
enable complete
enable compopt
enable continue
enable declare
enable dirs
enable disown
enable echo
enable enable
enable eval
enable exec
enable exit
enable export
enable false
enable fc
enable fg
enable getopts
enable hash
enable help
enable history
enable jobs
enable kill
enable let
enable local
enable logout
enable mapfile
enable popd
enable printf
enable pushd
enable pwd
enable read
enable readarray
enable readonly
enable return
enable set
enable shift
enable shopt
enable source
enable suspend
enable test
enable times
enable trap
enable true
enable type
enable typeset
enable ulimit
enable umask
enable unalias
enable unset
enable wait

---

#### Step 3: Web Server Setup
Deploy Apache2 on Ubuntu-Server:


---

#### Verification & Screenshots
Verify DNS resolution and NTP association:

On switches:


![DNS and NTP Verification](images/10-dns-ntp.png)

> **Screenshot Instructions:**
> Capture terminal output showing successful DNS lookup and show ntp status synchronized. Save to images/10-dns-ntp.png.
