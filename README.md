# pfSense 2.8.1 — Bug Fix : Gestion des certificats (system_certmanager.php)

## Problème

Sur pfSense **2.8.1**, la page de gestion des certificats (`System > Certificates`) est complètement cassée à cause d'un bug dans le fichier `/usr/local/www/system_certmanager.php`.

Le code utilise `config_get_path('ca', [])` à la place de `config_get_path('cert', [])` à plusieurs endroits, ce qui provoque les symptômes suivants :

- Message **"No internal Certificate Authorities have been defined"** même si un CA interne existe
- Les certificats créés **ne s'affichent pas** dans la liste
- La **suppression** d'un certificat ne fonctionne pas

---

## Symptômes visuels

### Le CA interne existe bien dans Authorities...
![CA interne présent dans pfSense](screens/1.png)

### ...mais la page Certificates affiche cette erreur :
![Erreur No internal CA](screens/2.png)

---

## Correction

Se connecter en SSH sur pfSense ou utiliser **Diagnostics > Command Prompt**, puis exécuter les commandes suivantes :

### 1. Corriger la détection du CA interne (ligne 68)
```bash
perl -i -pe "s/config_get_path\('cert', \[\]\)/config_get_path('ca', [])/g" /usr/local/www/system_certmanager.php
```

### 2. Corriger l'affichage des certificats (lignes 1154 et 1403)
```bash
perl -i -pe 's/config_get_path\('"'"'ca'"'"', \[\]\) as \$cert/config_get_path('"'"'cert'"'"', []) as \$cert/g' /usr/local/www/system_certmanager.php
```

### 3. Corriger la suppression des certificats (ligne 113)
```bash
perl -i -pe 's/config_get_path\('"'"'ca'"'"', \[\]\) as \$cid => \$acrt/config_get_path('"'"'cert'"'"', []) as \$cid => \$acrt/g' /usr/local/www/system_certmanager.php
```

---

## Vérification

Après les corrections, vérifier les lignes modifiées :

```bash
sed -n '68p' /usr/local/www/system_certmanager.php
# Doit afficher : foreach (config_get_path('ca', []) as $ca) {

sed -n '113p' /usr/local/www/system_certmanager.php
# Doit afficher : foreach (config_get_path('cert', []) as $cid => $acrt) {

sed -n '1154p' /usr/local/www/system_certmanager.php
# Doit afficher : foreach (config_get_path('cert', []) as $cert) {

sed -n '1403p' /usr/local/www/system_certmanager.php
# Doit afficher : foreach (config_get_path('cert', []) as $cert):
```

Ensuite, rafraîchir la page avec **F5** — les certificats s'affichent correctement.

---

## Avertissement

Cette correction sera **écrasée** lors d'une mise à jour de pfSense. Il faudra la réappliquer après chaque update tant que le bug n'est pas corrigé officiellement.

---

## Environnement testé

- pfSense CE **2.8.1**
- Fichier concerné : `/usr/local/www/system_certmanager.php`

---

## Découverte

Bug découvert et corrigé le **22 février 2026** en analysant le code source directement sur le serveur pfSense.