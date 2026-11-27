# Configuration de ZRAM sous Ubuntu 24.04 LTS

## 1. Présentation du projet

Ce dépôt présente la mise en place d'un espace de swap compressé à l'aide de ZRAM sur Ubuntu 24.04 LTS.

ZRAM est un mécanisme intégré au noyau Linux qui permet de créer un périphérique bloc dont les données sont conservées en mémoire vive après compression. Il peut être utilisé comme espace de swap afin de limiter le recours au stockage physique lorsque la mémoire disponible devient insuffisante.

L'objectif de cette configuration est de mettre en place une gestion complémentaire de la mémoire, en privilégiant un espace de swap compressé en RAM avant le recours au swap traditionnel sur disque.

La configuration présentée a été réalisée et vérifiée sur un poste de travail Ubuntu.

## 2. Environnement technique

Les caractéristiques de la machine utilisée pour cette configuration sont les suivantes :

| Composant | Caractéristique |
|---|---|
| Système d'exploitation | Ubuntu 24.04 LTS |
| Architecture | AMD64 |
| Processeur | Intel Core i3-7100U |
| Cœurs physiques | 2 |
| Threads | 4 |
| Mémoire physique | 15 Go |
| Swap existant | 4 Go |
| Capacité ZRAM configurée | 4 Go |
| Algorithme de compression | LZ4 |

Le système dispose initialement d'un fichier de swap de 4 Go situé à `/swap.img`. Celui-ci est conservé après la mise en place de ZRAM.

## 3. Principe de fonctionnement

### 3.1. Le swap traditionnel

Le swap est un mécanisme de gestion de la mémoire virtuelle utilisé par Linux. Il permet de déplacer certaines pages mémoire de la RAM vers un espace de stockage lorsque le système doit libérer de la mémoire physique.

Cet espace peut être constitué d'une partition dédiée ou d'un fichier sur le disque.

Dans cette installation, le swap traditionnel est constitué du fichier suivant :

```bash
/swap.img
```

Sa capacité est de 4 Go.

L'accès au swap sur disque est généralement beaucoup plus lent que l'accès à la RAM.

### 3.2. ZRAM

ZRAM permet de créer un périphérique de stockage virtuel directement dans la mémoire vive.

Les données envoyées vers ce périphérique sont compressées avant d'être stockées en RAM physique. Lorsqu'elles sont nécessaires, elles sont décompressées.

Ce mécanisme permet de stocker davantage de données dans la mémoire physique, en fonction de leur taux de compressibilité.

Il ne s'agit pas d'une augmentation de la mémoire physique : la compression utilise elle-même des ressources RAM et processeur.

### 3.3. Différence entre les mécanismes

| Critère | RAM | Swap sur disque | ZRAM |
|---|---|---|---|
| Support | Mémoire physique | SSD ou disque | Mémoire physique |
| Compression | Non, dans le fonctionnement standard | Non, dans le fonctionnement standard | Oui |
| Accès | Très rapide | Plus lent | Rapide, avec coût de compression |
| Utilisation | Mémoire des applications | Pages mémoire déplacées | Pages mémoire compressées |

## 4. Architecture retenue

La configuration repose sur deux espaces de swap complémentaires.

| Périphérique | Type | Capacité | Priorité |
|---|---|---:|---:|
| `/dev/zram0` | Swap compressé en RAM | 4 Go | 100 |
| `/swap.img` | Swap sur disque | 4 Go | -1 |

La priorité détermine l'ordre de préférence du noyau Linux pour l'utilisation des espaces de swap.

Une priorité plus élevée indique un espace de swap privilégié. Dans cette configuration, ZRAM est donc utilisée avant le swap sur disque lorsque le noyau doit déplacer des pages mémoire.

La capacité totale affichée par les outils Linux est de 8 Go de swap logique. Cette valeur ne correspond pas à 8 Go de mémoire physique supplémentaire.

## 5. Installation du générateur ZRAM

La gestion automatique du périphérique est assurée par `systemd-zram-generator`.

Cet outil permet de créer et de configurer les périphériques ZRAM au démarrage du système à partir d'un fichier de configuration.

Mise à jour des dépôts :

```bash
sudo apt update
```

Installation du paquet :

```bash
sudo apt install systemd-zram-generator
```

Vérification de l'installation :

```bash
dpkg -l | grep systemd-zram-generator
```

## 6. Configuration

Le fichier de configuration utilisé est :

```bash
/etc/systemd/zram-generator.conf
```

Création ou modification du fichier :

```bash
sudo nano /etc/systemd/zram-generator.conf
```

Configuration appliquée :

```ini
[zram0]
zram-size = 4096
compression-algorithm = lz4
swap-priority = 100
```

### Description des paramètres

| Paramètre | Valeur | Fonction |
|---|---|---|
| `[zram0]` | zram0 | Identifiant du périphérique |
| `zram-size` | 4096 | Capacité logique maximale en Mio |
| `compression-algorithm` | lz4 | Algorithme de compression |
| `swap-priority` | 100 | Priorité d'utilisation du swap |

La valeur `4096` correspond à 4096 Mio, soit 4 Gio.

Cette valeur représente la capacité logique maximale du périphérique. Elle ne signifie pas que 4 Go de RAM physique sont réservés dès son activation.

L'algorithme LZ4 a été retenu pour son faible coût en calcul et ses performances en compression et décompression. Ce choix est adapté à une machine disposant d'un processeur à deux cœurs physiques.

## 7. Activation de la configuration

Après l'enregistrement du fichier, recharger la configuration de systemd :

```bash
sudo systemctl daemon-reload
```

Redémarrer le système afin de vérifier la création automatique du périphérique :

```bash
sudo reboot
```

Après le redémarrage, le périphérique `/dev/zram0` doit être actif et déclaré comme espace de swap.

## 8. Vérification du fonctionnement

Plusieurs commandes permettent de contrôler l'état du périphérique et l'utilisation de la mémoire.

### 8.1. État du périphérique ZRAM

```bash
zramctl
```

Résultat obtenu sur la machine :

```text
NAME       ALGORITHM DISKSIZE DATA COMPR TOTAL STREAMS MOUNTPOINT
/dev/zram0 lz4             4G   4K   69B   20K         [SWAP]
```

Interprétation :

- `NAME` : nom du périphérique créé.
- `ALGORITHM` : algorithme de compression utilisé.
- `DISKSIZE` : capacité logique maximale.
- `DATA` : quantité de données avant compression.
- `COMPR` : taille des données compressées.
- `TOTAL` : mémoire physique occupée, incluant les structures de gestion de ZRAM.
- `STREAMS` : nombre de flux de compression.

Les valeurs `DATA`, `COMPR` et `TOTAL` évoluent en fonction de l'utilisation réelle du périphérique.

Dans le résultat obtenu, seules quelques données sont présentes dans ZRAM. Cela indique que le système n'a pratiquement pas eu besoin de recourir au swap au moment de la vérification.

### 8.2. Vérification des espaces de swap

```bash
swapon --show
```

Résultat obtenu :

```text
NAME       TYPE      SIZE USED PRIO
/swap.img  file        4G   0B   -1
/dev/zram0 partition   4G   0B  100
```

Les deux espaces de swap sont actifs.

La priorité de 100 confirme que ZRAM est privilégiée par rapport au fichier `/swap.img`, dont la priorité est de -1.

### 8.3. État général de la mémoire

```bash
free -h
```

Résultat obtenu :

```text
               total       utilisé      libre     partagé tamp/cache   disponible
Mem:            15Gi       2,6Gi       9,6Gi       564Mi       4,0Gi        12Gi
Échange:       8,0Gi          0B       8,0Gi
```

Au moment de cette vérification :

- La mémoire physique totale est de 15 Gio.
- La mémoire utilisée est de 2,6 Gio.
- La mémoire disponible est de 12 Gio.
- Aucun espace de swap n'est utilisé.

La ligne « Échange » représente la capacité logique cumulée des deux espaces de swap.

### 8.4. Vérification de l'algorithme actif

```bash
cat /sys/block/zram0/comp_algorithm
```

Résultat obtenu :

```text
lzo-rle lzo [lz4] lz4hc zstd deflate 842
```

Les crochets indiquent l'algorithme actuellement sélectionné.

Dans cette installation, LZ4 est bien actif.

## 9. Commandes de supervision

Les commandes suivantes permettent de surveiller le comportement de la mémoire et du périphérique ZRAM.

| Commande | Description |
|---|---|
| `zramctl` | Affiche les statistiques du périphérique ZRAM |
| `swapon --show` | Affiche les espaces de swap actifs |
| `free -h` | Affiche l'état général de la mémoire |
| `vmstat 2` | Affiche les statistiques système toutes les deux secondes |
| `watch -n 2 zramctl` | Actualise les statistiques ZRAM |
| `watch -n 2 free -h` | Actualise les statistiques mémoire |
| `cat /sys/block/zram0/mm_stat` | Affiche les statistiques internes de ZRAM |
| `cat /proc/sys/vm/swappiness` | Affiche le paramètre swappiness |

Pour quitter une commande de surveillance utilisant `watch` ou `vmstat`, utiliser `Ctrl + C`.

## 10. Choix de l'algorithme de compression

Plusieurs algorithmes peuvent être disponibles selon la version du noyau et sa configuration.

| Algorithme | Caractéristique principale |
|---|---|
| LZO | Compression rapide |
| LZ4 | Compression et décompression très rapides |
| LZ4HC | Compression plus poussée, avec un coût de calcul supérieur |
| ZSTD | Bon compromis entre taux de compression et performances |
| DEFLATE | Algorithme de compression généraliste |

LZ4 a été retenu pour privilégier la rapidité et limiter la charge processeur.

Ce choix n'est pas universel : les performances réelles dépendent de la charge de travail, du processeur et de la nature des données compressées.

## 11. Avantages et limites

### Avantages

- Réduction possible des accès au swap sur disque.
- Meilleure exploitation de la mémoire physique disponible.
- Possibilité de conserver davantage de pages mémoire en RAM grâce à la compression.
- Configuration intégrée au démarrage du système.
- Aucun matériel supplémentaire nécessaire.

### Limites

- La compression et la décompression mobilisent le processeur.
- Les données peu compressibles apportent un gain limité.
- ZRAM consomme elle-même de la mémoire physique.
- Elle ne remplace pas une augmentation de RAM.
- Une pression mémoire excessive peut toujours provoquer des ralentissements ou l'intervention du mécanisme OOM Killer.

## 12. Conclusion

La configuration mise en place permet à Ubuntu d'utiliser un espace de swap compressé en mémoire vive avant de recourir au swap traditionnel sur disque.

Le périphérique ZRAM est configuré avec une capacité logique maximale de 4 Gio, l'algorithme LZ4 et une priorité de 100. Le fichier `/swap.img` de 4 Gio est conservé avec une priorité de -1.

Les vérifications réalisées avec `zramctl`, `swapon --show`, `free -h` et `comp_algorithm` confirment le bon fonctionnement de la configuration.

Cette installation constitue une solution de gestion complémentaire de la mémoire, notamment lorsque plusieurs applications ou machines virtuelles sont exécutées simultanément.

---

## Références techniques

- Documentation du noyau Linux : https://docs.kernel.org/admin-guide/blockdev/zram.html
- Projet systemd-zram-generator : https://github.com/systemd/zram-generator
- Documentation Ubuntu : https://documentation.ubuntu.com/

---

**Projet :** Configuration de ZRAM sous Ubuntu  
**Système testé :** Ubuntu 24.04 LTS  
**Périphérique :** `/dev/zram0`  
**Algorithme :** LZ4  
**État :** Opérationnel
