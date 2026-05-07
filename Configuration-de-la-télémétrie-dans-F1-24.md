# Configuration de la télémétrie dans F1 24
### Différents réglages du "Telemetry Settings -> UDP Telemetry"



![](https://www.simrig.se/documentation/_images/telemetry-settings5.png)


_Pas besoin de paramètré "PERIPHERALS" car ce n'est pas lié au telemetrie. Cela sert à piloter du hardware externe spécifique (leds sur volant, écran spécifique,...)._


#### UDP Telemetry:

Si activé, le jeu envoie des paquets UDP contenant la télémétrie.


#### UDP Broadcast Mode:

Off -> envoie vers une IP spécifique.
On -> Broadcast réseau (ex. plusieurs appareils qui écoutent en même temps).


#### UDP IP Address:

IP de la machine qui reçoit les données.


#### UDP Port:

Port réseau utilisé pour envoyer les paquets.


#### UDP Send Rate:

Fréquence d'envoi des paquets (en Hertz)
Plus le paramètre est élevé, plus les paquets sont lourds (mais plus précis.)
20 Hz est le paramètre standard.


#### UDP Format:

Définie la version du protocole de données.


#### Your Telemetry:

Restricted -> Données limitées (en partie online, plus sécurisé)
Public -> Toutes les données disponible


#### Show player names:

Affiche ou non les noms des joueurs dans les données.




## Bibliographie
[data_output_telemetryf124.pdf](https://github.com/user-attachments/files/27487516/data_output_telemetryf124.pdf)


* [SIMRIG Documentation](https://www.simrig.se/documentation/control-center/game-setup/f1-2024-console.html)
Information réglage "Telemetry Settings" 


* [Forum officiel d'EA Sport](https://forums.ea.com/discussions/f1-24-general-discussion-en/f1-24-udp-specification/8369125)
Différents types de datas que l'on peut extraire du jeu f124.


* [TeamTelemetry](https://www.teamtelemetry.de/team-telemetry/)
Exemples d'interface d'une application de telemetrie.


* [MacManley/f1-24-udp](https://github.com/MacManley/f1-24-udp)
Informations sur les commandes spécifiques à f124, exemple de structure,...