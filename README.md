# blunderCA

Die CA wurde aufgesetzt indem das Playbook ausgeführt wurde

``` ansible-playbook deployment.yml -i inventory.ini  --ask-become --ask-vault-pass ```



Die folgenden Schritte wurden nacheinenader vorgenommen um die Maßnahmen (siehe Concept) umzusetzen

## SYS.1.1.A1

Anpassung des ssh-daemon (/etc/ssh/sshd_config):

- PermitRootLogin no
- PasswordAuthentication no
- PubkeyAuthentication yes

Anpassung / Sicherstellung der Zugriffsrechte auf die CA secrets (step-ca/secrets/*)

``` chmod 600 ./step-ca/secrets/* ```

um hier den Zugriff auf das Passwort weiter einzuschränken (dieses liegt jedoch noch im Klartext vor, es wäre zu prüfen ob ein Betrieb möglich ist mit einem verschlüsselten Passwort) 

sowie Extraktion des privaten Schlüssel an einen "sicheren" Ort (hierbei wurde sichergestellt, dass das root Zertifikat bereits existiert

``` openssl x509 -in ./step-ca/certs/root_ca.crt -text -noout ```

- wichtig ist hier die Gültigkeitsdauer (Standard 10 Jahre), da der private Schlüssel (der root CA) benötigt wird ein neues Zertifikat auszustellen
- Client Zertifiakte werden mit dem privaten Schlüssel der intermediate CA (Cart und Schlüssel sind vorhanden und verbleiben bei der CA) signiert

## SYS.1.1.A5

nicht verwendete Schnittstellen wurden zunächst über den Network Manager identifiziert 

``` ip a ```

und anschließend mit dem Link State "Down" wurde diese Schnittstellen von der Network Manager Verwaltung entbunden, bspw. für eth0:

``` /etc/NetworkManager/conf.d/10-unmanage-eth0.conf --> unmanaged-devices=interface-name:eth0 ```

- somit steht das Interface nicht mehr zur Verfügung und wird durch den Network Manager nicht mehr bereitgestellt, wenn eine Anbindung erfolgt

## SYS.1.1.A19

Es wurden alle ausgehenden und alle eingehende Verbindungen mittels iptables blockiert, außer ingress Verbindungen auf den Ports 443, 80 sowie zustandsbehaftet bereits etablierte Verbindungen.
```
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -i wlan0 -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -i wlan0 -p tcp --dport 443 -j ACCEPT
sudo iptables -P INPUT DROP
sudo iptables -P OUTPUT DROP
```

Diese Regeln wurden anschließend mittels iptables-persistent abgespeichert 

``` sudo netfilter-persistent save ```

- nur bei Bedarf wird die Output Chain wieder freigegeben (prüfen ob dies für die HTTP-01 Challenge benötigt wird?)
- Docker läuft aktuell noch im root mode und kann die Iptables Regeln ändern, dies könnte man anpassen im iptables deamon

```
/etc/docker/daemon.json -->
{
  "iptables": false,
  "ip6tables": false
}
```
