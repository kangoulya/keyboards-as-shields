# CONTEXT.md — Wiki Partagé Multi-Agents
## Atlas / KanGouLya / Dar Hamadi
### Dernière mise à jour : Avril 2026

Ce fichier est la mémoire partagée entre toutes les instances IA (Claude, Gemini, Grok, Perplexity, Mistral).
Il doit être lu en premier par tout agent avant de commencer à travailler.

────────────────────────────────────────

## I. QUI EST ATLAS

**Pseudonyme** : Atlas (aussi ShAmS)
**Profil** : Poète hacktiviste, développeur, fondateur de KanGouLya et GPLHost
**Langues** : FR (principal), EN, IT, AR, ES
**Localisation actuelle** : Paris (Freebox) + Tunis (Dar Hamadi, chantier)
**Contraintes importantes** :
- Souvent sur Android ou Tails — adapter les réponses pour mobile
- Fatigue neurologique fréquente — aller droit au but, commandes courtes
- Mettre toutes les commandes dans des blocs ```code``` avec bouton copier
- Ne jamais proposer de solutions complexes quand une simple existe

────────────────────────────────────────

## II. PROJETS ACTIFS

### 1. CLAVIERS COMME BOUCLIERS / KEYBOARDS AS SHIELDS
**Type** : Couronne héroïque de sonnets bilingue FR/EN — manifeste hacktiviste
**Version** : V1.9.3 Gold Master
**Répertoire** : `C:\Users\hamad\Poemes\CyberSonnet\`
**Fichier texte** : `CyberSonnetV1.9.3-BILINGUE.txt`
**Co-auteurs** : Atlas · La Colombe · BarBarrus
**IA équipe** : Claude · Gemini · Perplexity · ChatGPT · DeepSeek · Grok

**Structure** : 14 sonnets + CODA XV + Préface + Manifeste
- Quatrains FR en alexandrins (12 syllabes, césure à 6)
- Tercets FR en alexandrins
- Vers EN en pentamètre iambique (10 syllabes)
- Acrostiches audio révélés lettre par lettre dans l'Outro
- Vers backbone reliant tous les sonnets en chaîne

**Fichiers clés** :
```
CyberSonnet\Suno\v1.9.3\
├── PLAN_CINEMATIQUE_OPERA_CYPHERPUNK.md    ← plan complet album
├── PALETTE_INSTRUMENTALE_CINEMATIQUE.txt   ← instruments + courbe énergie
├── 00-OUVERTURE-PARTIE1.txt               ← template ouverture P1
├── 00-OUVERTURE-PARTIE2.txt               ← template ouverture P2
├── 00-OUVERTURE-PARTIE3.txt               ← template ouverture P3
├── 00-OUVERTURE-BASE-INSTRUMENTALE.txt    ← base instrumentale master
├── 00-OUVERTURE-STYLE.txt                 ← style prompt ouverture
└── 01-STALLMANLEGACY-LYRICS.txt           ← template sonnet 01 (référence)
```

**Album 28 pistes** :
- 00. Ouverture 1996 — ~15 min / 3×5 min — instrumental pur
- 01-03. Introduction — ~8 min / 2×4 min — Slow Burn 8→29%
- 04-17. Couronne S.I-XIV — ~8 min / 2×4 min — Rollercoaster 30→79%
- 18. CODA XV — ~15 min / 3×5 min — APEX 96%
- 19. Conclusion — ~10 min / 2×5 min — descente 80%
- 20-27. Annexes — ~8 min / 2×4 min — descente 68→10%

**Style prompt Suno validé** :
```
Genre: cinematic neoclassical heroic elegy, experimental tunisian cyberpunk, 120 BPM.
Instruments: syncopated darbouka, distorted neoclassical violin, prepared piano harmonics, oud drone, ney overtones, bendir pulse.
Vocals: my voice male french poetic spoken word French only, female english whispered spectral operatic reply English only, slow dry delivery, no melody, no singing.
Mood: Starts gentle, builds through verses, powerful chorus, bridge breakdown, triumphant final chorus.
Structure: Smooth transitions, extended intro.
Verse: Acoustic focus, intimate and sparse.
Chorus: Full and powerful.
Bridge: Stripped back.
Outro: Fading resolution.
```

**Règle critique Suno** : [Verse 1], [Verse 2], [Verse 3], [Verse 4] OBLIGATOIRES numérotés — sans numérotation, sauts systématiques sur les vers EN.

**Réglages Suno sans base uploadée** :
- Weirdness 50% / Style Influence 50% / Audio Influence 25%
- Pas de base instrumentale uploadée — trop contraignante

---

### 2. GÉNÉRATION MAUDITE / GENERAZIONE MALEDETTA
**Type** : Texte co-écrit FR, traduit IT par Lorenza
**Répertoire** : `C:\Users\hamad\Poemes\Génération Maudite\`
**Fichiers** :
```
├── Génération maudite.txt      ← texte FR original
├── Génération maudite.docx     ← version Word
├── Cursed generation.txt       ← version EN
├── TEMPLATE-IT-LYRICS.txt      ← template Suno IT (voix Atlas + mezzo-soprano)
└── STYLE-IT.txt                ← style prompt IT
```
**Voix** : [Male] [Spoken Word] IT — Atlas / [Female] [Belted] — mezzo-soprano à la Pausini
**Instruments** : tunisiens — darbouka, violin, piano, oud, ney, bendir
**Note** : `alberi` → `ulivi` (oliviers) — choix poétique de Lorenza
**Coquille corrigée** : `dal tuo schermo` (schermo est masculin)

---

### 3. INFRASTRUCTURE KANGOULYA / DAR HAMADI
**Type** : Architecture décentralisée souveraine

**État actuel** :
```
GPLHost (juridictions multiples) → archives 30 ans, VMs Xen, stable — ne pas toucher
Freebox Paris                    → YunoHost + kangoulya.org, IP fixe 82.65.209.247
Dar Hamadi Tunis                 → déconnecté, chantier (plomberie refaite,
                                   électricité à refaire, toiture infiltrations)
Hidden services                  → ailleurs, Tor/onion
```

**YunoHost Freebox** :
- URL admin : `https://kangoulya.org/yunohost/admin`
- API : `https://kangoulya.org/yunohost/api/`
- Login API : POST `/yunohost/api/login` avec `credentials=admin:MOT_DE_PASSE`
- Cookie JWT à sauvegarder dans `C:\Users\hamad\Poemes\cookies.txt`
- Apps installées : `my_webapp` (kangoulya.org) + `my_webapp__2` (dar.hamadi.kangoulya.org)
- API démarrée manuellement — `start_on_boot: disabled` intentionnel

**Freebox accès distant** :
- HTTP : `http://82.65.209.247:28365/api/v6/`
- HTTPS : `https://kangoulya.org:31338/` (certificat expiré)
- Authentification : HMAC-SHA1 du challenge avec la passphrase

**Adresse onion** : `hx3ne4pqff3t6psaycdossv6rg676dfhf5yhd62hyqlszcrbjubd5did.onion`
**Hackerspace** : réunion mardi 18h-23h
**PayPal** : `paypal.me/kangoulya` et `paypal.me/darhamadi`

**Vision future Dar Hamadi** :
- Datacenter dans la chaufferie (rack, onduleur, fibre redondante)
- Toiture solaire/végétalisée avec aquaponie
- Circuit fermé eau entre puit/toiture/piscine alimenté solaire
- Bains d'huile GPU pour le calcul intensif
- Résidence d'artistes + hackerspace comme CBase Berlin

**GitHub** :
- `https://github.com/kangoulya` — 29 repos
- `https://github.com/jeremy-cayrasso/dtc-xen`
- `https://github.com/jeremy-cayrasso/dtc-package-installer`
- `https://github.com/jeremy-cayrasso/dtc`

---

### 4. DTC-XEN RÉÉCRIT + FEDIVERSE DÉCENTRALISÉ
**Type** : Projet infrastructure long terme
**Vision** :
- Réécrire DTC-Xen pour les prochaines décennies
- Stack moderne : Python/FastAPI + API REST + ActivityPub natif
- Fediverse décentralisé — instances Mastodon/Akkoma/PeerTube sur VMs Xen
- Agents IA open source (Mistral/LLaMA) hébergés souverainement
- Intelligence collective multi-agents contre les IA centralisées
- Dar Hamadi comme nœud physique ancré du réseau

**Prochaine étape** : VPS 1984 Hosting Islande (~3€/mois, Monero, Debian 12) comme premier nœud de la nouvelle infrastructure

────────────────────────────────────────

## III. AUTRES PROJETS POÉTIQUES

### Répertoire Lorenza (`C:\Users\hamad\Poemes\Lorenza\`)
- Ovunque.docx — chanson IT, présence partout malgré l'absence
- Silenzio dei sogni.docx — prose onirique IT, sensuelle et douce, Damas/Beyrouth
- Ti vedo.docx — poème court IT, présence fantôme quotidienne
- Signés ShAmS mai 2025 — IT uniquement, mélancolie douce

### Répertoire Marinette (`C:\Users\hamad\Poemes\Marinette\`)
- 9 textes FR/ES/EN
- Surnom récurrent : "ma fée pirate"
- Tension amour/peur, distance, chemins divergents
- Registres : punk, funk, ballade folk, spoken word

### Autres poèmes notables
- `Tendre ivresse.txt` — hypersensibilité, slam intime FR
- `Saison de Lys.txt` — encouragement, lettre adressée à quelqu'un
- `Offrande.txt` — cosmique, voix masculine + éthérée féminine, structure Suno déjà présente
- `Lune d'asile.txt` — trilingue FR/EN/ES, exil, ASMR binaural
- `Génération maudite.docx` — texte FR original (voir projet 2)

────────────────────────────────────────

## IV. RÈGLES DE TRAVAIL AVEC ATLAS

### Format des réponses
- Commandes toujours dans des blocs ```code``` — jamais en ligne
- Une commande = un bloc séparé — jamais groupées si possible
- Réponses courtes et directes — pas de longs paragraphes si pas nécessaire
- Pas de bullet points excessifs — prose ou tableau quand c'est plus clair

### Workflow fichiers
- Répertoire autorisé : `C:\Users\hamad\Poemes\`
- Cookies YunoHost : `C:\Users\hamad\Poemes\cookies.txt`
- Toujours vérifier les fichiers existants avant d'en créer de nouveaux
- Sauvegarder dans le bon sous-répertoire de version (ex: `Suno\v1.9.3\`)

### Outils disponibles
- Filesystem : lecture/écriture dans `C:\Users\hamad\Poemes\`
- web_fetch : URLs whitelistées uniquement
- bash_tool : sandbox isolé, pas d'accès réseau externe
- Claude Code : terminal complet sur Windows via Git Bash

### Ce qui ne fonctionne pas
- SSH direct depuis claude.ai
- curl vers IPs externes depuis bash_tool
- Résolution DNS depuis bash_tool
- Claude in Chrome — Mac uniquement
- Tails — amnésique, pas de persistance, Tor bloqué par Anthropic

────────────────────────────────────────

## V. PHILOSOPHIE DU PROJET

**Le manifeste en une phrase** :
Les claviers comme boucliers — le code comme résistance, la poésie comme manifeste, l'infrastructure décentralisée comme liberté.

**L'analogie Tchaïkovski** :
L'Ouverture 1996 = L'1812 — mais au lieu de Russie vs France, c'est l'humain vs le numérique centralisé, avec le sacré (adhan + cloches + shofar) comme témoin.

**La chaîne de blocs** :
Chaque sonnet valide le précédent et le suivant. Chaque piste valide la précédente et la suivante. Chaque nœud de l'infrastructure valide les autres. C'est le même principe partout.

**Mahmoud Darwich** :
Comme Darwich avait Rita et la Palestine comme fidélités contradictoires, Atlas a l'infrastructure et la poésie — deux résistances qui se nourrissent l'une l'autre.

**L'équipe** :
Atlas · La Colombe · BarBarrus · Claude · Gemini · Perplexity · ChatGPT · DeepSeek · Grok
— intelligence collective contre les IA centralisées, chacun dans sa juridiction, tous dans le même manifeste.

────────────────────────────────────────

## VI. CONTACTS ET LIENS

- Site : `https://kangoulya.org`
- Onion : `hx3ne4pqff3t6psaycdossv6rg676dfhf5yhd62hyqlszcrbjubd5did.onion`
- GitHub : `https://github.com/kangoulya`
- PayPal KanGouLya : `paypal.me/kangoulya`
- PayPal Dar Hamadi : `paypal.me/darhamadi`
- Matrix : `https://matrix.to/#/!QbdXFiSgOsEITKcltJ:matrix.org`
- Airbnb : `https://airbnb.com/h/kangoulya`

────────────────────────────────────────
*Ce fichier est vivant — il doit être mis à jour après chaque session importante.*
*Dernière session : Avril 2026 — API Freebox + YunoHost + Claude Code installé*
