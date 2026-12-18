# Fronius Flow Card

An energy-flow card for Home Assistant, built for Fronius installations: the inverter sits in the middle and is linked to the solar panels, the home, the grid and the battery. Animated dots show where the power flows, and each ring fills up with the power (or the battery's state of charge).

<p align="center">
  <img src="images/charging.svg" alt="Sunny day: solar power feeds the home, charges the battery and the surplus goes to the grid" width="560">
</p>

<table>
  <tr>
    <td align="center" width="50%"><b>Evening: the battery discharges</b><br><sub>the last lit segment turns orange and pulses</sub></td>
    <td align="center" width="50%"><b>Night: grid import, battery at rest</b><br><sub>moon and stars, nothing pulses</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="images/discharging.svg" alt="Evening: the battery discharges" width="400"></td>
    <td align="center" width="50%"><img src="images/night.svg" alt="Night: grid import, battery at rest" width="400"></td>
  </tr>
  <tr>
    <td align="center" width="50%"><b>Without a battery: greyed out</b><br><sub>default</sub></td>
    <td align="center" width="50%"><b>Without a battery: compact layout</b><br><sub><code>show_missing_battery: false</code></sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="images/no-battery-greyed.svg" alt="Without a battery, greyed out" width="400"></td>
    <td align="center" width="50%"><img src="images/compact.svg" alt="Without a battery, compact layout" width="400"></td>
  </tr>
</table>

<sub>All previews are animated: the dots follow the power flows, and the battery ring shows whether it charges (next segment pulses green) or discharges (last segment pulses orange).</sub>

[![Open your Home Assistant instance and show the Fronius Flow Card in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=tsrz&repository=fronius-flow-card)

*Version française plus bas.*

## Features

- **Zero configuration for most setups**: the entities of the official **Fronius** integration, of **Fronius Modbus** and of **Solcast PV Forecast** are detected automatically.
- **Visual editor**: every entity can be replaced from the card editor; the detected one is shown under each field.
- Works **with or without a battery**: without one, the battery is shown greyed out, or removed with the grid at the bottom centre (`show_missing_battery: false`).
- **Home consumption** comes from the Fronius "load" sensor, or is computed (solar + grid + battery) when none is available.
- **Night illustration**: a moon and stars replace the sun once the sun has set and the production is under 5 W (`night_icon: false` to turn it off).
- **Battery direction at a glance**: while the battery charges, the next segment of its ring pulses green; while it discharges, the last lit segment turns orange and pulses. Nothing moves when it is idle.
- **Brightness or solar radiation** (`lux_entity`): accepts both illuminance (`lx`) and irradiance (`W/m²`) sensors — the unit is read from the sensor and the label adapts automatically (*Brightness* / *Solar radiation*).
- Optional lines: energy produced today, Solcast forecast left today, expected solar peak, brightness or solar radiation.
- English and French, following the Home Assistant language.
- Click any element to open its history.

## Requirements

**Required**

- **Home Assistant 2024.8** or newer.
- **Power sensors for your installation**, at least the solar power. The easiest way is one of these integrations, whose entities the card finds on its own:
  - **Fronius** (built-in integration, Solar API — enable *Solar API* in the inverter's web interface), or
  - **Fronius Modbus** (custom integration, available in the Marketplace).

  Any other power sensors (W or kW) work too: just select them in the card editor.

**Optional**

- **Solcast PV Forecast** (custom integration): shows the forecast left today and the expected solar peak.
- **A "produced today" energy sensor** (kWh or Wh): see the tip below for recent GEN24 inverters.
- **A brightness or solar radiation sensor** (`lx` or `W/m²`), if you want that line.
- A **battery** connected to the inverter: without one, the battery is greyed out or hidden.

No other card (card-mod, etc.) is needed.

### Inverter Modbus settings (only for the Fronius Modbus integration)

Not needed with the built-in **Fronius** integration, which uses the Solar API. If you choose **Fronius Modbus**, open the inverter's web interface (its IP address in a browser), then go to **Communication → Modbus**:

![Modbus settings of a Fronius GEN24 inverter (French interface)](images/modbus-settings-fr.jpg)

| Setting | Value |
|---|---|
| **Mode** | **TCP server**: Home Assistant reads the inverter over the network |
| **Modbus port** | **502** (use the same port in the integration) |
| **Meter address offset** | **200** (default, expected by the integration) |
| **SunSpec Model Type** | **int + SF**: with *float*, the registers move and the values read are wrong |
| **Allow control** | Only if you want Home Assistant to **control** the inverter (battery charge/discharge automations). The card only reads, so it works with this option off. |
| **Limit control** | Optional: restricts control to one IP address (your Home Assistant's). Safer, but control stops working if that address changes. |

Save. Do **not** click *Reset Modbus API control* in normal use: it cancels any command in progress and puts the inverter back in automatic mode.

## Installation

### Marketplace / HACS

The card is in the default catalog.

1. Click the button below, or open **Settings → Marketplace** (HACS on Home Assistant 2026.10 and older) and search for **Fronius Flow Card**.

   [![Open your Home Assistant instance and show the Fronius Flow Card in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=tsrz&repository=fronius-flow-card)

2. Download it, then reload your browser.
3. Add the *Fronius Flow Card* to a dashboard.

### Manual

1. Download `fronius-flow-card.js` from the latest release and copy it to `/config/www/`.
2. **Settings → Dashboards → ⋮ → Resources → Add**: URL `/local/fronius-flow-card.js`, type *JavaScript module*.
3. Reload your browser.

## Usage

Add the card from the dashboard editor (search for *Fronius Flow Card*), or in YAML:

```yaml
type: custom:fronius-flow-card
```

That's all if your entities are detected. Otherwise, set them in the visual editor or in YAML:

```yaml
type: custom:fronius-flow-card
solar_entity: sensor.solarnet_power_photovoltaics
grid_entity: sensor.solarnet_power_grid
battery_entity: sensor.solarnet_power_battery
soc_entity: sensor.battery_state_of_charge
today_entity: sensor.pv_energy_today
remaining_entity: sensor.solcast_pv_forecast_forecast_remaining_today
peak_time_entity: sensor.solcast_pv_forecast_peak_time_today
peak_power_entity: sensor.solcast_pv_forecast_peak_forecast_today
lux_entity: sensor.outdoor_illuminance  # or a solar radiation sensor in W/m²
```

### Options

| Option | Default | Description |
|---|---|---|
| `solar_entity` | detected | Solar (PV) power. |
| `grid_entity` | detected | Grid power, **positive = import**, negative = export. |
| `grid_import_entity` / `grid_export_entity` | detected | Use these two instead of `grid_entity` if your grid power is split. |
| `battery_entity` | detected | Battery power, **positive = discharge**, negative = charge. |
| `battery_charge_entity` / `battery_discharge_entity` | detected | Use these two instead of `battery_entity` if your battery power is split. |
| `soc_entity` | detected | Battery state of charge (%). |
| `home_entity` | detected | Home consumption. When missing, it is computed as solar + grid + battery. |
| `today_entity` | detected | Energy produced today (kWh or Wh). |
| `remaining_entity` | detected | Solcast forecast left today. |
| `peak_time_entity` / `peak_power_entity` | detected | Solcast expected peak time and power. |
| `lux_entity` | — | Optional brightness (`lx`) or solar radiation (`W/m²`) sensor (unit and label adapt automatically). |
| `auto_detect` | `true` | Fill the missing entities automatically. Set `false` to use only the ones you configured. |
| `invert_grid` / `invert_battery` | `false` | Invert the sign if your sensor uses the opposite convention. |
| `show_missing_battery` | `true` | Without a battery, show it greyed out. Set `false` for a 3-element layout with the grid at the bottom centre. |
| `night_icon` | `true` | At night (sun below the horizon, `sun.sun`, and production under 5 W), show a moon and stars instead of the sun. |
| `inverter_logo` | `true` | Show the small Fronius logo on the inverter drawing. |
| `inverter_label` | empty | Short text written on the inverter (e.g. `PRIMO`). |
| `solar_max` / `home_max` / `grid_max` | 5000 / 10000 / 10000 | Power (W) that fills the whole ring. |
| `min_flow` | `20` | Below this power (W), no flow is shown. |

Power sensors in W or kW and energy sensors in Wh or kWh are converted automatically.

### Tip: "energy produced today"

Recent Fronius inverters (GEN24) don't provide a daily energy sensor. Create one with a **Utility Meter** helper (daily cycle) on your PV energy sensor, or with the **Integral** helper on the PV power sensor, then select it as `today_entity`. Without it, the card shows the Solcast forecast left today instead.

---

## Version française

Une carte de flux d'énergie pour Home Assistant, pensée pour les installations Fronius : l'onduleur au centre, relié aux panneaux solaires, à la maison, au réseau et à la batterie.

- **Sans configuration** dans la plupart des cas : les entités des intégrations **Fronius** (officielle), **Fronius Modbus** et **Solcast** sont détectées automatiquement.
- **Éditeur visuel** : chaque entité peut être remplacée ; celle qui a été détectée est indiquée sous chaque champ.
- Fonctionne **avec ou sans batterie** : sans batterie, elle est affichée en grisé, ou retirée avec le réseau en bas au centre (`show_missing_battery: false`).
- **Consommation de la maison** : capteur « charge » de Fronius, ou calculée (solaire + réseau + batterie).
- **Illustration de nuit** : une lune et des étoiles remplacent le soleil une fois le soleil couché et la production sous 5 W (`night_icon: false` pour la désactiver).
- **Sens de la batterie d'un coup d'œil** : en charge, le segment suivant de son anneau pulse en vert ; en décharge, le dernier segment allumé devient orange et pulse. Rien ne bouge au repos.
- **Luminosité ou ensoleillement (`lux_entity`)** : accepte aussi bien un capteur d'éclairement (`lx`) qu'un capteur d'irradiance solaire (`W/m²`, ex. station météo Ecowitt) — l'unité est lue sur le capteur et le libellé s'adapte automatiquement (*Luminosité* / *Ensoleillement*).
- Lignes facultatives : production du jour, prévision restante Solcast, pic solaire prévu, luminosité (`lx`) ou ensoleillement (`W/m²`).
- En français ou en anglais, selon la langue de Home Assistant.

**Prérequis** :
- *Obligatoire* : **Home Assistant 2024.8** ou plus récent, et des capteurs de puissance pour votre installation, au minimum la puissance solaire. Le plus simple : l'intégration **Fronius** (intégrée à HA, avec *Solar API* activée sur l'onduleur) ou **Fronius Modbus** (Marketplace), dont les entités sont détectées automatiquement. Tout autre capteur de puissance (W ou kW) fonctionne en le choisissant dans l'éditeur.
- *Facultatif* : **Solcast PV Forecast** (prévision restante et pic solaire prévu), un capteur d'**énergie produite aujourd'hui**, un capteur de **luminosité** (`lx`) ou d'**ensoleillement** (`W/m²`), une **batterie**.
- Aucune autre carte n'est nécessaire.

**Réglages Modbus de l'onduleur** (seulement pour l'intégration Fronius Modbus ; inutile avec l'intégration Fronius officielle, qui passe par la Solar API) : ouvrir l'interface web de l'onduleur (son adresse IP dans un navigateur), puis le menu **Communication → Modbus** (capture ci-dessus) :
- **Mode** : **Serveur TCP** ;
- **Port Modbus** : **502** (le même que dans l'intégration) ;
- **Adresse du compteur offset** : **200** (valeur par défaut, attendue par l'intégration) ;
- **SunSpec Model Type** : **int + SF** (avec *float*, les valeurs lues sont fausses) ;
- **Autoriser la commande** : seulement pour **piloter** l'onduleur depuis Home Assistant (automatisations de charge ou décharge de la batterie). La carte ne fait que lire : elle fonctionne sans ;
- **Limiter la commande** : facultatif, réserve la commande à une seule adresse IP (celle de Home Assistant). Plus sûr, mais la commande cesse de fonctionner si cette adresse change.

Enregistrer. Ne **pas** cliquer sur *Réinitialiser le contrôle Modbus API* en temps normal : cela annule les commandes en cours et remet l'onduleur en mode automatique.

**Installation** : la carte est dans le catalogue officiel. Cliquer sur le bouton ci-dessous, ou ouvrir *Paramètres → Marketplace* et chercher **Fronius Flow Card** ; la télécharger, recharger le navigateur, puis ajouter la carte *Fronius Flow Card* au tableau de bord.

[![Ouvrir la Fronius Flow Card dans le Marketplace de votre Home Assistant.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=tsrz&repository=fronius-flow-card)

**Conventions de signe** : réseau positif = achat ; batterie positive = décharge. Les options `invert_grid` et `invert_battery` inversent le signe si besoin.

---

## Disclaimer

This is a community project. It is **not affiliated with, endorsed by or supported by Fronius International GmbH**. "Fronius" and the Fronius logo are trademarks of their owner; they are used here only to identify compatible hardware, and the logo can be hidden with `inverter_logo: false`. The battery drawing is generic.

## License

[MIT](LICENSE)
