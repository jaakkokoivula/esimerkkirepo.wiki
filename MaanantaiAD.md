# Käyttöjärjestelmä
Käyttöjärjestelmänä on Windows 2019 Server 64 bit ja siihen asennettiin graafinen käyttöliittymä. Maa-asetukset Finnish ja näppäimistö Finland.

## Verkko-asetukset

| Asetus | Arvo |
|---|---|
Konenimi (host) | MaanantaiAD
Toimialue (domain) | maanantai.intra
NetBIOS-toimialue | MAANANTAI
IP-osoite | 192.168.196.70 /24
Reititin (default gateway) | 192.168.196.2
Ensisijainen DNS-palvelin | 127.0.0.1

# Palvelinroolit
Palvelimeen asennettiin seuraavat roolit:
* Active Directory Directory Services (ADDS)
* DNS Server

Roolien asennuksen yhteydessä lisättiin niihin liittyvät hallintatyökalut.

Roolien lisäysasetukset on määritelty seuraavassa XML-tiedostossa:

AD:n asetukset ilmenevät seuraavasta skriptistä, jolla voidaan suorittaa konfigurointi uudelleen:

``` powershell
#
# Windows Powershell script for AD DS Deployment
#
Import-Module ADDSDeployment
Install-ADDSForest `
 -CreateDnsDelegation:
 -DatabasePath "C:\Windows\NTDS" `
 -DomainMode "WinTreshold" ` 
 -DomainName "maanantai.intra" `
 -
```

## DNS-palvelin
AD:n asennus lisää automaattisesti DNS-roolin ja tekee tarvittavat vyöhykkeet (zone) ja auktorisoi DNS-palvelimen AD-palveluun.
DNS forwarders -palvelimet määritellään käsin. VMWare-ympäristössä ensimmäinen Forwarder-palvelin on VMWaren DNS-palvelin `192.168.196.2`



