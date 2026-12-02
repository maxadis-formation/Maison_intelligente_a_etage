<div align="center">
  <img src="assets/logo.jpg" alt="Logo DomoLight Timer" width="120px" style="border-radius: 18px; border: 2px solid #6E0000; box-shadow: 0 8px 20px rgba(110, 0, 0, 0.22);">
  <br/><br/>
  <p><strong>DOMOLIGHT TIMER</strong> · <em>Maison à Étage · Formation Max_Adis 2026</em></p>
  <h1>Centrale Domotique d'Éclairage avec Minuterie Temporisée</h1>
  <p>
    Pilotage à distance via Bluetooth de l'éclairage intérieur d'une maquette de maison sur deux niveaux<br/>
    (<strong>Rez-de-chaussée &amp; Étage</strong>) avec extinction automatique temporisée (10 secondes).
  </p>
  <p>
    <a href="https://maxadis-domotique-eclairage.vercel.app/#simulateur" target="_blank"><img src="https://img.shields.io/badge/Simulateur_Maison_2_Niveaux-Ouvrir_en_Ligne-6E0000?style=for-the-badge&logo=vercel&logoColor=white" alt="Simulateur Live"></a>
    <a href="docs/Rapport_Projet_Centrale_Domotique_Eclairage_Minuterie.pdf"><img src="https://img.shields.io/badge/Rapport_Officiel_PDF-1.6_Mo-F97316?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Télécharger Rapport PDF"></a>
  </p>
  <p>
    <a href="https://github.com/maxadis-formation/CENTRALE-DOMOTIQUE-ECLAIRAGE-MINUTERIE"><img src="https://img.shields.io/badge/Plateforme-Arduino_Uno-6E0000.svg?style=flat-square" alt="Platform"></a>
    <a href="https://github.com/maxadis-formation/CENTRALE-DOMOTIQUE-ECLAIRAGE-MINUTERIE"><img src="https://img.shields.io/badge/Actionneurs-2x_Relais_&_Lampes_220V-F97316.svg?style=flat-square" alt="Relays"></a>
    <a href="https://github.com/maxadis-formation/CENTRALE-DOMOTIQUE-ECLAIRAGE-MINUTERIE"><img src="https://img.shields.io/badge/Liaison-Bluetooth_HC--05_/_HC--06-991B1B.svg?style=flat-square" alt="Bluetooth"></a>
    <a href="https://github.com/maxadis-formation/CENTRALE-DOMOTIQUE-ECLAIRAGE-MINUTERIE"><img src="https://img.shields.io/badge/App_Mobile-MIT_App_Inventor-E83524.svg?style=flat-square" alt="App Inventor"></a>
    <a href="https://github.com/maxadis-formation/CENTRALE-DOMOTIQUE-ECLAIRAGE-MINUTERIE"><img src="https://img.shields.io/badge/Statut-Terminé_&_Validé-success.svg?style=flat-square" alt="Status"></a>
  </p>
  <br/>
  <img src="assets/vu_exterieur.jpeg" alt="Maquette de la maison intelligente à étage sur deux niveaux" width="82%" style="border-radius: 18px; border: 2px solid #fecaca; box-shadow: 0 12px 30px rgba(110, 0, 0, 0.16);">
</div>

---

## 1. Contexte, Problématique & Objectifs du Système

Aujourd'hui, la domotique est au cœur des maisons intelligentes. Elle vise à améliorer le confort des occupants, à renforcer la sécurité et surtout à réaliser d'importantes économies d'énergie électrique.

> **Problématique centrale :**  
> *« Comment concevoir un système domotique simple, accessible et fiable, qui permette de piloter l'éclairage intérieur sur deux niveaux à distance via smartphone tout en intégrant une extinction automatique temporisée pour éviter le gaspillage ? »*

### Objectifs du Système
* **Contrôle bi-zone indépendant :** Pilotage séparé du Rez-de-chaussée (Lampe 1) et de l'Étage (Lampe 2) en 220V.
* **Minuterie temporisée (10s) :** Extinction automatique après un temps défini (commandes `T` et `U`) pour éliminer tout oubli.
* **Fonctionnement 100 % local :** Liaison Bluetooth HC-05 / HC-06 opérationnelle sans aucune connexion Internet (portée ~10 m).
* **Sécurité galvanique :** Isolation de la puissance 220V via deux modules relais commandés par l'Arduino Uno.

---

## 2. Comment Fonctionne la Centrale Domotique ?

Le système s'articule autour de **3 phases** (Commande mobile, Transmission/Traitement Bluetooth-Arduino, Action sur les relais 220V) :

| Étape | Phase | Description |
| :---: | :--- | :--- |
| **1** | **Connexion Smartphone** | L'utilisateur ouvre l'application Android *« Eclairage avec minuterie »* et s'appaire au module Bluetooth. |
| **2** | **Émission de l'Ordre** | Chaque bouton de l'application envoie un caractère précis (`A`, `B`, `T` pour le Niveau 1 ; `C`, `D`, `U` pour le Niveau 2). |
| **3** | **Réception Bluetooth** | Le module HC-05 / HC-06 reçoit l'octet sans fil et le transmet à l'Arduino Uno via `SoftwareSerial(10, 11)`. |
| **4** | **Allumage / Extinction RDC** | Les trames `'A'` (`ON1`) et `'B'` (`OFF1`) commutent le **Relais 1 (Pin 2)** qui alimente l'éclairage du rez-de-chaussée. |
| **5** | **Allumage / Extinction Étage** | Les trames `'C'` (`ON2`) et `'D'` (`OFF2`) commutent le **Relais 2 (Pin 3)** qui alimente l'éclairage de l'étage supérieur. |
| **6** | **Minuteries Temporisées 10s** | Les trames `'T'` (`Minuterie 1`) et `'U'` (`Minuterie 2`) allument le niveau choisi pendant **10 secondes** puis coupent le relais. |

---

## 3. Nomenclature Matérielle

| Matériel | Rôle & Fonction dans le Projet |
| :--- | :--- |
| **Carte Arduino Uno** | Unité centrale qui décode les commandes Bluetooth et gère les relais ainsi que la temporisation de 10 secondes. |
| **Module Bluetooth HC-05 / HC-06** | Assure la liaison série sans fil locale (portée ~10 m) entre le smartphone Android et l'Arduino. |
| **Modules Relais (x2)** | Jouent le rôle d'interrupteurs commandés isolés pour commuter les deux lampes 220V en toute sécurité. |
| **Lampes LED 220V (x2)** | Assurent l'éclairage intérieur du Niveau 1 (Rez-de-chaussée) et du Niveau 2 (Étage) de la maison. |
| **Douilles électriques (x2)** | Supports de fixation et de raccordement secteur pour les deux lampes LED. |
| **Breadboard (MB-102)** | Plaque d'essai sans soudure pour l'interconnexion des alimentations 5V/GND et des signaux de commande. |
| **Fils de connexion (Jumpers)** | Assurent les liaisons électriques entre l'Arduino, le module Bluetooth et les modules relais. |
| **Smartphone Android** | Interface utilisateur exécutant l'application *« Eclairage avec minuterie »* conçue sous MIT App Inventor. |

<div align="center">
  <img src="assets/composants.png" alt="Photo réelle des matériels : Arduino Uno, breadboard, relais et lampes LED" width="70%" style="border-radius: 14px; border: 1px solid #e2e8f0;">
  <br/><sub><em>Photo réelle des composants électroniques et des 2 lampes LED</em></sub>
</div>

---

## 4. Les Étapes de Réalisation du Projet

<table>
  <tr>
    <td width="50%" valign="top">
      <div align="center">
        <img src="assets/montage_breadboard.png" alt="Étape 1 : Montage électronique" width="100%" style="border-radius: 10px;">
      </div>
      <br/>
      <strong>Étape 1 — Montage Électronique &amp; Câblage des 2 Lampes</strong><br/>
      Interfaçage sur breadboard de la carte Arduino Uno avec le module Bluetooth (broches 10 et 11) et les deux modules relais (broches 2 et 3) commandant les deux douilles et lampes LED 220V.
    </td>
    <td width="50%" valign="top">
      <div align="center">
        <img src="assets/interface_mobile.png" alt="Étape 2 : Interface mobile" width="60%" style="border-radius: 10px;">
      </div>
      <br/>
      <strong>Étape 2 — Création de l'Interface de l'Application</strong><br/>
      Conception visuelle de l'application Android <em>« Eclairage avec minuterie »</em> : bouton d'appairage <em>« Connectez-vous ici »</em>, commandes <code>ON1</code> / <code>OFF1</code> / <code>Minuterie 1</code> pour le 1er niveau et <code>ON2</code> / <code>OFF2</code> / <code>Minuterie 2</code> pour l'étage.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <div align="center">
        <img src="assets/mit_app_inventor_blocks.png" alt="Étape 3 : Blocs MIT App Inventor" width="100%" style="border-radius: 10px;">
      </div>
      <br/>
      <strong>Étape 3 — Blocs MIT App Inventor &amp; Programmation C++</strong><br/>
      Programmation événementielle des blocs <code>BluetoothClient1.SendText</code> envoyant les caractères <code>A</code>, <code>B</code>, <code>T</code>, <code>C</code>, <code>D</code>, <code>U</code> et codage sous Arduino IDE des relais et du timer de 10 secondes (<code>delay(10000)</code>).
    </td>
    <td width="50%" valign="top">
      <div align="center">
        <img src="assets/maquette_vues_completes.png" alt="Étape 4 : Maquette finale" width="100%" style="border-radius: 10px;">
      </div>
      <br/>
      <strong>Étape 4 — Finalisation de la Maison Intelligente à Étage</strong><br/>
      Réalisation de la maquette architecturale sur deux niveaux (rez-de-chaussée et étage supérieur avec balcon gazonné, fenêtres vitrées et toiture tuilée) intégrant l'éclairage intérieur indépendant à chaque niveau.
    </td>
  </tr>
</table>

---

## 5. Jumeau Numérique Interactif & Protocole de Commande

> 🌐 **Tester le simulateur interactif en direct (2 niveaux & minuteries 10s indépendantes) :**  
> [https://maxadis-domotique-eclairage.vercel.app/#simulateur](https://maxadis-domotique-eclairage.vercel.app/#simulateur)

| Zone / Niveau | Bouton Application | Trame Bluetooth | Action Relais Arduino |
| :--- | :--- | :---: | :--- |
| **Niveau 1 — Rez-de-Chaussée (Pin 2)** | `ON1` | `A` | Allume la Lampe 1 (`LOW`) |
| **Niveau 1 — Rez-de-Chaussée (Pin 2)** | `OFF1` | `B` | Éteint la Lampe 1 (`HIGH`) |
| **Niveau 1 — Rez-de-Chaussée (Pin 2)** | `Minuterie 1` | `T` | Allume la Lampe 1 pendant **10s** puis éteint |
| **Niveau 2 — Étage Supérieur (Pin 3)** | `ON2` | `C` | Allume la Lampe 2 (`LOW`) |
| **Niveau 2 — Étage Supérieur (Pin 3)** | `OFF2` | `D` | Éteint la Lampe 2 (`HIGH`) |
| **Niveau 2 — Étage Supérieur (Pin 3)** | `Minuterie 2` | `U` | Allume la Lampe 2 pendant **10s** puis éteint |

### Code Source Arduino (`firmware/CODE_FINAL`)

```cpp
#include <SoftwareSerial.h>

SoftwareSerial mySerial(10, 11); // RX, TX vers module Bluetooth
const int relay1 = 2;            // Relais 1 : Lampe Niveau 1 (RDC)
const int relay2 = 3;            // Relais 2 : Lampe Niveau 2 (Étage)

void setup() {
  pinMode(relay1, OUTPUT);
  pinMode(relay2, OUTPUT);
  digitalWrite(relay1, HIGH); // État initial : Lampe 1 éteinte
  digitalWrite(relay2, HIGH); // État initial : Lampe 2 éteinte
  Serial.begin(9600);
  while (!Serial) {
    ; // Attente de connexion du port série
  }
  Serial.println("DEMARRAGE DU SYSTEME!");
  mySerial.begin(9600);
  mySerial.println("INITIALISATION !");
}

void loop() {
  if (mySerial.available()) {
    char recu1 = mySerial.read();
    Serial.write(recu1);

    if (recu1 == 'A') { // ON 1
      digitalWrite(relay1, LOW);
      digitalWrite(relay2, HIGH);
    }
    if (recu1 == 'B') { // OFF 1
      digitalWrite(relay1, HIGH);
      digitalWrite(relay2, HIGH);
    }
    if (recu1 == 'C') { // ON 2
      digitalWrite(relay1, HIGH);
      digitalWrite(relay2, LOW);
    }
    if (recu1 == 'D') { // OFF 2
      digitalWrite(relay1, HIGH);
      digitalWrite(relay2, HIGH);
    }
    if (recu1 == 'T') { // TIMER 10 secondes (Lampe 1)
      digitalWrite(relay1, LOW);
      digitalWrite(relay2, HIGH);
      delay(10000);
      digitalWrite(relay1, HIGH);
      digitalWrite(relay2, HIGH);
    }
    if (recu1 == 'U') { // TIMER 10 secondes (Lampe 2)
      digitalWrite(relay1, HIGH);
      digitalWrite(relay2, LOW);
      delay(10000);
      digitalWrite(relay1, HIGH);
      digitalWrite(relay2, HIGH);
    }
  }

  if (Serial.available()) {
    mySerial.write(Serial.read());
  }
}
```

### Arborescence du Dépôt

```text
📁 CENTRALE-DOMOTIQUE-ECLAIRAGE-MINUTERIE/
├── 📁 assets/                 # Logo, schémas & photos de la maison à étage
├── 📁 docs/                   # Rapport PDF officiel & cahier des charges
│   └── 📄 Rapport_Projet_Centrale_Domotique_Eclairage_Minuterie.pdf
├── 📁 firmware/               # Code source embarqué Arduino
│   └── 📄 CODE_FINAL
├── 📄 .gitignore              # Fichiers ignorés standard
├── 📄 index.html              # Site web vitrine & simulateur interactif
├── 📄 robots.txt              # Directives d'indexation SEO
├── 📄 sitemap.xml             # Plan de site XML
└── 📄 README.md               # Documentation technique du projet
```

---

## 6. Tests du Système et Validation Fonctionnelle

Au cours des essais, la centrale domotique a commandé sans fil les deux charges électriques 220V (éclairage du rez-de-chaussée et de l'étage) à l'aide de l'application Android et du module Bluetooth. Chaque relais répond instantanément en mode **ON/OFF** ainsi qu'en mode **Minuterie temporisée de 10 secondes**, avec une portée sans fil validée sur une distance d'environ **10 mètres**.

---

## 7. Participants au Projet

Projet conçu et réalisé par l'équipe du **Projet n°12 — Centrale Domotique d'Éclairage** :

| **HM** — HOUNMENOU Martial | **AI** — AGBANRIN Ishola | **HR** — HOUANSOU Régis A. |
| :---: | :---: | :---: |
| **Système Embarqué & Code C++** | **Électronique & Intégration 220V** | **Application Mobile & Maquette** |
| *Centre de Formation Max_Adis* | *Centre de Formation Max_Adis* | *Centre de Formation Max_Adis* |

---

## 8. Foire Aux Questions (FAQ)

<details>
<summary><strong>Qui a conçu et réalisé la Centrale Domotique d'Éclairage avec Fonction Minuterie Temporisée ?</strong></summary>
<p>Ce système domotique et sa maquette de maison intelligente sur deux niveaux ont été entièrement conçus, câblés et programmés par <strong>HOUNMENOU Martial</strong>, <strong>AGBANRIN Ishola</strong> et <strong>HOUANSOU Régis A.</strong> (Projet n°12 — Édition 2026).</p>
</details>

<details>
<summary><strong>Comment fonctionne la minuterie temporisée sur les deux étages de la maquette ?</strong></summary>
<p>L'application Android <strong>« Eclairage avec minuterie »</strong> propose deux modes par niveau : un mode manuel (<code>ON1</code>/<code>OFF1</code> pour le rez-de-chaussée, <code>ON2</code>/<code>OFF2</code> pour l'étage) et un mode temporisé via les boutons <strong>Minuterie 1</strong> (trame <code>T</code>) et <strong>Minuterie 2</strong> (trame <code>U</code>) qui allument l'étage sélectionné pendant <strong>10 secondes</strong> avant de couper automatiquement le relais.</p>
</details>

<details>
<summary><strong>Dans quel centre de formation ce projet a-t-il été développé ?</strong></summary>
<p>Ce projet a été réalisé au <strong>Centre de Formation Professionnelle Max_Adis</strong> situé à <strong>Porto-Novo, Bénin</strong>, dans le cadre de la formation pratique en <strong>Systèmes Embarqués, Domotique, Électronique et Internet des Objets (IoT)</strong> — Édition 2026.</p>
</details>

<details>
<summary><strong>Puis-je consulter le rapport PDF officiel et être accompagné pour un projet similaire ?</strong></summary>
<p><strong>Oui, absolument !</strong> Vous pouvez télécharger le <a href="docs/Rapport_Projet_Centrale_Domotique_Eclairage_Minuterie.pdf">Rapport Officiel PDF du Projet</a> directement dans ce dépôt. Pour tout accompagnement en domotique, électronique ou systèmes embarqués, contactez le Centre <strong>Max_Adis</strong> par WhatsApp au <a href="https://wa.me/2290154116425">+229 01 54 11 64 25</a> ou par email à <a href="mailto:maxadisorg@gmail.com">maxadisorg@gmail.com</a>.</p>
</details>

---

## 9. Support Technique & Contact

<table>
  <tr>
    <td width="33%" valign="top">
      <strong>Centre Max_Adis</strong><br/><br/>
      Centre d'excellence et d'innovation pratique basé à Porto-Novo. Max_Adis forme aux technologies d'avenir : <strong>Domotique, Systèmes Embarqués, IoT, Robotique et Électronique</strong>.<br/><br/>
      <em>« Crée et contrôle tes propres systèmes intelligents. »</em>
    </td>
    <td width="33%" valign="top">
      <strong>Besoin d'Aide ?</strong><br/><br/>
      Vous réalisez un projet domotique similaire ou souhaitez concevoir une maquette intelligente sur mesure ?<br/><br/>
      📧 <a href="mailto:maxadisorg@gmail.com">maxadisorg@gmail.com</a><br/>
      📞 <a href="tel:+2290154116425">+229 01 54 11 64 25</a>
    </td>
    <td width="33%" valign="top">
      <strong>Code Source &amp; Docs</strong><br/><br/>
      Projet documenté et open-source : code Arduino (C++), blocs MIT App Inventor, photos de la maquette et rapport PDF.<br/><br/>
      🔗 <a href="https://github.com/maxadis-formation/CENTRALE-DOMOTIQUE-ECLAIRAGE-MINUTERIE">Dépôt GitHub Officiel</a>
    </td>
  </tr>
</table>

<div align="center">
  <br/>
  <sub><strong>Centrale Domotique d'Éclairage avec Fonction Minuterie Temporisée — Maison Intelligente à Étage</strong><br/>
  HOUNMENOU Martial · AGBANRIN Ishola · HOUANSOU Régis A. · Édition 2026 · Centre de Formation Max_Adis · Porto-Novo, Bénin</sub>
</div>
