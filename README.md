# Blueprints Home Assistant

## Poêle à bois : baisser la parallèle de la courbe de chauffe

[![Importer le blueprint dans Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FGranduche%2FHA-chaudiere%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fpoele%2Fbaisse_parallele_courbe_chauffe.yaml)

Quand un poêle à bois chauffe la maison, la chaudière ne le voit pas et continue
d'envoyer de l'eau chaude dans les radiateurs. Ce blueprint baisse la parallèle
(niveau) de la courbe de chauffe quand une pièce dépasse un seuil, puis remet la
valeur normale quand elle refroidit.

Conçu pour une chaudière Viessmann pilotée par [OptoV](https://github.com/gismo2004/optov),
il fonctionne avec n'importe quelle entité `number`.

### Réglages

| Groupe | Réglage | Par défaut |
|---|---|---|
| Capteurs | Sonde de température intérieure | — |
| | Entité de la parallèle (`number`) | — |
| | Interrupteur d'activation (optionnel) | aucun |
| Températures | Seuil | 21 °C |
| | Hystérésis (retour sous seuil − hystérésis) | 0,5 °C |
| Parallèle | Parallèle normale | 0 K |
| | Baisse (X degrés) | 5 K |
| | Parallèle minimale | −13 K |
| Temporisation | Délai de confirmation | 10 min |
| | Vérification périodique (et son activation) | toutes les 30 min, activée |
| | Attente après démarrage de HA | 2 min |
| Journal | Noter chaque changement | oui |

### Fonctionnement

- La valeur n'est écrite que si elle doit changer, pour ménager l'EEPROM de la régulation.
- Si la sonde ou l'entité de la parallèle est indisponible, rien n'est fait.
- La vérification périodique rattrape un changement manqué.

### Installation manuelle

Copier le fichier dans `config/blueprints/automation/poele/`, puis recharger les blueprints
(**Paramètres → Automatisations → Blueprints**).
