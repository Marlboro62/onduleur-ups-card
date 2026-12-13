<p>
  ☕ <strong>Si cette carte vous est utile, vous pouvez soutenir le projet :</strong>
</p>

<div style="white-space: nowrap; line-height: 0;">
  <a
    href="https://www.buymeacoffee.com/Marlboro62"
    target="_blank"
    rel="noopener noreferrer"
    style="display: inline-block; text-decoration: none; vertical-align: middle;"
  ><img
    src="https://img.buymeacoffee.com/button-api/?text=Offrir%20un%20caf%C3%A9&emoji=%E2%98%95&slug=Marlboro62&button_colour=FF5F5F&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00"
    alt="Offrir un café sur Buy Me a Coffee"
    height="45"
    style="display: block; border: 0;"
  ></a>&nbsp;&nbsp;<a
    href="https://ko-fi.com/M4M2QL45X"
    target="_blank"
    rel="noopener noreferrer"
    style="display: inline-block; text-decoration: none; vertical-align: middle;"
  ><img
    src="https://storage.ko-fi.com/cdn/kofi6.png?v=6"
    alt="Soutenir le projet sur Ko-fi"
    height="45"
    style="display: block; border: 0;"
  ></a>
</div>

# Carte Onduleur UPS

[![Release](https://img.shields.io/github/v/release/Marlboro62/onduleur-ups-card)](https://github.com/Marlboro62/onduleur-ups-card/releases)
[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://hacs.xyz/)
[![Marketplace Default](https://img.shields.io/badge/Marketplace-Default-41BDF5.svg)](https://www.home-assistant.io/integrations/marketplace/)
[![Licence](https://img.shields.io/github/license/Marlboro62/onduleur-ups-card)](LICENSE)
[![Home Assistant 2024.1+](https://img.shields.io/badge/Home%20Assistant-2024.1%2B-41BDF5.svg)](https://www.home-assistant.io/)

[![CI](https://img.shields.io/github/actions/workflow/status/Marlboro62/onduleur-ups-card/release.yml?branch=main&label=CI)](https://github.com/Marlboro62/onduleur-ups-card/actions/workflows/release.yml)
[![Activité des commits](https://img.shields.io/github/commit-activity/y/Marlboro62/onduleur-ups-card)](https://github.com/Marlboro62/onduleur-ups-card/commits/main)
[![Forum HACF](https://img.shields.io/badge/forum-HACF-green.svg)](https://forum.hacf.fr/t/84944)

Carte Lovelace pour Home Assistant qui affiche l'état d'un **onduleur (UPS)** : batterie et autonomie, charge et puissance, tensions, plage secteur acceptée, prises pilotables et alerte en cas de coupure.

Elle est conçue pour l'intégration **[Network UPS Tools (NUT)](https://www.home-assistant.io/integrations/nut/)** et fonctionne donc avec toutes les marques que NUT prend en charge : **Eaton, APC, CyberPower, Riello, Legrand, Salicru, Infosec**, etc. Pour une autre intégration, chaque capteur peut être choisi à la main.

Elle a le même style que la [Carte Enedis Linky New](https://github.com/Marlboro62/content-card-linky-new), mais elle est **indépendante** : type `custom:onduleur-ups-card`, ressource à part.

🎮 **[Essayer la démo en ligne](https://marlboro62.github.io/onduleur-ups-card/docs/demo.html)** : la vraie carte avec des données simulées, sans installer Home Assistant.

| Secteur (sombre) | Clair | Coupure, batterie faible |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/onduleur-ups-card/main/images/eaton-sombre.png" alt="Secteur" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/onduleur-ups-card/main/images/eaton-clair.png" alt="Clair" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/onduleur-ups-card/main/images/sur-batterie.png" alt="Sur batterie" width="300"> |

*Aperçus avec les valeurs d'un Eaton 3S 850 reproduites.*

## Ce que la carte affiche

- **En-tête** : nom, modèle, fabricant et micrologiciel de l'appareil, et un **badge d'état** traduit (Secteur, Sur batterie, Batterie faible, En charge, Surcharge, Batterie à remplacer, Bypass…).
- **Batterie** : charge en %, **autonomie** lisible (« 33 min 39 s » au lieu de « 2 019 s ») et repère du seuil de batterie faible.
- **Charge** : % de charge et **puissance en W**. Sans capteur de puissance réelle, elle est estimée à partir de la puissance nominale et marquée « ≈ ».
- **Mesures** : tension d'entrée et de sortie (avec la valeur nominale), fréquence, tension de batterie, température, selon ce que l'onduleur remonte.
- **Plage secteur acceptée** : les seuils de bascule sur batterie (ex. 184 V / 264 V), avec la tension actuelle.
- **Prises** : les groupes de prises pilotables (interrupteurs NUT) avec un bouton marche/arrêt.
- **Informations** : chimie de la batterie, type d'onduleur, bip, délais d'arrêt et de redémarrage.
- **Alerte** bien visible quand l'onduleur passe sur batterie (avec l'autonomie restante), en cas de surcharge ou quand la batterie est à remplacer.

Les éléments dont l'onduleur ne fournit pas la mesure sont simplement masqués.

## Installation

### Avec HACS (recommandé)

1. Dans HACS, cherchez **Carte Onduleur UPS** et installez-la.
2. Rechargez la page (Ctrl+F5).

Si la carte n'apparaît pas encore dans la recherche de HACS, ajoutez le dépôt à la main : menu **⋮** → **Dépôts personnalisés**, adresse `https://github.com/Marlboro62/onduleur-ups-card`, type **Tableau de bord** (Dashboard), puis cherchez **Carte Onduleur UPS**.

### Manuellement

1. Téléchargez [`onduleur-ups-card.js`](https://raw.githubusercontent.com/Marlboro62/onduleur-ups-card/main/onduleur-ups-card.js) (clic droit → Enregistrer sous) et copiez-le dans `/config/www/`.
2. **Paramètres → Tableaux de bord → ⋮ → Ressources → Ajouter une ressource** :
   - URL : `/local/onduleur-ups-card.js`
   - Type : **Module JavaScript**
3. Rechargez la page (Ctrl+F5).

## Configuration

Avec un seul onduleur NUT, rien à configurer :

```yaml
type: custom:onduleur-ups-card
```

La carte prend le premier onduleur de l'intégration NUT. S'il y en a plusieurs, choisissez l'appareil dans l'**éditeur visuel** (champ `device`).

| Option | Rôle | Défaut |
| --- | --- | --- |
| `device` | Appareil de l'onduleur (intégration NUT) | le premier trouvé |
| `title` | Titre de la carte | nom de l'appareil |
| `show_details` | Afficher la plage secteur et les informations | `true` |
| `theme` | `v2` (bleu nuit MyElectricalData), `auto` (clair ou sombre selon HA), `ha` (thème Home Assistant) | `v2` |
| `entities` | Capteurs choisis à la main (voir ci-dessous) | — |

### Détection des capteurs

La carte retrouve les capteurs de l'appareil d'après leur clé NUT, puis d'après leur nom d'entité, **en anglais comme en français**. Les noms d'entités renommés à la main sont donc reconnus tant qu'ils gardent leur fin habituelle (`…_charge_de_la_batterie`, `…_battery_charge`…).

Si un capteur n'est pas reconnu, ou pour un onduleur qui ne passe pas par NUT, indiquez-le dans `entities:` :

```yaml
type: custom:onduleur-ups-card
title: Onduleur bureau
entities:
  battery_charge: sensor.mon_ups_batterie
  runtime: sensor.mon_ups_autonomie
  load: sensor.mon_ups_charge
  status: sensor.mon_ups_etat
```

| Clé | Capteur |
| --- | --- |
| `status_raw` | Code d'état NUT (`OL`, `OB LB`…) |
| `status` | État en clair (`Online`, `On Battery`…) |
| `battery_charge` | Charge de la batterie (%) |
| `battery_low` | Seuil de batterie faible (%) |
| `runtime` | Autonomie (s, min ou h) |
| `load` | Charge de l'onduleur (%) |
| `realpower` | Puissance réelle (W) |
| `realpower_nominal` | Puissance réelle nominale (W) |
| `power_nominal` | Puissance nominale (VA) |
| `input_voltage`, `output_voltage` | Tensions d'entrée et de sortie |
| `output_voltage_nominal` | Tension de sortie nominale |
| `input_frequency`, `output_frequency`, `output_frequency_nominal` | Fréquences |
| `battery_voltage` | Tension de la batterie |
| `temperature` | Température de l'onduleur ou de la batterie |
| `transfer_low`, `transfer_high` | Seuils de bascule sur batterie |
| `chemistry`, `type`, `beeper` | Chimie, type d'onduleur, état du bip |
| `delay_shutdown`, `delay_start` | Délais d'arrêt et de redémarrage |

Un exemple complet est dans [`exemples/carte-onduleur.yaml`](https://github.com/Marlboro62/onduleur-ups-card/blob/main/exemples/carte-onduleur.yaml).

> Beaucoup de capteurs NUT (autonomie, seuils, délais…) sont des capteurs de **diagnostic**, parfois **désactivés par défaut**. Pour qu'ils apparaissent sur la carte, activez-les dans **Paramètres → Appareils → votre onduleur**.

## Support

Questions et problèmes : uniquement via les [issues GitHub](https://github.com/Marlboro62/onduleur-ups-card/issues).

## Voir aussi

- [Carte Enedis Linky New](https://github.com/Marlboro62/content-card-linky-new) · [Carte Linky Appareils](https://github.com/Marlboro62/linky-appareils-card) · [Carte Linky Solaire](https://github.com/Marlboro62/linky-solaire-card)

## Licence

AGPL-3.0 ([LICENSE](LICENSE)). Les versions publiées avant le 12/12/2026 restent sous licence MIT.

## Nom du projet et forks

Ce dépôt est la seule source officielle de **Carte Onduleur UPS** (releases, HACS, support),
maintenu par [Marlboro62](https://github.com/Marlboro62).

La licence AGPL-3.0 autorise à copier, modifier et redistribuer le code, à condition de rester sous AGPL-3.0, de publier le code source de la version modifiée (y compris pour un service accessible par le réseau) et de conserver les mentions de copyright. Si vous publiez une version modifiée :

- gardez les mentions de copyright du fichier [`LICENSE`](https://github.com/Marlboro62/onduleur-ups-card/blob/main/LICENSE) (© Marlboro62) ;
- **donnez-lui un autre nom** et d'autres types de carte (`custom:onduleur-ups-card` sont ceux de ce dépôt) :
  Home Assistant ne peut pas charger deux cartes du même type, et personne ne doit confondre les deux versions dans HACS ;
- ne la présentez pas comme la version officielle et n'orientez pas vers ce dépôt les demandes
  de support qui concernent votre version.

Une correction ou une idée ? Les **pull requests** et les **issues** sont les bienvenues ici :
elles profitent à tous les utilisateurs.
