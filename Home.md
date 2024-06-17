**Guía de comandos y referencias en ciberseguridad  wiki**

# Análisis Forense
  Análisis de memoria con volatility

***
# Pentesting
   Fases del pentesting 

   Interesante recurso sobre pentesting
   <a href="https://github.com/Samsar4/Ethical-Hacking-Labs">Ehical hacking Lab</a>

   De mi recopilación adjunto lo siguiente:
1. Reconocimiento  (OSINT)
   - URL Scan <a href="https://urlscan.io">Url scan</a>
   - DNS Dumpster <a href="https://dnsdumpster.com">Dns dumpster</a>


2. Escaneo de red
   -  Netdiscover: netdiscover -r 192.168.56.0/24
   -  Arp-scan: arp-scan -l

3. Vulnerabilidades
4. Enumeración

   - Gobuster: gobuster dir -r -u http://192.168.56.111 -w /usr/share/seclists/Discovery/Web-Content/common.txt -x txt,php,html
   - Dirb: dirb http://192.168.56.111/admin /usr/share/seclists/Discovery/Web-Content/common.txt  

5. Hacking


Working on:
  <a href="https://tex2e.github.io/reverse-shell-generator"></a>

  Detectar cifrado
  https://cyberchef.org/
  https://www.dcode.fr/

Interesante web con recursos para pentesting 
<a href="https://books.spartan-cybersec.com/cppj">Spartan cybersec</a>


  







