## <span style="color: #3498db; font-size: 0.8em;"> Guía de comandos y referencias en ciberseguridad  wiki </span>

# Análisis Forense
  > Eric Zimmermand tools
  https://ericzimmerman.github.io/#!index.md

  > Crear imágenes
    - d33dd<br>
      $ dc3dd if=/dev/sda of=/home/kali/imagen.img log=/home/kali/imagen.txt

  > Estudio del registro de windows
    - HKEY_CURRENT_USER Configuración del usuario que se ha logueado en el sistema.<br>
    - HKEY_USERS Listado de usuarios con perfil en el sistema.<br>
    - HKEY_LOCAL_MACHINE Configuracion para cualquier usuario del sistema.<br>
    - HKEY_CLASSES_ROOT Es una subclave de HKEY_LOCAL_MACHINE\Software.<br>
    - HKEY_CURRENT_CONFIG Configuración del hardware al iniciar el sistema.<br>

  > Comandos útiles Linux
    - find / -user bob -cmin -1 2>/dev/null <br>
    - find / -user www-data -type f 2>/dev/null <br>
    - find / -user bob -cmin -1 2>/dev/null<br>
    - find / -type f -executable 2>/dev/null<br>
    - find / -type f -perm -u=s 2>/dev/null Muestra fichero con SetUID activo<br>
    - find / -type f -a \( -perm -u+s -o -perm -g+s \) -exec ls -l {} \; 2> /dev/null<br>
    - find / -type f -perm -04000 -ls 2>/dev/null
    - chkrootkit<br>
    - String<br>
    - Debsum  -e -s (Sólo debian) comprueba integridad del ficheros<br>
    - cat /etc/passwd | cut -d: -f1,3 | grep ':0$'<br>
    - stat Muestra información del inode, fecha de creación, acceso y modificación del fichero.<br>
    - getent group 46 Muestra e nombre del grupo con id 46, tambíen permite con el nombre del grupo.<br>

  > Rooktit chequeo
   - RKHunter<br>

   - chkrootkit -c -sk<br>
 
  > Ingeniera inversa (Linux)
   - Objdump -a fichero : Información genérica sobre la cabecera de en que lenguaje está desarrollado.<br>
   - Objdump -d fichero : Desensamblar el código.<br>
   - Objdump -s fichero : Muestra contenido de las secciones en formato hexadecimal y ASCII.<br>

   - Readelf -a fichero_elf : Muestra información sobre fichero elf.<br>

   - nm --format sysv simple  : Muestra simbolos, sección y valor.<br>

   - Strace -f /bin/ls : Muestra las llamadas del programa.<br> 
   - Ltrace fichero.elf : Muestra las llamadas del programa.<br>

   - Readelf -h /bin/ls : Muestra información sobre el fichero ELF.<br>

   - Gdb -d fichero : Debugger paso a paso para ELF.<br>
       gdb > info functions : Muestra las funciones definidas en el binario elf.<br>
       gdb > b *0x0000000000400570 : Establece un breakpoint en una dirección de memoria.<br>
       gdb > run : Lanzamos el programa hasta el breakpint fijado.<br>
       gdb > info registers: Mostramos los registros, interesantes rdx y rax.<br>
       gdb > x/s 0x7fffffffe140 : Mostramos el contenido de la dirección de memoria.<br>

   - Cutter : Aplicación de reverse engineering.

   - Binary Analysis platform BAP : Plataforma de reverse engineering.

   - Radare2 : Debugger<br>
       r2 -d fichero.elf<br>
       aaa : Analisis automátizado.<br>
       iS: Listar las secciones del archivo elf.<br>
       iz : Muestra string de la sección data.<br>
       is~FUNC : Muestra string de las funciones.<br>
       izz : Muestra string de todas las secciones.<br>  

       afv : Muestra las variables en la sección actual.<br>           

       s main<br> pdf<br> : Muestro la función principal y descompilo.<br>

       s 0x1111 <br> : Muestro contenido de la dirección 0x1111.<br>      

       axt @@ str.* : Muestra donde se usan las string.<br>

       rabin2 -z fichero : Muestra strings del fichero binario <br>
       rabin2 -I fichero : Muestra resumen del fichero binario <br>

   - Ghira : Desemblador hecho en java para fichero elf<br>

  > Ingeniera inversa (Windows)
   - IDAfree : Desemsamblador
 
   - Peutils
      Peid : Identificado si hay ofuscación del binario<br>
      Peexplorer : Busca string en el binario<br>
      

  > Análisis de memoria con volatility v2.0<p>
    - Obtener info de sistema operativo y versión.<br>
      Comando indispensable con el que averiguaremos el sistema operativo de la imagen y su verión.<br>
      $ volatility -f <memoria.mem> imageinfo

    - Mostrar los procesos que hay corriendo en el sistema en el momento de la captura de la pantalla.<br>
      $ volatility -f <memoria.mem> --profile=Win7SP1x64 pslist
      $ volatility -f <memoria.mem> --profile=Win7SP1x64 psscan
      <br>Interesante ver si hay procesos que se encuentran en la salida del psscan pero no en pslist, esto puede ser debido a que el proceso se ha quedado en memoria aunque ya se haya termnado o bien está oculto a propósito. Para lo cual usaremos el plugin psxview.

      $ volatility -f <memoria.mem> --profile=Win7SP1x64 pstree<br>
      Hay que prestar atención es buscar procesos que no tienen proceso padre, o sea que no haya un proceso padre asociado a un proceso hijo. Es un tanto sospechoso que un proceso hijo se haya lanzado sin tener ningún origen (ppid).

    - Mostrar procesos ocultos<br>
      Plugin muy útil que nos identifica si un proceso se está ejecutando de forma oculta, hay que prestar atención pslist y psscan, ambos deben estar en True. Si algunos de ellos está en false, es cuestión de estudiar dicho proceso.
      $ volatility -f <memoria.mem> --profile=Win7SP1x64 psxview -R

    - Volcado del proceso<br>
      $ volatility -f <memoria.mem> -p 1860 --profile=Win7SP1x64 procdump --dump-dir ./ 

    - Volcado memoria<br>
      $ volatility -f <memoria.mem> -p 1860 --profile=Win7SP1x64 memdump --dump-dir ./ 
    Estos dos comando son muy interesantes realizar búsquedad de cadenas de texto con el comando strings para buscar patrones de direcciones ip o url.<br>
     Busco patrones de direcciones url<br>
     strings <pid.dmp> | grep '\<www\....\>'<br>
     Busco patrones de direcciones ip validas<br>
     strings 1820.dmp | grep -xE '((25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9])\.){3}(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9])'

    - Verificar malware sobre un proceso<br>
      $ volatility -f victim.raw --profile=Win7SP1x64 malfind

    - Ficheros fichero y directorios que se han accedido<br>.
      Plugins muy útil que nos permite obtener un listado de todos los ficheros y directorios que se ha accedido mostrando fecha de creación y último acceso.<br>
      $ volatility -f <memoria.mem> --profile=Win7SP1x64 shellbags

    - Listado conexiones de red.<br>
      Existen varios plugins para realizar esta tarea, pero en función del sistema operativo y versión funcionará uno u otro.<br>
      $ volatility -f <memoria.mem> --profile=Win7SP1x64  sockscan <br>
      $ volatility -f <memoria.mem> --profile=Win7SP1x64  connscan <br>
      $ volatility -f <memoria.mem> --profile=Win7SP1x64  netscan <br>

    - Variables de entorno<br>
      Plugin muy útil que muestra las variables de entorno asociadas a un proceso o de todos los procesos.
      $ volatility -f <memoria.mem> -p <pid> --profile=Win7SP1x64 envars

     - Comandos que se han ejecutado<br>
      $ volatility -f <memoria.mem> --profile=MyProfile cmdline
      $ volatility -f <memoria.mem> --profile=MyProfile consoles
      $ volatility -f <memoria.mem> --profile=MyProfile cmdscan

     - Volcado de ficheros del equipo en memoria
      $ volatility -f win7-malware.raw --profile=Win7SP1x64 filescan 

     - Volvado de proceso con dirección offset
      $ volatility -f win7-malware.raw dumpfiles -Q 0x000000011e3203b0 -n -D ./  

***
  > Criptografía
    Sistema de cifrado y descifrado simétrico (AES, 3DES).<br>
    - GPG
      gpg --output original_message.txt --decrypt message.gpg
    - OpenSSL
      Encriptar mensaje: openssl aes-256-cbc -e -in message.txt -out encrypted_message<br>
      Desencriptar mensaje: openssl aes-256-cbc -d -in encrypted_message -out original_message.txt<br>

     Sistema de cifrado y descifrado asimétrico.<br>
    - Openssl
      Crear clave privada del certificado<br>
      $ openssl genrsa -out private-key.pem 2048<br>

      Exportar la clave publica<br>
      $ openssl rsa -in private-key.pem -pubout -out publi-key.pem
     
      Encriptar mensaje con clave privada<br>
      $ openssl pkeyutl -encrypt -in plaintext.txt -out ciphertext -inkey public-key.pem -pubin

      Desencriptar mensaje con clave pública<br>
      $ openssl pkeyutl -decrypt -in ciphertext -inkey private-key.pem -out decrypted.txt
   
     - Diffie-Hellman Key Exchange
      Crear clave privada del certificado<br>
      $ openssl dhparam -out private-key.pem 2048
     
      Ver el tamaño y otros datos del certificado<br>
      $ openssl dhparam -in dhparams.pem -text -noout

     - Hash
     $ sha256 fichero<br>

     Calculo HMAC<br>
     $ hmac256 3RfDFz82 fichero<br>

     - PKI and SSL/TLS
     Usa intercambio de claves como Diffie-Hellman, posibles ataques MITM.<br>
     Crear certificado autofirmado por 365 días<br>
     $ openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -sha256 -days 365

  > Tráfico de red  
    - Capinfo Muestra informacion de la captura del tráfico de red.<br>
    - Tshark 
       Estadisticas
       tshark -z -help Muestra varios parámetros para obtener estadísticas <br>

       <p>Estadisticas</p>
       tshark -r [capture.pcap] -z -q http,tree<br>
       tshark -r [capture.pcap] -q -z endpoints,ip  # Estadisticas sobre ip<br>
       tshark -r [capture.pcap] -qz io,phs # Estadisticas por protocolo que nos interese revisar tcp, udp<br>
       tshark -r [capture.pcap] -qz plen,tree[,udp] # Muestra estadisticas de tamaño del paquete sobre un protocolo<br>
       tshark -r [capture.pcap] -q -z io,phs  # Estadísticas por protocolo<br>
       tshark -r [capture.pcap] -q -z endpoints,tcp  # Estadísticas por ip y puerto<br>
       tshark -r [capture.pcap] -q -z conv,eth  # Estadísticas por mac<br>
       tshark -r [capture.pcap] -q -z conv,ip # Estadísticas por ip<br>
       tshark -r [capture.pcap] -q -z conv,tcp  # Estadísticas por tcp<br>
       tshark -r [capture.pcap] -q -z ip_ttl,tree  # Estadísticas por ttl<br>
       tshark -r [capture.pcap] -q -z ip_srcdst,tree  # Estadísticas por ip origen y destino <br>
       tshark -r [capture.pcap] -q -z http_req,tree  # Estadísticas por peticion http<br>
       tshark -r [capture.pcap] -z expert -q # Muestra paquetes con anomalias<br>
       tshark -r [capture.pcap] -z dns,tree # Muestra estadisticas de las peticiones dns <br>
       tshark -n -r [capture.pcap] # Muestra datos de la capa 3 y 4 sin resolver <br>
       tshark -nr [capture.pcap] -V <br>

       tshark -r [capture.pcap] -z credentials -q # Guarda las credenciales en texto plano <br>
       tshark -nr [capture.pcap] --disable-protocol wlan_mgt -Y "wlan.fc.type_subtype == 0x0004" -T fields -e data <br>   
       tshark -nr [capture.pcap] -Y "frame contains 'MAIL FROM'" # Muestra el trafico que contenga trafico de red smtp<br>
       tshark -r [capture.pcap] -Y "tcp" -T fields -e ip.src -e ip.dst -e http.host -e tcp.stream
       tshark -r [capture.pcap] -Y "tcp.stream == 20 and tcp.payload"  -T fields -e tcp.payload
       tshark -nn -r [capture.pcap] -Y "tcp.stream == 20 and tcp.payload" -x : Muestra la secuencia 20 el payload en formato hexadecimal y texto.
        :tshark -nn -r tareas.pcapng -Y "tcp.stream == 20" -T fields -e tcp.payload | xxd -r -p
 Muestra payload de  la secuencia 20 en formato ascii


       <p>HTTP</p>
       tshark -r [capture.pcap] -Y "http.request" -T fields -e http.host -e http.request.uri <br>
       tshark -r [capture.pcap] --export-objects http,/home/kali/extracted-by-tshark -q # Extrae objetos http, se puede usar por smb
       tshark -r [capture.pcap] -Y "http" -T fields -e http.response.line
       tshark -r [capture.pcap] -Y "http" -T fields -e http.file_data | grep '<a href='
       tshark -r [capture.pcap] -Y "http" -T fields -e http.file_data > pagina.html # reconstruye la url
       tshark -r [captura.pcap] -Y "http" -w http_trafico.pcap


       <p>TCP</p>
       tshark -nr [capture.pcap] -Y "tcp" -T fields -e tcp.payload : Muestra el trafico tcp-data en hexadecimal<br>
       tshark -nr [capture.pcap] -Y "tcp.port == 1337" -T fields -e data > dump.raw : Exporta trafico tcp del puerto 1337<br>
       tshark -r [capture.pcap] -Y "tcp.analysis.retransmission" # Muestra retransmisiones de paquetes <br>
       tshark -r [capture.pcap] -z follow,tcp,ascii,1 -q # Muestra seguimiento de una traza tcp (se peude seguir stream tcp, udp, http) <br>

       <p>FTP</p>
       tshark -nr [capture.pcap] -Y "ftp-data" -T fields -e tcp.payload | xxd -p -r : Mismo anterior pero convertiendo la salida a ascii
       tshark -nr [capture.pcap] -Y "ftp-data" -x : Muestra el trafico en formato hex y ascii
       tshark -r [capture.pcap] -Y "tcp.stream eq 5" -w frame4.pcap # Muestra una frame en concreto y lo guarda en un fichero
       tshark -r [capture.pcap] -Y "http" -w http_trafico.pcap : Exporta todo el tráfico http y lo exporta al fichero http_trafico.pcap


       TLS 1.2
       tshark -r [capture.pcap] -Y "tls.handshake.type == 1 || tls.handshake.type == 2" -V
       tshark -r [capture.pcap] -Y "tls.handshake.session_id || tls.handshake.random" -T fields -e tls.handshake.session_id -e tls.handshake.random
       tshark -r [capture.pcap] -Y "tls.handshake.certificate" -V
       tshark -r [capture.pcap] -o tls.keylog_file:/ruta/a/tls_keys.log -Y "tls"
       tshark -r [capture.pcap] -T fields -e frame.time_relative -e ip.src -e ip.dst
       tshark -r [capture.pcap] -Y "tls && tls.record.content_type == 23" -T fields -e data

       <p>DNS<p>
       tshark -r [capture.pcap] -Y “dns.qry.type == 1” # Muestra las entradas DNS
       tshark -nr [capture.pcap] -Y "dns && dns.qry.name contains 'API'" : Muestra las peticiones dns que contenga la palabra API <br>
       tshark -r [capture.pcap] -Y “dns.flags.response==0” -T fields -e dns.id # Busca el id del campos DNS
       tshark -r [capture.pcap] -Y “dns.flags.response==0” -T fields -e dns.qry.name | awk ‘{print substr($0, 1, 1)}’ | tr -d ‘\n’ # Muestra los campos dns <br>
       tshark -r [capture.pcap] -Y “dns.flags.response ==0” -T fields -e dns.qry.name | cut -d “.” -f1 | tr -d “\n” # Muestra los campos dns <br>

  > Aplicación Java
    - jar -xvf fichero.jar : Extraigo el código de java <br>
    - javap -c clase.class : Muestro el contenido  <br>
    - Web Decompiler https://www.decompiler.com/ <br>
    - Jd-gui <br>

  > Análisis de malware en pdf
     - Peepdf <a href="https://code.google.com/archive/p/peepdf/wikis/Commands.wiki#sctest">Peepdf wiki</a> <br>peepdf -fil sample.pdf 

     - Pdfparser <a href="https://blog.didierstevens.com/programs/pdf-tools/">Pdf Parser</a><br>
       pdf-parser.py -f sample.pdf
       pdf-parser.py -o 5 -f sample.pdf 
       pdf-parser.py -o 2 -w -f sample.pdf
       pdf-parser -a classified_report.pdf 

     - Pdfid <a href="https://blog.didierstevens.com/programs/pdf-tools/">Pdf id</a>

     - Pdftools <a href="https://blog.didierstevens.com/programs/pdf-tools/">Pdf Tools</a> <br> # pdftool.py iu sample.pdf 

  > Análisis imagen (Steganografia)
     Existe multitud de herramientas en local y online sobre este tema, dejo un enlace con un resumen.
     <a href="https://0xrick.github.io/lists/stego/">Stego list app & url</a>

    Algunos comando útiles que me han servidor:
     - steghide info fichero.jpg<br>
     - steghide extract -sf my_computer.jpg -p  486635813 -xf test.txt<br>
     - exiftool fichero.jpg : Información de cabecera<br> 
     - exiv2 fichero.png : Información de cabecera<br> 
     - foremost -i fichero.png<br>
     - binwalk -e fichero.jpg : Extrae informacion y adjuntos de una imagen<br>
     - Zsteg -a fichero.png : Detecta LSB en fichero png y bmp<br>
     - stegcracker fichero.jpg

  > Análisis email
     - EmlAnalyzer
       EmlAnalyzer -i correo.eml
       EmlAnalyzer --head -i correo.eml
       EmlAnalyzer --extract-all -i correo.eml 
  > Utiles
     - Copiar archivos entre equipos con scp
       scp ./"raspberry pi.txt" pi@192.168.1.126:/home/pi :Copia los ficheros del local a remoto
       scp pi@192.168.1.126:/home/pi/*.py . :Copia los fichero desde el host remoto linux al local

***
# Pentesting
   Fases del pentesting 

   Interesante recurso sobre pentesting
   <a href="https://github.com/Samsar4/Ethical-Hacking-Labs">Ehical hacking Lab</a>

   De mi recopilación adjunto lo siguiente:

# 1. Reconocimiento  (OSINT)
   - Web-check: <a href="https://web-check.xyz/</a>
   - URL Scan: <a href="https://urlscan.io">Url scan</a>
   - DNS Dumpster: <a href="https://dnsdumpster.com">Dns dumpster</a>
   - Epios: <a href="https://epieos.com">Epios</a>

# 2. Escaneo de red
   -  Netdiscover: netdiscover -r IP/MASK
   -  Arp-scan: arp-scan -l
   -  Nmap: 
       -A Modo agresivo (incluye -O -sV traceroute y scrpt NSE)

       -sS Scaneo SYN

       -sC Lanza script por defecto en busqueda de vulnerabilidades

       -Script NSE: Broadcast, brute, default. discovery, dos, exploit, external, fuzzer, intrusive, malware, safe, version y vuln.
               --script=smb-enum-users,smb-enum-shares
               --script http-put --script-args http-put.url='/toor/shell.php',http-put.file='./shell.php'
               --script-help <nombre-script>
               nmap --script-updatedb : Añadir un script propio o actualizar la base de datos ubicados en /usr/share/nmap/scripts
               /usr/share/nmap/scripts/script.db : Ubicación del fichero de texto que contiene las claves
               nmap --script=ftp-brute --script-args user=admin,passdb=/usr/share/wordlists/rockyou.txt <ip>
               nmap --script=ftp-brute --script-args userdb=/path/to/users.txt,passdb=/path/to/passwords.txt <ip>
               nmap --script smb-enum-shares.nse,smb-enum-users.nse -p 139,445 <ip>
               nmap --script vuln <ip>
               nmap -f --script all <ip>
      
       nmap -p- --open -T[1-5] -v -n <ip> : Escaneo todos los puertos abiertos

       nmap -p- -sS --min-rate 5000 --open -v -n -Pn <ip> -oG allports.txt : Escaneo silecciono de todos los puertos abiertos sin resolución ARP


# 3. Vulnerabilidades
   - Metasploit
   - Nikto

# 4. Enumeración
   ## NetBios (Linux)
   - nmap -sV --script nbstat.nse IP
   - nmap --script smb-enum* -p 139,445 <ip>
   - map --script smb-vuln* -p 139,445 <ip>
   - nmap --script smb-brute -p 139,445 <ip>
   - nmblookup -A <ip>
   - nbtscan <ip>
   - enum4linux -a <ip>
   - enum4linux-ng -A <ip>
   - smbclient -N -L \\\<ip> (recursos que se comparten)
   - smbclient -N  \\\<ip>\\share (conexión recurso compartido)
   - crackmapexec smb <ip> (En desuso)

   ## Enumeración (Windows)
   ## usuarios
   - whoami /priv : Privilegios del usuario actual
   - net user : Lista de detalles del usuario
   - net users : Lista de usuarios
   - qwinsta : Usuarios que han iniciado sessión
   - net localgroup : Grupos de usuarios definidos
   - netstat -a ip / hostname
   
   ## Enumeración del sistema
   - systeminfo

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
   - Wfuzz:  wfuzz -c -z file,/usr/share/wfuzz/wordlist/webservices/ws-dirs.txt --hc 404 [url]/FUZZ  
   - Dirb: dirb http://IP/admin /usr/share/seclists/Discovery/Web-Content/common.txt  
   - Feroxbuster: 
   - Burpsuite
   - OWASP ZAP
   - Curl: curl --trace-ascii output.txt --trace-time https://url <br>
           curl -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/138.0" https://url <br>
           curl -i https://url (Muestra cabecera y cuerpo html) <br>
           curl -I https://url (Sólo muestra cabecera http) <br>
  
   ## SQL
   - Impacket - Mysqlserver: mssqlclient.py hostname/sa:password@ip -port 49992

   ## Directorio activo
   - <a hrf="https://github.com/GhostPack/Certify">Certify</a>

   ## Fuerza bruta
   - Hydra
     hydra -l user -P rockyou.txt http-post-form “&_url=&_user=^USER^&_pass=^PASS^&_token=Hb2EbALjENgA6maJQU6vBl6oyAqrG2bx:R=302" -I
     hydra -l molly -P wordlists/rockyou.txt -t 4 10.10.231.110 ssh <br>
   
# 5. Hacking
# 6. Escalado privilegios
   ## Sudo - Shell Escape Sequences
   - <a href="https://gtfobins.github.io/">Gtfontbins</a>
   
   ## SUID / SGID Executables - Known Exploits
   Buscamos fiheros que tengan permidos especiales y sobre buscamos vulnerabilidades en exploit-db y github
   - find / -type f -a \( -perm -u+s -o -perm -g+s \) -exec ls -l {} \; 2> /dev/null

   ## SUID / SGID Executables - Shared Object Injection
   Aprovechamos vulnerabilidades en la carga de objetos al arrancar el programa.
   - strace /usr/local/bin/suid-so 2>&1 | grep -iE "open|access|no such file"<br>
   La idea es crear un reverse shell en alguna libreria que requiera y que no se encuentre o bien se renombre.

  ## SUID / SGID Executables - Abusing Shell Features (#1)
  ## SUID / SGID Executables - Abusing Shell Features (#2)
  - Sólo funciona con versiones de bash anterior a 4.4. El fallo está en la definición PS4

  ## Passwords & Keys - SSH Keys


  Explicación de la escalación de privilegios con ejemplos:<br>
  <a href="https://livey.medium.com/day-54-linux-privesc-walkthrough-tryhackme-e4e3212ccf0e">/

***
# Reverse shell
- msfvenom -p linux/x86/exec CMD="/bin/bash -p" -f elf -o /tmp/shell.elf 
- <a href="https://tex2e.github.io/reverse-shell-generator">Reserver shell</a>
- <a href="https://github.com/aitorseguramateos/Reverse-shell-generator">Reverse shell script</a>

-  Detectar cifrado
  https://cyberchef.org/
  https://www.dcode.fr/

- Laboratorios malware y tráfico de red <a href="https://lab.dynamite.ai/">Lab Dynamite</a>

- HOWTO <a href="https://cheatsheet.haax.fr">[Offensive Security Cheatsheet]</a>

- <a href="https://docs.pwntools.com/en/stable/intro.html">PWntools</a>

  







