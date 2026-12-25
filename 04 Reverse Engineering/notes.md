<img width="3838" height="2122" alt="image" src="https://github.com/user-attachments/assets/36824f8f-8c93-4714-944a-ff08cf509eef" />## Finding password files
While doing browsing the filesystem. Inside the folder we see 4 files containg the password hashes of some users.
<img width="675" height="477" alt="image" src="https://github.com/user-attachments/assets/20d9de71-0a56-4c08-a6ae-516305ed7f42" />
```bash
total 64
-rwxr-xr-x. 1 anshul anshul  267 May 11  2025 fstab
-rwxr-xr-x. 1 anshul anshul   32 May 11  2025 group
-rwxr-xr-x. 1 anshul anshul   10 May 11  2025 group_private
-rw-r--r--. 1 anshul anshul   36 Nov 19 20:52 hash.txt
-rwxr-xr-x. 1 anshul anshul  108 May 11  2025 hotplug2.rules
drwxrwxr-x. 1 anshul anshul    6 May 11  2025 init.d
-rwxr-xr-x. 1 anshul anshul   89 May 11  2025 inittab
drwxrwxr-x. 1 anshul anshul   18 May 11  2025 iproute2
-rwxr-xr-x. 1 anshul anshul 1548 May 11  2025 ld.so.cache
-rwxr-xr-x. 1 anshul anshul   14 May 11  2025 ld.so.conf
-rwxr-xr-x. 1 anshul anshul    0 May 11  2025 mdev.conf
-rwxr-xr-x. 1 anshul anshul  260 May 11  2025 passwd
-rwxr-xr-x. 1 anshul anshul  122 May 11  2025 passwd_private
-rwxr-xr-x. 1 anshul anshul  158 May 11  2025 proto_class.txt
-rwxr-xr-x. 1 anshul anshul  113 May 11  2025 shadow
-rwxr-xr-x. 1 anshul anshul  113 May 11  2025 shadow_private
-rwxr-xr-x. 1 anshul anshul 4609 May 11  2025 snmpd.conf
drwxrwxr-x. 1 anshul anshul   18 May 11  2025 udev
-rwxr-xr-x. 1 anshul anshul   89 May 11  2025 wds.sh
```
The text inside the files 
```bash
anshul@fedora:  /extracted-firmmware/extractions/dump1.bin.extracted/20000/extractions/partition_1.bin.extracted/0/squashfs-root/etc_ro$ cat passwd passwd_private shadow shadow_private 
admin:6HgsSsJIEOc2U:0:0:Administrator:/:/bin/sh
support:Ead09Ca6IhzZY:0:0:Technical Support:/:/bin/sh
user:tGqcT.qjxbEik:0:0:Normal User:/:/bin/sh
nobody:VBcCXSNG7zBAY:0:0:nobody for ftp:/:/bin/sh
xunman:$1$EreHJPLP$oUIfqeS5D7/vDUhpKZo3D0:0:0:xunman:/:/bin/sh
root:$1$EreHJPLP$oUIfqeS5D7/vDUhpKZo3D0:0:0:root:/:/bin/sh
xunman:$1$EreHJPLP$oUIfqeS5D7/vDUhpKZo3D0:0:0:xunman:/:/bin/sh
root:$1$EreHJPLP$oUIfqeS5D7/vDUhpKZo3D0:14319::::::
xunman:$1$EreHJPLP$oUIfqeS5D7/vDUhpKZo3D0:19929:0:99999:7:::
root:$1$EreHJPLP$oUIfqeS5D7/vDUhpKZo3D0:14319::::::
xunman:$1$EreHJPLP$oUIfqeS5D7/vDUhpKZo3D0:19929:0:99999:7:::
```

Every user in the system has root privileges. 



# Identifying the firmware
after running 
```bash
namp -sV -p- 192.168.11.1
```
output 
```bash
Starting Nmap 7.92 ( https://nmap.org ) at 2026-12-17 13:21 IST
Nmap scan report for 192.168.11.1
Host is up (0.035s latency).
Not shown: 65532 closed tcp ports (conn-refused)
PORT     STATE SERVICE    VERSION
80/tcp   open  http       Tenda WAP http admin
1990/tcp open  tcpwrapped
5916/tcp open  unknown
Service Info: Device: WAP

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 409.80 seconds

```
This shows the firmware is most probably a modified tenda firmware.
After opening /bin/httpd binary in ghidra and searching for tenda in teh symbol tree colunm we see 
<img width="558" height="608" alt="image" src="https://github.com/user-attachments/assets/f4c763f5-ab95-42a9-ad16-c1a89d614da6" />

This confirms the firmware is a modified firmware of a tenda device. 

# Mapping the attack surface. 
after running 
```bash
namp -sV -p- 192.168.11.1
```
output 
```bash
Starting Nmap 7.92 ( https://nmap.org ) at 2026-12-17 13:21 IST
Nmap scan report for 192.168.11.1
Host is up (0.035s latency).
Not shown: 65532 closed tcp ports (conn-refused)
PORT     STATE SERVICE    VERSION
80/tcp   open  http       Tenda WAP http admin
1990/tcp open  tcpwrapped
5916/tcp open  unknown
Service Info: Device: WAP

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 409.80 seconds

```
The ports 1990 and 5916 are open and unidenfiable by nmap so these are worth check out. 


# Analysis
Starting with the /bin/httpd binary. 
<img width="3840" height="2125" alt="image" src="https://github.com/user-attachments/assets/e61bde3c-9971-458a-8516-b7527801029b" />
In the tenda firmware the request handler is formexeCommand.
The formdefineTenDa registers the handlers. 

In the formdefinetenda function it lists all the available endpoints. 
<img width="3840" height="2113" alt="image" src="https://github.com/user-attachments/assets/b2086bf2-c5c9-4cb2-88d0-d53373483311" />
Tendatelnet is mentioned here. 


A stub is a tiny trampoline that, the first time a library function is called, triggers a one-time lookup that fills in the real address (in the global Offset Table) and then runs the function — so every later call goes direct and skips the stub.

Dumping the .mips.stubs
why is it useful:
  It lists all the library function the program imports.

The output of the .MIPS.stubs is 
|function|no.of times called|
|----|------|
|strcat | 412 |
|sprintf| 231 |
|memcpy |249 |
|strcpy |93 |
|strncpy |21|
|system |9|
|doSystemCmd |27 |
|popen |2 |
|execve |2|

Running References to on the system thunk gave the COMPUTED_CALL list
<img width="3840" height="2110" alt="image" src="https://github.com/user-attachments/assets/66ea8377-743c-4ec8-8f25-bec991fe7956" />

Choosing the tendatelnet as it is mentioned in formdefinetenda and a caller of system(mentioned in mips.stubs) and it is a remote terminal emulator. 
<img width="3840" height="2110" alt="image" src="https://github.com/user-attachments/assets/92e32d99-51d2-4ce5-96b5-bf7b414fe0fa" />
line 5: It kills all the telnet instances. 
line 6: Creates a new telnet instance.
line 7: Writes the response `load telnet success`
line 8: completes the HTTP response(status 200)



TO check if it is actually exploitable:
curl http://192.168.11.1/goform/telnet
nmap -p 23,80 192.168.11.1
```bash
Starting Nmap 7.92 ( https://nmap.org ) at 2026-12-18 15:45 IST
Nmap scan report for 192.168.11.1
Host is up (0.0071s latency).

PORT   STATE  SERVICE
23/tcp closed telnet
80/tcp open   http

Nmap done: 1 IP address (1 host up) scanned in 0.60 seconds
```
<img width="1281" height="741" alt="image" src="https://github.com/user-attachments/assets/7f80cc62-addc-4d2a-a9e8-1eb13e15b38d" />

To check if the port 23(the one on which telnet operates) is open- telnet started or not. 

Outcome: The web-init function registers URL routes only for /cgi-bin, /action, and a default handler and gives 302 redirect to /index.html as the goform is never addressed.  

To confirm this:
grepping for the word "goform" in the webroot_ro folder - where all the files and folders for web ui live. 
the output was not found. 

But an attacker can directly curl an endpoint. 
<img width="3840" height="2110" alt="image" src="https://github.com/user-attachments/assets/8502fe95-53a0-4cf5-b86c-24236d69b44a" />
goform was never addressed. 

Therefore, telnet is dead code and hence is not exploitable. 


## Summary of how the code actually flows inside the device
### 1. What a request

`httpd` is a single process on the device that `listen()`s on **TCP port 80**. An HTTP request is just **text sent over a TCP connection** to that port.

**The single most important fact for reachability:** a browser and `curl` send the _exact same bytes_. The server has **no idea** who sent the request — it only sees the path. So "the official UI doesn't use this path" tells the server nothing; it reacts to the _request_, not the sender. 

### 2. How the server routes it (the prefix table)

At **boot**, `httpd` builts a **routing table** by calling `websUrlHandlerDefine(prefix, handler)` several times. On this device the table is: This is seen in the function FUN_00430738
```bash
"/cgi-bin"  → webs_Tenda_CGI_BIN_Handler
"/action"   → webs_wisp_CGI_BIN_Handler
""  (empty) → websDefaultHandler        // empty prefix matches EVERYTHING = fallback
```

When a request comes in, the router (`websUrlHandlerRequest`) walks this table and picks the **first prefix the path starts with.** Trace `/goform/telnet`:

- starts with `/cgi-bin`? No. · starts with `/action`? No. · starts with `""`? Yes (empty matches anything).
- → it goes to **`websDefaultHandler`**, which treats `/goform/telnet` as "unknown page," and redirects to the default page (`websSetDefaultPage("index.html")`) → **the `302 → /index.html` you saw.**

**The handler a request reaches is decided entirely by this table.** There's no `/goform` entry, so a `/goform/*` request can never be handed to the form machinery. Full stop.

### 3. What _would_ happen if `/goform` were routed (the intended chain)

In a normal Tenda build, boot also calls `websUrlHandlerDefine("/goform", websFormHandler)`. Then the flow completes:

POST /goform/telnet
  → router sees path starts with "/goform"  → calls websFormHandler
  → websFormHandler strips "/goform/", takes the name "telnet"
  → looks "telnet" up in the form table that formDefineTendDa filled at boot
  → finds TendaTelnet → CALLS it
  → TendaTelnet reads params (websGetVar), runs system("telnetd &"), writes response

So two tables, filled at boot, are needed: the **route table** (`/goform → websFormHandler`) _and_ the **name→handler table** (`"telnet" → TendaTelnet`, filled by `formDefineTendDa`). This build filled the **second** but not the **first** — so the chain breaks at the router. The handler exists and is in the phone book, but no road leads to the phone book.

### 4. Why "UI doesn't use it" ≠ "unreachable," but "no route" = unreachable

Two different claims, two different strengths:

- **"The UI (`webroot_ro/js`) never references `goform`"** — a fact about the vendor's _web pages_. It hints the endpoint is legacy, but it can't _prove_ unreachability, because **an attacker bypasses the UI entirely** — they `curl` the raw path. The server (§1) can't tell the difference, so whether it answers depends on the server, not the UI.
- **"No `/goform` route is registered"** — a fact about the _server itself_. It means the server **structurally cannot** dispatch `/goform/*` to the form handler, no matter who sends the request or how. _That_ is proof.

So: grep = corroboration (nobody uses it → probably legacy); missing route = proof (the server physically can't deliver it). You need the second to conclude "unreachable."

### 5. The `.MIPS.stubs` vs internal-function thing

The binary uses two kinds of functions:

- **Internal functions** — httpd's own code, compiled into the binary: `TendaTelnet`, `formDefineTendDa`, `websFormHandler`, every handler. Their machine code lives _inside_ httpd.
- **Imported (library) functions** — not in httpd; they live in shared libraries (`uClibc`, `libtpi.so`) loaded at runtime: `system`, `strcpy`, `sprintf`, `doSystemCmd`.

Because an imported function's address isn't known until the libraries load, the compiler can't hardcode it. So for each import it emits a **stub** (trampoline), and all the stubs sit in the **`.MIPS.stubs`** section. First call → the stub does a one-time lookup, writes the real address into the GOT, then jumps there; later calls go direct.

Therefore:

- **`.MIPS.stubs` = the list of imported functions.** `system` is there (libc import).
- **`TendaTelnet` is NOT there** — it's httpd's own internal code, not an import.
- When we "dumped `.MIPS.stubs`," each stub also listed _its callers_. `system`'s caller list contained `TendaTelnet` — i.e. an **internal function calling an imported one**. So `TendaTelnet` surfaced as a **caller of the `system` stub**, never as a stub itself. That's the precise correction: it's in the _References-to_ list for `system`, not in `.MIPS.stubs`.




## Next Steps
The 'show references to' search for websUrlHandlerDefine we see few instances in the function FUN_00430738
This lists the call sites 
<img width="625" height="311" alt="image" src="https://github.com/user-attachments/assets/b7890138-b21a-4b66-9e74-48975e245537" />

- /cgi-bin
- /action
- /
- ""

## Analysis of /action in HTTP.bin
In the above image the function for /action is listed beside it - "webs_wisp_CGI_BIN_Handler"
<img width="992" height="1025" alt="image" src="https://github.com/user-attachments/assets/5f81b420-5f5a-411b-a79a-9e6d14c54566" />
A request whose URL path starts with /action/ is routed (by the table registered in FUN_00430738) to webs_wisp_CGI_BIN_Handler. That handler strips off the /action/ prefix and forwards the remaining CGI-name part — along with the request object and query string — to webCgiDoWisp, which matches the name and dispatches to the specific endpoint handler.
<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/0baf57db-1bb4-415d-acde-0e9437713c52" />

Here we find the opentelnet handler among many others as getAroundAccessPoint, setAccessPoint, upgrade, reboot, getWiFiCfg, setWiFiCfg, getDevInfo, versionQuery, cloudUpgrade, openTelnet, index.html
WHat does each handler do:
- getAroundAccessPoint - Wi-Fi scan. Reads radio (0/1), selects the interface (get_eth_name), calls tpi_do_scan, returns nearby APs as JSON.
- setAccessPoint - Set uplink (WISP/repeater). Reads apclient,ssid,bssid,channel; stores them via SetValue (wl2g.extra.*). Config write, no direct sink.
- upgrade - Firmware upload. webCgiGetUploadFile (multipart) → tpi_upfile_handle (libtpi) → flash; returns {"error_code":…}. Signature check (if any) is in libtpi.
- reboot - Reboot / factory-reset. Reads restoreFlag, replies {"error_code":0}, closes the HTTP listener, then tpi_systool_handle performs the reboot (restoreFlag=1 ⇒ reset).
- setWifiCfg - Set 2.4 GHz Wi-Fi. Reads ssid_24g,channel_24g,bandwidth_24g,apmode; writes config (wl2g.ssid0.*,wl2g.public.*,dhcps.*) via SetValue.
- getWifiCfg - Read Wi-Fi config. GetValue on wl2g.ssid0.*/wl2g.public.*, returns current SSID/channel/etc. as JSON.
- getDevInfo - Device info. Returns uptime, firmware version ("V2.0.0"_"528"), and MAC as JSON. Unauth info disclosure — the MAC leak that feeds the openTelnet chain.
- versionQuery - Query latest cloud firmware version. Fixed ubus call cloud fw_version_q via popen, parses JSON, returns latestVer. No injection.
- cloudUpgrade - Query/trigger cloud upgrade. Fixed ubus call cloud fw_upgrade_q via popen, parses ret_code/recved_size. No injection.
- openTelnet - Enable telnet. Reads passwd, compares to product_auth_code (MAC-derived, from envram); on match runs telnetd &. The critical telnet-enable finding.

Further analyzing the  FUN_00483640, we find that it functions just like the Tendatelnet as observerd above. But now it is actually accessible. 
In line 13, we need the product_auth_code to start the telnet service. as envram stands for nvram i.e. storage it is dependent on another binary. 
<img width="2398" height="1350" alt="image" src="https://github.com/user-attachments/assets/e3575952-0062-4fc4-85bd-d1274854e175" />
There is another binary in /bin directory as verify_auth_code.bin. 
opening it in ghidra and opening the main function:
we can observe that it uses some parameters to create a password/authkey by using the mac address of the device and adding a few constants. 
So the password will be unique to the device, but as seen in the webCgiDoWisp function we can view the device info. 
```bash
anshul@fedora:~$ curl -i "http://192.168.11.1/action/getDevInfo.cgi"
HTTP/1.1 200 OK
Content-type:application/json; charset=utf-8
Pragma: no-cache
Cache-Control: no-cache

{"data":{"uptime":53,"version":"<redacted>","devmac":"<redacted>"},"error_code":0}
```
So anyone connected to the device can view the macaddress and create the password and start telnet service. 


to test this dynamically:
<img width="2566" height="1018" alt="2026-12-24_22-19" src="https://github.com/user-attachments/assets/fa7b9946-afe8-4e5a-ae2f-0a4582b6c4b2" />

Now the telnet service is open and accessible to anyone on the network connected to the device. 

Remote attack via a LAN client's browser. Although the management interface is not directly reachable from the internet (NAT), the /action and /cgi-bin endpoints accept unauthenticated state-changing GET requests with no anti-CSRF token. A remote attacker can therefore induce a user on the same network — by getting them to load a malicious web page or ad — to have their browser issue requests to the device's LAN IP (e.g. http://192.168.x.x/action/...). The request originates inside the LAN, so NAT does not prevent it. This allows blind-fire config changes, reboot (DoS), and telnet-enable. If the device does not validate the HTTP Host header, a DNS-rebinding attack further lets the attacker's script read responses, enabling the full unauthenticated information-disclosure → telnet-enable → root chain to be driven from the internet via the victim's browser.



## Analysis of /cgi-bin in HTTP.bin
<img width="997" height="1025" alt="image" src="https://github.com/user-attachments/assets/2fc74b1d-6072-467d-86e4-e1cd323ff74e" />
Analyzing each:
1. upgrade



