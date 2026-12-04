# Sareak · Borroketako galderak (bloke bakoitzeko 5)

Galdera guztiak «Actividad Sarekoak» karpetako apunteetatik ateratakoak dira. Bakoitzak 4 aukera ditu eta **✅ Zuzena** lerroak zein den ona esaten du.

**Nola igo:** panelean ⚔️ Borrokak → ezkerrean gaia → «＋ Etsai berria». Idatzi galdera, lau aukerak (A, B, C, D ordena berean) eta markatu zuzena. «Pista» aukerakoa da.

| Laukia | Gaia | Apunteak |
|---|---|---|
| 1 | Direktorio aktiboa eta DNS | 3_AS |
| 2 | DHCP zerbitzua | 5_AS |
| 3 | SSH zerbitzua | 6_AS_2 |
| 4 | VNC zerbitzua | 7_AS |
| 5 | Urruneko saio grafikoak | 8_AS |
| 6 | Baliabideak sarean partekatu | 9_AS |
| 7 | Proxy-cache zerbitzaria | 11_AS |
| 8 | FTP zerbitzaria | 12_AS |
| 9 | Web-zerbitzaria (IIS) | 14_AS |
| 10 | Moodle | 15_AS (+ Eranskina) |
| 11 | WordPress | 16_AS |
| 12 | Segurtasun-kopiak | 18_AS |

---

## 1. Direktorio aktiboa eta DNS

**1.1** Zer da Active Directory (AD)?
- A) Web-orriak bidaltzen dituen zerbitzaria
- B) Domeinuko erabiltzaileak, taldeak eta ordenagailuak gordetzen dituen direktorio-zerbitzua
- C) IP helbideak automatikoki banatzen dituen zerbitzua
- D) Fitxategiak kopiatzeko programa

✅ Zuzena: **B**

**1.2** Nola deitzen zaio ADa daukan zerbitzariari?
- A) Domeinu-kontrolatzailea (DC)
- B) Proxy zerbitzaria
- C) Bezeroa
- D) Atebidea

✅ Zuzena: **A**

**1.3** Zer egiten du DNS zerbitzuak?
- A) Fitxategiak zifratu
- B) Erabiltzaileen pasahitzak gorde
- C) Izenak IP helbide bihurtu
- D) Kopiak programatu

✅ Zuzena: **C**

**1.4** Zergatik izan behar du bezeroen DNS zerbitzariak gure zerbitzaria (eta ez 8.8.8.8)?
- A) Azkarragoa delako
- B) Bestela bezeroak ez duelako domeinua aurkituko
- C) 8.8.8.8 ordaindu egin behar delako
- D) Ez du axola, berdin dabil

✅ Zuzena: **B**
Pista: SRV erregistroei esker aurkitzen dute bezeroek domeinu-kontrolatzailea.

**1.5** Zer egiten du alderantzizko bilaketa-zonak?
- A) Izena hartu eta IP helbidea ematen du
- B) Erabiltzaileak ezabatzen ditu
- C) Domeinuaren izena aldatzen du
- D) IP helbidea hartu eta izena ematen du

✅ Zuzena: **D**

---

## 2. DHCP zerbitzua

**2.1** Zer egiten du DHCP zerbitzuak?
- A) Bezeroei IP helbidea eta sareko datuak automatikoki ematen dizkie
- B) Izenak IP helbide bihurtzen ditu
- C) Web-orriak gordetzen ditu
- D) Urruneko mahaigaina irekitzen du

✅ Zuzena: **A**

**2.2** DHCPko lau mezuek hitz bat osatzen dute. Zein?
- A) SARE
- B) DORA
- C) DATA
- D) PING

✅ Zuzena: **B**
Pista: Discover, Offer, Request, Ack.

**2.3** Zer da «eremua» (ámbito) DHCPn?
- A) Zerbitzariaren izena
- B) Bezeroaren pasahitza
- C) Zerbitzariak bana ditzakeen helbideen tartea, bere datuekin
- D) Sare-kablearen luzera

✅ Zuzena: **C**

**2.4** Zer gertatzen da sare berean bi DHCP zerbitzari badaude?
- A) Bezeroak bietatik jasotzen du helbide bana
- B) Biak automatikoki itzaltzen dira
- C) Sarea azkarrago dabil
- D) Bezeroak lehenengo erantzuten dionari egiten dio kasu

✅ Zuzena: **D**

**2.5** Zergatik behar du DHCP zerbitzariak IP helbide finkoa?
- A) Berak banatzen dituelako helbideak eta ezin diolako beste bati eskatu
- B) Finkoak azkarragoak direlako
- C) Windows-ek beti eskatzen duelako
- D) Ez du behar

✅ Zuzena: **A**

---

## 3. SSH zerbitzua

**3.1** Zer da SSH?
- A) Fitxategiak kopiatzeko disko bat
- B) Beste makina bateko komandoak gure terminaletik exekutatzeko protokoloa
- C) Web-nabigatzaile bat
- D) Antibirus bat

✅ Zuzena: **B**

**3.2** SSH bidez konektatzean, non exekutatzen dira komandoak?
- A) Gure makinan
- B) Bi makinetan aldi berean
- C) Urruneko makinan
- D) Inon ez

✅ Zuzena: **C**

**3.3** Zein atakan entzuten du SSH zerbitzariak lehenetsita?
- A) 22
- B) 80
- C) 21
- D) 443

✅ Zuzena: **A**

**3.4** Zergatik da SSH segurua Interneten erabiltzeko?
- A) Pasahitzik ez duelako behar
- B) Oso azkarra delako
- C) Windows-en bakarrik dabilelako
- D) Bidean doan guztia zifratuta doalako

✅ Zuzena: **D**

**3.5** Zer da suebakia (firewall)?
- A) Disko gogor bat
- B) Sarean sartzen eta ateratzen den trafikoa aztertu eta zer pasatzen den erabakitzen duen atezaina
- C) Erabiltzaile mota bat
- D) Web-orri bat

✅ Zuzena: **B**

---

## 4. VNC zerbitzua

**4.1** Zertarako erabiltzen da VNC?
- A) Beste ordenagailu baten mahaigaina urrunetik ikusi eta erabiltzeko
- B) IP helbideak banatzeko
- C) Datu-baseak sortzeko
- D) Kopiak egiteko

✅ Zuzena: **A**

**4.2** Ariketan, zein programa instalatu zen Windows zerbitzarian VNC zerbitzari gisa?
- A) Squid
- B) Remmina
- C) TightVNC
- D) WordPress

✅ Zuzena: **C**

**4.3** Windows 10 bezerotik, zein programarekin konektatu ginen VNC zerbitzarira?
- A) gftp
- B) TightVNC Viewer
- C) PowerShell
- D) IIS

✅ Zuzena: **B**

**4.4** Ubuntun, zein VNC bezero instalatu zen terminaletik?
- A) tigervnc-viewer
- B) openssh-server
- C) squid
- D) mysql

✅ Zuzena: **A**

**4.5** VNC zerbitzarira konektatzean, zer eskatzen du?
- A) IP helbide berri bat
- B) Ezer ez
- C) Domeinuaren izena
- D) Pasahitza

✅ Zuzena: **D**

---

## 5. Urruneko saio grafikoak

**5.1** Zer konfiguratu zen ariketa honetan Windows Server zerbitzarian?
- A) Posta elektronikoa
- B) Urruneko saioak eta urruneko mahaigaina
- C) DHCP zerbitzua
- D) Kopien programazioa

✅ Zuzena: **B**

**5.2** Zein aplikazio instalatu zen zerbitzarian eta bi bezeroetan urruneko konexiorako?
- A) AnyDesk
- B) Squid
- C) Moodle
- D) gftp

✅ Zuzena: **A**

**5.3** Ubuntu bezerotik, zein aplikaziorekin konektatu ginen Windows-en urruneko mahaigainera?
- A) Firefox
- B) TightVNC Server
- C) Remmina
- D) Notepad

✅ Zuzena: **C**

**5.4** Windows 10etik zerbitzarira konektatzeko, zein tresna erabili zen AnyDeskez gain?
- A) Komando-gonbita bakarrik
- B) FTP bezeroa
- C) Datu-baseen kudeatzailea
- D) Urruneko mahaigaineko konexioa (Conexión a escritorio remoto)

✅ Zuzena: **D**

**5.5** Urruneko mahaigaina erabili ahal izateko, zer egin behar da zerbitzarian?
- A) Disko berri bat gehitu
- B) Urruneko atzipena gaitu (Acceso remoto)
- C) Zerbitzaria itzali
- D) Suebakia ezabatu

✅ Zuzena: **B**

---

## 6. Baliabideak sarean partekatu

**6.1** Zer da baliabide bat partekatzea?
- A) Zerbitzariko karpeta bat sareko beste ordenagailuetatik erabilgarri jartzea
- B) Fitxategi bat ezabatzea
- C) Ordenagailu bat itzaltzea
- D) Pasahitz bat aldatzea

✅ Zuzena: **A**

**6.2** Zein protokolo erabiltzen dute Windows-ek eta Linux-ek karpetak partekatzeko?
- A) FTP
- B) DNS
- C) SMB
- D) DHCP

✅ Zuzena: **C**

**6.3** Partekatze-baimenak eta NTFS baimenak desberdinak badira, zein aplikatzen du Windows-ek sarean?
- A) Baimen-zabalena
- B) Murriztaileena
- C) Lehenengoa bakarrik
- D) Bat ere ez

✅ Zuzena: **B**

**6.4** Zeini aplikatzen zaizkio partekatze-baimenak (Compartir fitxa)?
- A) Makinan bertan sartzen denari bakarrik
- B) Administratzaileari bakarrik
- C) Inori ez
- D) Sarean sartzen direnei bakarrik

✅ Zuzena: **D**

**6.5** Ariketan, zer jaso zuen Ikasle erabiltzaileak w10en bere karpeta erraz irekitzeko?
- A) Sare-unitate bat (Z:)
- B) Posta-kontu bat
- C) IP helbide finkoa
- D) Webgune bat

✅ Zuzena: **A**

---

## 7. Proxy-cache zerbitzaria

**7.1** Zertarako erabili zen proxy-cache zerbitzaria ariketan?
- A) IP helbideak banatzeko
- B) Kopiak egiteko
- C) Internet atzipena kontrolatzeko
- D) Erabiltzaileak sortzeko

✅ Zuzena: **C**

**7.2** Zein da ariketan erabilitako proxy-cache zerbitzari librea?
- A) Apache
- B) Squid
- C) MySQL
- D) TightVNC

✅ Zuzena: **B**

**7.3** Zer gordetzen zen whiteip.txt fitxategian?
- A) Erabiltzaileen pasahitzak
- B) Ezabatu beharreko fitxategiak
- C) Bezeroen izenak
- D) Baimendutako webguneen IP helbideak

✅ Zuzena: **D**

**7.4** Zer egin behar da bezeroan proxy zerbitzaria erabil dezan?
- A) Sare-ezarpenetan zerbitzaria proxy gisa konfiguratu
- B) Nabigatzailea desinstalatu
- C) Ordenagailua formateatu
- D) Ezer ez, automatikoa da

✅ Zuzena: **A**

**7.5** Zerrendan ez dagoen webgune bat ireki nahi denean, zer gertatzen da?
- A) Azkarrago kargatzen da
- B) Ez da zabaltzen: proxyak blokeatzen du
- C) Zerbitzaria berrabiarazten da
- D) Zerrendara automatikoki gehitzen da

✅ Zuzena: **B**

---

## 8. FTP zerbitzaria

**8.1** Zer da FTP?
- A) Webguneak diseinatzeko programa
- B) Datu-base bat
- C) Fitxategiak sare batetik bidaltzeko eta jasotzeko protokoloa
- D) Antibirus bat

✅ Zuzena: **C**

**8.2** Zein atakatik bidaltzen dira FTPko aginduak?
- A) 21
- B) 22
- C) 80
- D) 3306

✅ Zuzena: **A**

**8.3** Windows Server-en, zeren barruan dago FTP zerbitzua?
- A) Active Directoryren barruan
- B) DHCPren barruan
- C) MySQLren barruan
- D) IIS web-zerbitzariaren barruan

✅ Zuzena: **D**

**8.4** Zer esan nahi du 530 kodeak FTPn?
- A) Fitxategia ondo igo da
- B) Ezin izan da saioa hasi (adibidez, pasahitz okerra)
- C) Zerbitzaria prest dago
- D) Karpeta sortu da

✅ Zuzena: **B**

**8.5** Zein da Ubuntun erabilitako FTP bezero grafikoa?
- A) gftp
- B) Remmina
- C) TightVNC
- D) Squid

✅ Zuzena: **A**

---

## 9. Web-zerbitzaria (IIS)

**9.1** Zer da IIS?
- A) Windows Server-en web-zerbitzaria
- B) Linux banaketa bat
- C) DNS zerbitzari bat
- D) Kopiak egiteko tresna

✅ Zuzena: **A**

**9.2** Ariketaren gakoa: URL bakoitzaren atzean zer dago?
- A) Erabiltzaile bat
- B) Karpeta bat
- C) Datu-base bat
- D) Disko berri bat

✅ Zuzena: **B**

**9.3** IP helbide bakarrean bi webgune daudenean, IISek nola jakiten du zein bidali?
- A) Ausaz aukeratzen du
- B) Beti lehenengoa bidaltzen du
- C) Nabigatzaileak eskatzen duen izenari (ostalari-izenari) begiratuta
- D) Ordua kontuan hartuta

✅ Zuzena: **C**

**9.4** Zer da direktorio birtual bat?
- A) Ezabatutako karpeta bat
- B) Ezkutuko fitxategi bat
- C) Disko gogor berri bat
- D) Webgunetik kanpo dagoen karpeta, webgunearen barruan balego bezala agertzen dena

✅ Zuzena: **D**

**9.5** Zein atakatan entzuten du web-zerbitzariak (HTTP) lehenetsita?
- A) 21
- B) 22
- C) 80
- D) 53

✅ Zuzena: **C**

---

## 10. Moodle

**10.1** Zer da pila bat (web-aplikazio batean)?
- A) Bateria bat
- B) Bata bestearen gainean dauden eta elkarrekin dabiltzan hiru pieza: web-zerbitzaria, PHP eta datu-basea
- C) Fitxategi-zerrenda bat
- D) Kopia mota bat

✅ Zuzena: **B**

**10.2** Zein lengoaiatan dago idatzita Moodle?
- A) PHP
- B) Java
- C) C++
- D) Python

✅ Zuzena: **A**

**10.3** Pilan, zer egiten du PHPk?
- A) Datuak gordetzen ditu
- B) IP helbideak banatzen ditu
- C) Fitxategiak kopiatzen ditu
- D) Aplikazioaren kodea exekutatu eta HTML bihurtzen du

✅ Zuzena: **D**

**10.4** Pilan, zer egiten du MySQL datu-baseak?
- A) Web-orriak bidaltzen ditu
- B) Kodea exekutatzen du
- C) Datuak gordetzen ditu: erabiltzaileak, ikastaroak, notak…
- D) Sarea kontrolatzen du

✅ Zuzena: **C**

**10.5** Nola deitzen zaio IIS eta PHP elkarrekin lotzen dituen loturari?
- A) FastCGI
- B) SMB
- C) DORA
- D) NTFS

✅ Zuzena: **A**

---

## 11. WordPress

**11.1** Zer behar da WordPress zerbitzarian jartzeko, Moodle jarri ondoren?
- A) Beste zerbitzari bat
- B) Pila osoa berriro instalatu
- C) Ezer berririk ez zerbitzarian: pila bera erabiltzen du
- D) Linux instalatu

✅ Zuzena: **C**

**11.2** Zein lengoaiatan dago idatzita WordPress?
- A) PHP
- B) HTML bakarrik
- C) Java
- D) SQL

✅ Zuzena: **A**

**11.3** Zergatik sortzen zaio WordPressi bere datu-basea, Moodlerena erabili beharrean?
- A) Azkarragoa delako
- B) Taulen izenek talka egingo luketelako (biek «users» eta antzekoak dituzte)
- C) MySQLk ez duelako bat baino gehiago onartzen
- D) Ez da behar, datu-base bera erabil dezakete

✅ Zuzena: **B**

**11.4** Zein fitxategitan gordetzen ditu WordPressek datu-basearen erabiltzailea eta pasahitza?
- A) php.ini
- B) index.htm
- C) squid.conf
- D) wp-config.php

✅ Zuzena: **D**

**11.5** Zergatik ez da ataka berririk ireki behar WordPressentzat?
- A) WordPressek ez duelako sarerik behar
- B) IIS bera erabiltzen duenez, 80 ataka berean dagoelako
- C) Suebakia desaktibatuta dagoelako
- D) 22 ataka erabiltzen duelako

✅ Zuzena: **B**

---

## 12. Segurtasun-kopiak

**12.1** Apunteen arabera, noiz da kopia bat benetako kopia?
- A) Egiten den unean
- B) Disko handi batean gordetzean
- C) Berreskuratu arte ez
- D) Egunero egiten bada

✅ Zuzena: **C**

**12.2** Nola deitzen zaio kopia bat balio duen jakiteko fitxategi bat benetan ezabatu eta berreskuratzeari?
- A) Simulakroa
- B) Formateoa
- C) Partekatzea
- D) Eremua

✅ Zuzena: **A**

**12.3** Zein da Windows Server-eko kopien tresnaren komando-lerroko programa?
- A) ipconfig
- B) nslookup
- C) squid
- D) wbadmin

✅ Zuzena: **D**

**12.4** Kopiak egunero bakarrik egin daitezen, zer egin zen?
- A) Kopiak eskuz egin egunero
- B) Kopia programatu (Windows-en zeregin-programatzailean geratzen da)
- C) Zerbitzaria berrabiarazi
- D) Disko bat kendu

✅ Zuzena: **B**

**12.5** Datuak (E:) eta kopiak (F:) makina berean badaude eta makinaren diskoa hondatzen bada, zer gertatzen da?
- A) Kopiak salbatzen ditu datuak
- B) Ezer ez, F: beti seguru dago
- C) Dena galtzen da: datuak eta kopiak
- D) Windows-ek automatikoki konpontzen du

✅ Zuzena: **C**
