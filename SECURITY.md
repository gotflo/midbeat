# Sécurité

*[English below](#security)*

Une fréquence cardiaque, un trajet ou un ECG sont des données de santé. Voici ce qui les protège, et ce qui ne les protège pas.

## Signaler une faille

Ouvre un [ticket](https://github.com/gotflo/midbeat/issues/new) qui dit seulement que tu as trouvé une faille, sans la décrire : un ticket se voit en public. On convient ensuite d'un échange privé. N'envoie jamais de vraies mesures.

## Ce qui est protégé

| Risque | Protection |
|---|---|
| Des données qui partent en cachette | La version Android définitive n'a pas l'autorisation d'aller sur Internet. Un contrôle automatique refuse toute version qui la demanderait |
| Une copie dans le nuage | La copie automatique est coupée, sur Android et sur iPhone |
| Un téléphone prêté ou laissé ouvert | Verrou facultatif : empreinte ou code du téléphone après une minute d'absence, aperçu vide dans les applications récentes, chiffres cachés dans le widget |
| Un écran verrouillé visible de tous | La notification n'y montre ni fréquence cardiaque ni code de participant, sauf si ton téléphone est réglé pour tout montrer |
| Une sauvegarde qui s'égare | Mot de passe facultatif : AES-256-GCM, clé tirée par Argon2id |
| Un fichier fabriqué pour nuire | Taille et durée de lecture limitées, noms vérifiés, valeurs impossibles ignorées. Une séance déjà là n'est jamais remplacée |
| Une autre application du téléphone | Aucun point d'entrée ouvert, sauf l'icône. L'entrée du widget leur est fermée. Les options jointes à l'ouverture sont ignorées |
| Un module qui cache une faille connue | Versions fixées. Trois modules du SDK des capteurs sont remplacés par une version corrigée |

## Ce qui ne l'est pas

- Un export (CSV, TCX, archive) et une sauvegarde sans mot de passe se lisent librement. Une fois partagés, ils dépendent de l'endroit où tu les envoies.
- Un mot de passe oublié ne se retrouve pas.
- Sans le verrou, le widget montre tes chiffres à qui voit ton écran d'accueil.
- Le lien Bluetooth est celui du capteur. L'application n'y ajoute pas de chiffrement.
- Un téléphone débridé, ou dont quelqu'un connaît le code, ne protège plus rien.
- Le verrou ne se ferme pas pendant une séance ou une acquisition, pour laisser lire la mesure.
- Le SDK des capteurs contient encore un ancien module Internet (okhttp 3.14.9) qui porte une faille connue. Sans autorisation d'aller sur Internet, il ne peut rien envoyer ni recevoir.
- La version iPhone se compile, mais n'a jamais été essayée sur un téléphone.

Les limites de chaque fonction sont dans le [README](README.md#4-limites-connues).

# Security

Heart rate, routes and ECG are health data. This is what protects them, and what does not.

## Report a vulnerability

Open an [issue](https://github.com/gotflo/midbeat/issues/new) that only says you found a vulnerability, without describing it: issues are public. We then agree on a private channel. Never send real measurements.

## What is protected

| Risk | Protection |
|---|---|
| Data leaving silently | The Android release build has no Internet permission. An automatic check rejects any version that would ask for it |
| A copy in the cloud | Automatic backup is off, on Android and on iPhone |
| A phone lent or left open | Optional lock: fingerprint or phone PIN after one minute away, blank preview in recent apps, numbers hidden in the widget |
| A lock screen anyone can see | The notification shows neither heart rate nor participant code there, unless your phone is set to show everything |
| A backup that goes astray | Optional password: AES-256-GCM, key derived with Argon2id |
| A file crafted to do harm | Limited size and reading time, checked names, impossible values ignored. A session already there is never replaced |
| Another app on the phone | No open entry point, except the icon. The widget's is closed to other apps. Options attached when opening are ignored |
| A module hiding a known flaw | Pinned versions. Three modules of the sensor SDK are replaced with a fixed version |

## What is not

- An export (CSV, TCX, archive) and a backup without a password can be read by anyone. Once shared, they depend on where you send them.
- A forgotten password cannot be recovered.
- Without the lock, the widget shows your numbers to anyone who sees your home screen.
- The Bluetooth link is the sensor's own. The app adds no encryption to it.
- A rooted phone, or one whose PIN is known, protects nothing.
- The lock does not close during a session or an acquisition, so the reading stays visible.
- The sensor SDK still contains an old Internet module (okhttp 3.14.9) with a known flaw. Without Internet permission, it can neither send nor receive anything.
- The iPhone version compiles, but has never been tried on a phone.

The limits of each feature are in the [README](README.en.md#4-known-limits).
