```
Appendix A: Open Web Application Security Penetration Test Reference
1.Scope
		Identify applicable policies and legislation (OSSTMM 11.1)
				Culture, rules, norms, regulations, legislation and policies 
		Identify active targets (ISSAF 9.1.1, ISSAF 9.1.28, OSSTMM 11.2, OSSTMM 11.3, OSSTMM 11.4)
				ping [ip] / fping [ip-range] 
				Framework, network quality, time / traceroute [ip] 
				Maltego
		Identify targets without an IP address / ARP discovery (ISSAF 9.1.33, ISSAF 9.1.35)
				msfcli auxiliary/scanner/discovery/arp_sweep INTERFACE=eth0 RHOSTS=[ip/netmask] THREADS=255 E
				nmap -sn [ip/netmask]
2.Fingerprints 
	a. DNS
		IP block / Query ASN for IP ranges (ISSAF 9.1.2, ISSAF 9.1.22)
				whois [ip] | egrep inetnum
				whois [ip] | egrep NetRange
				nmap -P0 -p80 -script asn-query [ip]
		DNS records / reverse IP / NS & MX / Robtex (ISSAF 9.1.3, ISSAF 9.1.4)
				dig -x [ip]
				dig ANY [domain]
				https://www.robtex.com/ip/[ip].html
				https://www.robtex.com/dns/[domain].html
		Subdomains / IPv4 & IPv6 / zone transfer (ISSAF 9.1.23, ISSAF 9.1.24, ISSAF 9.1.25)
				dig axfr @[ns-server].[domain] 
				nmap -sS -p80 -script dns-brute --script-args dns-brute.domain=[domain],dns-brute.threads=6
		Reputation (ISSAF 9.1.5)
				http://whatismyipaddress.com/blacklist-check
				nmap -sn [ip] -script dns-blacklist 
		Netcraft (ISSAF 9.1.10)
				http://toolbar.netcraft.com/site_report?url=[domain]
	b. Network
		Network services & applications / scan TCP & UDP ports (ISSAF 9.1.29, OWASP-CM-002, OSSTMM 11.5)
				nmap -sV -A -O -P0 -p1-65535 -vv -oN [ip.TCP.txt] [ip]
				nmap -sU -p1-65535 -oN [ip.UDP.txt] [ip]
		Network device map / routers & firewalls (ISSAF 9.1.30, OWASP-CM-003)
				msfcli auxiliary/scanner/portscan/syn INTERFACE=eth0 RHOSTS=file://root/TARGETS.txt PORTS=1-65535 THREADS=10 E 
				msfcli auxiliary/scanner/portscan/ack INTERFACE=eth0 RHOSTS=file://root/TARGETS.txt PORTS=1-65535 THREADS=10 E 
				msfcli auxiliary/scanner/portscan/xmas INTERFACE=eth0 RHOSTS=file://root/TARGETS.txt PORTS=1-65535 THREADS=10 E 
				nping --icmp --icmp-type 8 --source-port [port] [ip] 
				Check for ICMP type 3 code 13 admin prohibited packet in reply
		Operating system (ISSAF 9.1.34)
				xprobe2 -p tcp:[port]:open [ip]
				p0f -i eth0	
		Sniff network traffic
				Wireshark
		Generate service map
				Table: IP / port / service / current version / latest version / change log
		Grab banners 
				nc [ip] [port] / telnet [ip] [port]
				msfcli auxiliary/scanner/smb/smb_version RHOSTS=[ip] E
				msfcli auxiliary/scanner/snmp/snmp_login RHOSTS=[ip] E 
				msfcli auxiliary/scanner/mysql/mysql_version RHOSTS=[ip] E
				msfcli auxiliary/scanner/pop3/pop3_version RHOSTS=[ip] E
		Check proxy
				www.checker.freeproxy.ru/checker/
				www.dan.me.uk/torcheck 
		Search web services (OWASP-WS-001)
				http://www.wsindex.org/ 
		Infer target business purpose and criticality
				Database, web server, firewall, router, etc. 
	c. Web
		Web application framework and technologies  
				Technologies / whatweb -a=4[ip]
				Content management / blindelephant
					cd /usr/share/ && svn co https://svn.code.sf.net/p/blindelephant/code/trunk 
					blindelephant && python blindelephant/src/setup.py install
					BlindElephant.py -w [domain] [app]
					
				Error messages and codes
				http://www.shodanhp.com 
		Directory map (OWASP-CM-006)
				Spider / OWASP ZAP
				robots.txt 
				dirb [domain:port] [wordlist.txt] > DIRB_RESULTS.txt && grep "\+ http" DIRB_RESULTS.txt | sed "s/\+ //" | sort > Directories.txt 
		Login panels (OWASP-CM-007)
				Google dorks: http://www.exploit-db.com/google-dorks/ 
				wfuzz.py -z file,/usr/share/wordlists/wfuzz/general/admin-panels.txt --hc 404 http://[domain]/FUZZ
				dirb [domain:port] /usr/share/wordlists/wfuzz/general/admin-panels.txt 
		Backup files
				nmap -Pn -p80 -script http-backup-finder [target]
				http://www.archive.org 
		Transport Layer security (OWASP-CM-001, OWASP-AT-001)
				Validate SSL certificate / http://ssllabs.com / openssl s_client -connect / nmap ssl-heartbleed
				Credentials transported over an encrypted channel / WebScarab
		Browser cache (OWASP-AT-006)
				Autocomplete="off"
		Session management / OWASP ZAP (OWASP-AT-007, OWASP-SM-001, OWASP-SM-002, OWASP-SM-003, OWASP-SM-004) 
				Reuse after logout, Multi-IP, Timeout
				Session ID static parts, decodable/cleartext
				Session fixation 
				Cookie expiration
		Wordlist
				w="/tmp/wordlist"; cewl -m 4 -w $w [domain] && awk '{print tolower($0)}' $w | sort | uniq > [ip].WORDLIST.txt && rm $w
		 

3.Source code
		Website mirror (ISSAF 9.1.26)
				wget [domain] --output-file=mirror.log --directory-prefix=MIRROR --tries=2 --random-wait --quota=20m --no-host-directories  --recursive --execute robots=off --user-agent=Mozilla --reject bmp,jpg,jpeg,png,gif,tif,tiff,ttf,ico,svn,pdf,doc,docx,xls,xlsx,odt,zip,rar,tar,gz,tgz,bzip2,7z,mpg,mpeg,avi,mov,flv,mp3,js,css
		HTTP parameters (OWASP-CM-008)
				GET & POST / Cookies / User-Agent / OWASP ZAP
				egrep -rni "(< ?input .*type ?= ?(\'|\")?(text|password|hidden)|< ?select|< ?textarea)" [directory]
		Comments
				egrep -rn "<\!--.*-->" [directory]
		Hidden input fields
				egrep -rni ".{0,20} type ?= ?('|\")?hidden('|\")?.{0,30}" [directory] 
		Keywords
				egrep -rnoi ".{0,20}user.{0,20}" [directory]
				egrep -rnoi ".{0,20}pass.{0,20}" [directory]
				egrep -rnoi ".{0,20}(db|database).{0,20}" [directory]
				egrep -rnoi ".{0,20}login.{0,20}" [directory]
				egrep -rnoi ".{0,20}upload.{0,20}" [directory]
				egrep -rnoi ".{0,20}admin.{0,20}" [directory]
		Documents and archives (OWASP-CM-005)
				egrep -rnoi "href=.*?\.(docx?|xlsx?|pptx?|rtf|pdf|txt|lst|co?n?fg?)" [directory]
				egrep -rnoi "href=.*?\.(zip|rar|tar|gz|tgz|bzip2|bz2|7z)" [directory]
		Server-side commands
				egrep -rni "<\!--#(include|exec|require)" [directory]
				egrep -rnoi "(include(_once)?|require(_once)?|(shell_)?exec|base64_decode|phpinfo|system|php_uname|chmod|fopen|popen|readfile|eval|passthru) *\(.{0,20}" [directory]
			 
4.Users
	a. Persons
		Exposure enumeration (ISSAF 9.1.7, ISSAF 9.1.17, OSSTMM 11.12)
				http://www.linkedin.com / http://www.infojobs.com 
				http://www.facebook.com / http://www.twitter / http://plus.google.com 
				http://www.instagram.com / http://www.flikr.com / http://www.livejournal.com / http://www.myspace.com 
				Public databases
				Employee personal websites
	b. Organization
		Check defacements
				http://www.zone-h.org 
				http://www.xssed.com 
		Check  finance & exchange commission (ISSAF 9.1.9)
				http://finance.yahoo.com / https://www.google.com/finance 
				http://www.sec.gov 
		Competitive intelligence scouting (ISSAF 9.1.8, ISSAF 9.1.11, ISSAF 9.1.15, ISSAF 9.1.16, OSSTMM 11.13)
				News groups (NNTP) / http://groups.google.com / http://groups.yahoo.com 
				Index sites / http://www.alexa.com 
				Uptime statistics
				Product specific mailing lists
	c. Logins
		Emails (ISSAF 9.1.18)
				egrep -ro "[a-zA-Z0-9\._-]+\@[a-zA-Z0-9\._-]+\.[a-zA-Z]{2,4}" [directory] | sed 's/.*://' | uniq 
				theharvester -d google.com -b all
		Metadata
				metagoofil -d [domain] -t pdf,doc,xls,ppt,odp,ods,docx,xlsx,pptx -o /tmp/metadata
		User account verification (OWASP-AT-002, OWASP-AT-003) 
				Forgotten password form / Registration form
				SMTP VRFY username / RCPT TO: username
				smtp-user-enum -M VRFY -U [wordlist] -t [target] 
		SMTP header analysis / bounced emails / read receipt (ISSAF 9.1.19, ISSAF 9.1.20, ISSAF 9.1.21)
				https://toolbox.googleapps.com/apps/messageheader/
5.Vulnerability Assessment
	a. Network
		Server
				HTTPOnly, secure, X-Frame-Options, SAMEORIGIN / nikto -host [ip] -port [port]
		Vulnerability Scanning (ISSAF 9.1.36)
				Qualys, OpenVAS, Nessus, Nexpose
		Remote login bruteforce
				hydra [target] -l root -P [wordlist] -t 8 ssh
				hydra [target] -l root -P [wordlist] -t 8 ftp
		Remote service attacks
				SNMP
				UPnP
		Denial of service
				LOIC
		Misconfiguration and backdoors
				http://www.google.com 
				User manual
		Exploits
				Metasploit
				http://www.exploit-db. com / http://www.1337day.com / http://www.packetstorm.com

	b. Web applications
		Login bruteforce / failed login timeout / account lockout / CAPTCHA (OWASP-AT-004, OWASP-AT-008, OWASP-DS-002)
				hydra [target] -L [userlist] -P [wordlist] -t 8 http-post-form "/login.php:user=^USER^&pass=^PASS^&submit=Login:Incorrect"
		Two-factor authentication bypass (OWASP-AT-009)
				Something you know (password) / Something you have (token) manual bypass
		Race condition (OWASP-AT-010)
				Create two users with same name
				Perform same action as two different users
		Vulnerability Scanning (ISSAF 9.1.32)
				Acunetix, IBM, ZAP, Burp, W3AF, Arachni, Wapiti
				Cross-site scripting (OWASP-DV-001, OWASP-DV-002, OWASP-DV-015)
				DOM (OWASP-DV-003)
				SQL injection (OWASP-DV-005) / sqlmap
				Directory traversal / File inclusion (OWASP-AZ-001)
		Content Management Systems 
				Joomscan
				WPScan
		Fuzzing
				OWASP ZAP / https://www.owasp.org/index.php/OWASP_Testing_Guide_Appendix_C:_Fuzz_Vectors 
				GET & POST / Cookies / User-Agent (OWASP-AT-005)
				LDAP (OWASP-DV-006)
				ORM (OWASP-DV-007)
				XML (OWASP-DV-008)
				SSI (OWASP-DV-009)
				XPath (OWASP-DV-010)
				IMAP/SMTP (OWASP-DV-011)
				Code (OWASP-DV-012)
				Command (OWASP-DV-013)
				Buffer overflow (OWASP-DV-014, OWASP-DS-003)
				HTTP Splitting (OWASP-DV-016)
		Cross-Site Request Forgery (OWASP-SM-005)
				<iframe src="http://[domain]" width="100%"></iframe>
		Cross-site Flashing (OWASP-DV-004)
				flasm -d [filename].swf
		AJAX (OWASP-AJ-001, OWASP-AJ-002)
				OWASP ZAP
		Authorization mechanism bypass (OSSTMM 11.15)
				Access resources assigned to a different role (OWASP-AZ-002) 
				Elevation of privilege (OWASP-AZ-003)
		Denial of service
				SQL Wildcard (OWASP-DS-001)
				Unspecified user allocation / Input as a loop counter (OWASP-DS-004, OWASP-DS-005)
				Fill disk with log data / Failure to release resources (OWASP-DS-006, OWASP-DS-007)
				User session object replication (OWASP-DS-008)
		Web Services 
				WDSL (OWASP-WS-002)
				XML (OWASP-WS-003, OWASP-WS-004)
				Fuzz GET & REST parameters (OWASP-WS-005)
				SOAP attachments (OWASP-WS-006)
				Replay packets / Wireshark / WebScarab (OWASP-WS-007)
		
		Review changelogs / release notes
		Configuration issues (OWASP-CM-004, OSSTMM 11.9)
				Configuration controls
				Common configuration errors
				Limitations mapping
		Exploits
				Metasploit
				http://www.exploit-db.com / http://www.1337day.com / http://www.packetstorm.com

	c. Social engineering
		Business logic (OWASP-BL-001)
		Phishing
				Website clone
				Email spoof
		Spam 
				Email flood
		Advanced Persistent Threat
				Send infectious media with a reverse shell connection
		Whois registry change request (ISSAF 9.1.6)
				Send an information change request on behalf of the organization
		Property validation (ISSAF 9.1.12, ISSAF 9.1.13, ISSAF 9.1.14, OSSTMM 11.10)
				Sharing / Torrents / P2P
				Black market
				Sales channels
		Segregation review (OSSTMM 11.11)
				Privacy / Disclosure
				Limitations / Discrimination
6.Report
	a. Evidence analysis
		Perform false positive & false negative checks
				sqlmap --wizard
				fimap.py -u "http://[domain]/index.php?param=value"
		Access verification (OSSTMM 11.5)
				RAV OPSEC Access / Count authenticated ways to interact with targets
				RAV CONTROLS Class A / Count Authentication controls
		Trust verification (OSSTMM 11.6)
				RAV OPSEC Trust / Count unauthenticated ways to interact with targets
		Control verification (OSSTMM 11.7)
				RAV CONTROLS Class B / Count Non-repudiation, Confidentiality, Privacy, and Integrity controls
		Process verification (OSSTMM 11.8)
				Maintenance
				Misinformation
				Due diligence / Compliance
				RAV CONTROLS Class A / Count Indemnification controls
		Quarantine verification (OSSTMM 11.14)
				RAV CONTROLS Class A / Count Subjugation
		Survivability validation (OSSTMM 11.16)
				RAV CONTROLS Class A / Count Resilience and Continuity controls
		Alert and log review (OSSTMM 11.17)
				RAV CONTROLS Class B / Count Alarm or log controls
	b. Risk Assessment Value 
				RAV Excel spreadsheet
	c. Vulnerabilities score
				CVSS / http://nvd.nist.gov/CVSS-v2-Calculator / http://nvd.nist.gov/CVSS.aspx
	d. Documentation
				Technical and Executive report preparation
	e. Threat Modelling
				STRIDE & DREAD / https://www.owasp.org/index.php/Threat_Risk_Modeling 
	f. Risk Management (ISSAF 9.1.27, ISSAF 9.1.31)
				NIST SP800-30 Risk Management Guide
	a. http://csrc.nist.gov/publications/nistpubs/800-30/sp800-30.pdf / Risk Assessment Activities / Page 9 
	b. http://csrc.nist.gov/publications/nistpubs/800-30-rev1/sp800_30_r1.pdf / Chapter 3, page 23

```