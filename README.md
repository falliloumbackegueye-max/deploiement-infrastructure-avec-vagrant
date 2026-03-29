# Infrastructure Virtualisée : Firewall + Web + Database
### Vagrant + Ansible + VirtualBox — Ubuntu Server 22.04

---

## Vue d'ensemble

Ce projet déploie automatiquement une infrastructure réseau sécurisée comprenant :

```
 PC Hôte (Ubuntu 22.04)
      |
      | localhost:8080 (port forwarding)
      |
 +-----------+        dmz_network        +------------------+
 |           |  192.168.57.10 <-------> 192.168.57.20      |
 | FIREWALL  |                           |   WEB SERVER     |
 |  iptables |                           | Nginx + Node.js  |
 |  + NAT    |                           +------------------+
 |           |        lan_network
 |           |  192.168.56.10 <-------> 192.168.56.20
 +-----------+                           +------------------+
                                         |   DATABASE       |
                                         |  MySQL Server    |
                                         +------------------+
```

| VM | Hostname | IP | Zone | Rôle |
|----|----------|----|------|------|
| firewall | firewall | 192.168.56.10 / 192.168.57.10 | — | iptables, NAT, routage |
| web | webserver | 192.168.57.20 | DMZ | Nginx, Node.js |
| db | database | 192.168.56.20 | LAN | MySQL Server |

### Règles réseau appliquées par le Firewall

| Source | Destination | Port | Action |
|--------|-------------|------|--------|
| LAN (192.168.56.x) | WEB (192.168.57.20) | 80/tcp | AUTORISÉ |
| LAN (192.168.56.x) | WEB (192.168.57.20) | ICMP | AUTORISÉ |
| WEB (192.168.57.x) | DB (192.168.56.20) | tout | **BLOQUÉ** |
| LAN / DMZ | Internet | tout | AUTORISÉ (NAT) |
| Hôte | WEB port 80 | 8080→80 | AUTORISÉ (port forwarding) |

---

## Prérequis

### Logiciels à installer sur Ubuntu 22.04

```bash
# 1. VirtualBox
sudo apt update
sudo apt install -y virtualbox virtualbox-ext-pack

# 2. Vagrant
wget -O /tmp/vagrant.deb \
  https://releases.hashicorp.com/vagrant/2.4.1/vagrant_2.4.1_linux_amd64.deb
sudo dpkg -i /tmp/vagrant.deb

# 3. Ansible
sudo apt install -y ansible

# Vérifications
virtualbox --version   # >= 7.x
vagrant --version      # >= 2.3
ansible --version      # >= 2.12
```

### Ressources machine hôte recommandées

| Ressource | Minimum | Recommandé |
|-----------|---------|------------|
| RAM | 4 Go | 6–8 Go |
| Disque | 15 Go libres | 25 Go |
| CPU | 2 cœurs | 4 cœurs |

---

## Démarrage rapide

```bash
# 1. Cloner / extraire le projet
unzip vagrant-infra.zip
cd vagrant-infra

# 2. Démarrer l'infrastructure (TOUT AUTOMATIQUE)
vagrant up

# C'est tout ! Vagrant va :
#   - Télécharger ubuntu/jammy64 (1ère fois ~1 Go)
#   - Créer les 3 VMs dans VirtualBox
#   - Exécuter Ansible pour configurer firewall + web + db
```

**Durée estimée** : 10–20 minutes (selon la connexion Internet et les ressources CPU)

---

## Accès aux services

### Site web (depuis le PC hôte)

```
http://localhost:8080
```

### SSH dans les VMs

```bash
vagrant ssh firewall    # Accès au firewall
vagrant ssh web         # Accès au serveur web
vagrant ssh db          # Accès à la base de données
```

### MySQL (depuis la VM web ou db)

```bash
vagrant ssh db
mysql -u webuser -p appdb
# Mot de passe : WebPass123!
```

---

## Tests de validation

### Test 1 — Site web accessible depuis l'hôte

```bash
curl http://localhost:8080
# Doit retourner le HTML de la page web
```
Ou ouvrir `http://localhost:8080` dans le navigateur.

### Test 2 — LAN peut accéder au Web (HTTP)

```bash
vagrant ssh db
curl http://192.168.57.20
# Doit retourner le HTML (connexion OK via firewall)
```

### Test 3 — LAN peut pinguer le Web

```bash
vagrant ssh db
ping -c 3 192.168.57.20
# Doit répondre (ICMP autorisé par firewall)
```

### Test 4 — WEB ne peut PAS accéder à la DB (bloqué)

```bash
vagrant ssh web
ping -c 3 192.168.56.20
# Doit échouer : 100% packet loss (DROP dans iptables)

curl http://192.168.56.20:3306
# Doit échouer également
```

### Test 5 — Vérifier les règles iptables du firewall

```bash
vagrant ssh firewall
sudo iptables -L FORWARD -n -v --line-numbers
# Affiche toutes les règles avec compteurs de paquets
```

### Test 6 — MySQL actif sur la DB

```bash
vagrant ssh db
systemctl status mysql
mysql -u root -e "SHOW DATABASES;"
```

### Test 7 — Nginx actif sur le Web

```bash
vagrant ssh web
systemctl status nginx
node --version
npm --version
```

---

## Commandes Vagrant utiles

```bash
# Statut de toutes les VMs
vagrant status

# Arrêter les VMs (sans les détruire)
vagrant halt

# Redémarrer les VMs
vagrant reload

# Relancer uniquement le provisioning Ansible
vagrant provision

# Supprimer entièrement les VMs
vagrant destroy -f

# Recréer de zéro
vagrant destroy -f && vagrant up
```

---

## Structure du projet

```
vagrant-infra/
├── Vagrantfile              # Définition des 3 VMs + provisioning Ansible
├── playbook.yml             # Playbook principal Ansible
├── inventory.ini            # Inventaire pour usage manuel
├── ansible.cfg              # Configuration Ansible
├── README.md                # Ce fichier
└── roles/
    ├── firewall/
    │   └── tasks/
    │       └── main.yml     # iptables, IP forwarding, NAT
    ├── webserver/
    │   ├── tasks/
    │   │   └── main.yml     # Nginx, Node.js, déploiement
    │   ├── files/
    │   │   └── index.html   # Page web déployée
    │   └── handlers/
    │       └── main.yml     # Rechargement Nginx
    └── database/
        ├── tasks/
        │   └── main.yml     # MySQL, création DB/user
        └── handlers/
            └── main.yml     # Redémarrage MySQL
```

---

## Relancer Ansible manuellement (optionnel)

Après `vagrant up`, vous pouvez relancer Ansible sans redémarrer les VMs :

```bash
# Sur toutes les VMs
ansible-playbook -i inventory.ini playbook.yml

# Sur un rôle spécifique uniquement
ansible-playbook -i inventory.ini playbook.yml --tags firewall
ansible-playbook -i inventory.ini playbook.yml --tags webserver
ansible-playbook -i inventory.ini playbook.yml --tags database
```

---

## Résolution de problèmes

### VirtualBox : conflit d'adresse réseau

Si VirtualBox refuse de créer les réseaux internes, vérifiez :
```bash
VBoxManage list hostonlyifs
```

### Port 8080 déjà utilisé sur l'hôte

Modifiez dans le `Vagrantfile` :
```ruby
web.vm.network "forwarded_port", guest: 80, host: 9090  # changer 8080 → 9090
```

### Ansible introuvable

```bash
sudo apt install ansible
# ou
pip3 install ansible
```

### SSH : "Permission denied"

```bash
vagrant ssh-config          # Voir la config SSH de chaque VM
vagrant ssh-config firewall # SSH config pour le firewall
```

### Reprendre après une interruption

```bash
vagrant status              # Voir l'état actuel
vagrant up --provision      # Redémarrer et re-provisionner
```

---

## Crédits

- **Vagrant** — [vagrantup.com](https://www.vagrantup.com)
- **Ansible** — [ansible.com](https://www.ansible.com)
- **VirtualBox** — [virtualbox.org](https://www.virtualbox.org)
- **Box** — ubuntu/jammy64 (Ubuntu 22.04 LTS)
