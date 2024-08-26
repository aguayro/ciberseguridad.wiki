## <span style="color: #3498db; font-size: 0.8em;"> Guía de comandos y referencias en ciberseguridad  wiki </span>

# Análisis Forense
  > Análisis de memoria con volatility v2.0<p>
    - Obtener info de sistema operativo y versión.<br>Comando indispensable con el que averiguaremos el sistema operativo de la imagen y su verión.<br>
      $ volatility -f <memoria.mem> imageinfo

    - Mostrar los procesos que hay corriendo en el sistema en el momento de la captura de la pantalla<br>
      $ volatility -f <memoria.mem> --profile=Win7SP1x64 pslist
      <br>
      Otro comando interesante es ver los procesos<br>
      $ volatility -f <memoria.mem> --profile=Win7SP1x64 pstree<br>
      Hay que prestar atención es buscar procesos que no tienen proceso padre, o sea que no haya un proceso padre asociado a un proceso hijo. Es un tanto sospechoso que un proceso hijo se haya lanzado sin tener ningún origen (ppid)


  > Análisis de malware en pdf

     - Peepdf <a href="https://code.google.com/archive/p/peepdf/wikis/Commands.wiki#sctest">Peepdf wiki</a> <br>peepdf -fil sample.pdf 

     - Pdfparser <a href="https://blog.didierstevens.com/programs/pdf-tools/">Pdf Parser</a><br>
       pdf-parser.py -f sample.pdf
       pdf-parser.py -o 5 -f sample.pdf 
       pdf-parser.py -o 2 -w -f sample.pdf
       pdf-parser -a classified_report.pdf 

     - Pdfid <a href="https://blog.didierstevens.com/programs/pdf-tools/">Pdf id</a>

     - Pdftools <a href="https://blog.didierstevens.com/programs/pdf-tools/">Pdf Tools</a> <br> # pdftool.py iu sample.pdf 

  > Análisis imagen
     - Stegohide 
       
       steghide extract -sf secret.jpg -p passwordtext

  > Análisis email
     - EmlAnalyzer

       EmlAnalyzer -i correo.eml
       EmlAnalyzer --head -i correo.eml
       EmlAnalyzer --extract-all -i correo.eml

  > Análisis binario
     - Ghidra

     - Radare2 

       r2 -d your_binary
       Inside the r2 shell
       aa
       pdf @main
       To use the decompiler
       r2dec your_binary

***
# Pentesting
   Fases del pentesting 

   Interesante recurso sobre pentesting
   <a href="https://github.com/Samsar4/Ethical-Hacking-Labs">Ehical hacking Lab</a>

   De mi recopilación adjunto lo siguiente:

# 1. Reconocimiento  (OSINT)
   - [web-check.xyz](https://web-check.xyz/)
   - URL Scan <a href="https://urlscan.io">Url scan</a>
   - DNS Dumpster <a href="https://dnsdumpster.com">Dns dumpster</a>
   - <a href="https://epieos.com">Epios</a>


# 2. Escaneo de red
   -  Netdiscover: netdiscover -r IP/MASK
   -  Arp-scan: arp-scan -l

# 3. Vulnerabilidades
# 4. Enumeración
   ## NetBios (Linux)
   - nmap -sV --script nbstat.nse IP
   - nmap --script smb-enum* -p 445 ip
   - map --script smb-vuln* -p 445 ip
   - nmblookup -A ip
   - enum4linux -a 192.168.56.136
   - enum4linux-ng -A 192.168.56.136
   - smbclient -N -L \\\IP (recursos que se comparten)
   - smbclient -N  \\\IPs\\share (conexión recurso compartido)
   - crackmapexec smb ip

   ## NetBios (Windows)
   - net use
   - netstat -a ip / hostname

   ## RPC and SMB Enumeration
   - nmap --script msrpc-enum -p 135 ip
   - impacket-rpcdump -p 135 ip -debug 
   - Metasploit: <br>
       msfconsole<br>
       msf> use auxiliary/scanner/dcerpc/endpoint_mapper<br>
       msf> use auxiliary/scanner/dcerpc/hidden<br>
       msf> use auxiliary/scanner/dcerpc/management<br>
       msf> use auxiliary/scanner/dcerpc/tcp_dcerpc_auditor<br>

   ## Web 
   - Gobuster: gobuster dir -r -u http://IP -w /usr/share/seclists/Discovery/Web-Content/common.txt -x txt,php,html
   - Dirb: dirb http://IP/admin /usr/share/seclists/Discovery/Web-Content/common.txt  
  
   ## SQL
   - Impacket - Mysqlserver: mssqlclient.py hostname/sa:password@ip -port 49992

   ## Directorio activo
   - <a hrf="https://github.com/GhostPack/Certify">Certify</a>
   
# 5. Hacking
# 6. Escalado privilegios

 

- <a href="https://tex2e.github.io/reverse-shell-generator">Reserver shell</a>
- <a href="https://github.com/aitorseguramateos/Reverse-shell-generator">Reverse shell script</a>

-  Detectar cifrado
  https://cyberchef.org/
  https://www.dcode.fr/

- Laboratorios malware y tráfico de red <a href="https://lab.dynamite.ai/">Lab Dynamite</a>

- HOWTO <a href="https://cheatsheet.haax.fr">[Offensive Security Cheatsheet]</a>

  







