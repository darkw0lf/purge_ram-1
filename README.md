# purge_ram

Petit script Bash qui libère la mémoire utilisée par les caches du noyau Linux (page cache, dentries et inodes).

## Utilisation

```bash
chmod +x purge_ram.sh
sudo ./purge_ram.sh
# Purge de la Ram [OK]
```

Le script écrit d'abord les données en attente sur le disque (`sync`), puis vide les caches avec `echo 3 > /proc/sys/vm/drop_caches`.

Comparez avant/après avec `free -h`.

## Exécution planifiée (optionnel)

```
# /etc/cron.d/purge_ram — tous les jours à 3 h
0 3 * * *  root  /opt/purge_ram/purge_ram.sh
```

## Paquet RPM

Un fichier spec pour construire un paquet RPM qui installe le script dans `/opt/purge_ram` est disponible dans le dépôt [centos](https://github.com/darkw0lf/centos) (`purge_ram.spec`).

## À savoir

Vider les caches ne libère pas de mémoire réellement utilisée par les applications : Linux reconstruit ces caches au fil des accès disque, et les vider ralentit temporairement le système. C'est utile pour des tests de performance ou des démonstrations, rarement en production.
