# OverTheWire Bandit : mes notes Linux

J’ai terminé le wargame [Bandit](https://overthewire.org/wargames/bandit/). Ce document résume les techniques utilisées, sans mots de passe ni clés.

**Compétences :** ligne de commande · recherche et filtrage · encodage et compression · SSH, TCP et TLS · permissions Linux · Bash et cron · Git

## 1. Fichiers aux noms piégeux

| Cas | Solution | Pourquoi |
|---|---|---|
| Fichier `-` | `cat ./-` | `-` seul désigne l’entrée standard |
| Nom commençant par `-` ou `--` | `cat ./--nom` ou `cat -- --nom` | Sinon le nom est lu comme une option (les guillemets ne suffisent pas) |
| Nom avec des espaces | `cat "mon fichier"` ou `cat mon\ fichier` | Le nom reste un seul argument |
| Fichier caché | `ls -la` | Son nom commence par un point |

## 2. Chercher et filtrer

```bash
file ./*                          # type réel de chaque fichier
find . -type f -readable ! -executable -size 100c
find / -user alice -group devs 2>/dev/null
grep "mot" fichier                # lignes contenant « mot »
sort fichier | uniq -u            # lignes présentes une seule fois
sort -u fichier                   # chaque ligne distincte, une fois
strings fichier | grep "="        # texte lisible d’un binaire
diff ancien nouveau               # lignes modifiées
```

`uniq` ne compare que des lignes voisines : il faut trier avant.

## 3. Encodage et compression

```bash
base64 -d fichier                 # un encodage, pas un chiffrement
tr 'A-Za-z' 'N-ZA-Mn-za-m' < fichier   # ROT13 (chiffre de César, clé 13)
xxd -r dump.hex > binaire         # hexadécimal vers binaire
gzip -d f.gz
bzip2 -d f.bz2
tar -xf f.tar
```

Pour des compressions empilées : `file`, renommer, décompresser, recommencer.

## 4. Réseau

```bash
ssh -i cle.private user@hote -p 2220     # clé protégée par chmod 600
nc localhost 30000                       # TCP en clair
nc -l -p 62001 &                         # écouter (selon la version : nc -l 62001)
openssl s_client -connect localhost:30001 -quiet   # TLS
nmap -p 31000-32000 localhost            # ports ouverts
nmap -sV -p 31000-32000 localhost        # et services associés
```

`-quiet` masque les détails du certificat et garde la connexion ouverte pour lire la réponse.

> Je ne scanne que des machines que je suis autorisé à tester.

## 5. Permissions

`r = 4`, `w = 2`, `x = 1`, dans l’ordre propriétaire, groupe, autres.

| Droit | Effet | Activation |
|---|---|---|
| setuid | Le programme s’exécute avec les droits de son propriétaire | `chmod u+s prog` (ex. `4755`) |
| setgid | Le programme s’exécute avec les droits de son groupe | `chmod g+s prog` (ex. `2755`) |

```bash
find / -perm -4000 -type f 2>/dev/null   # repérer les fichiers setuid
```

- Linux ignore le setuid sur les scripts shell.
- `bash` abandonne les privilèges hérités d’un setuid, sauf avec `bash -p`.

## 6. Bash et cron

```bash
#!/bin/bash
shopt -s nullglob                 # un motif sans résultat disparaît
for f in ./*; do
    stat --format "%U" "$f"       # propriétaire du fichier
done
```

- `cat /etc/cron.d/<tâche>` : voir qui exécute quoi, puis lire le script appelé.
- `commande > log.txt 2>&1` : enregistrer la sortie et les erreurs.

## 7. Shells restreints

- Depuis `more` : `v` ouvre `vi`, puis `:set shell=/bin/bash` et `:shell`.
- Si un filtre transforme les lettres mais passe la commande à `sh`, `$0` peut relancer un shell.
- **Côté défense :** un pager ou un éditeur ne constitue pas une restriction fiable.

## 8. Git : retrouver ce qui a été « supprimé »

```bash
git log --all --oneline           # tous les commits référencés
git log -p fichier                # historique d’un fichier
git branch -a                     # toutes les branches
git tag && git show <tag>         # tags et leur contenu
git fsck --unreachable            # objets orphelins
```

**Leçon de sécurité :** un secret commité reste dans l’historique. Il faut le révoquer, pas seulement effacer le fichier.
