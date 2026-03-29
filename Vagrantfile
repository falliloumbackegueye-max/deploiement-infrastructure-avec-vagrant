# -*- mode: ruby -*-
# vi: set ft=ruby :

# ============================================================
#  Infrastructure Virtualisée : Firewall + Web + Database
#  Vagrant 2.x + Ansible + VirtualBox
#  Usage : vagrant up
# ============================================================

Vagrant.configure("2") do |config|

  config.vm.box            = "ubuntu/jammy64"
  config.vm.box_check_update = false

  # Utiliser la clé Vagrant par défaut (simplifie l'accès Ansible)
  config.ssh.insert_key = false

  # ============================================================
  # VM 1 : FIREWALL
  #   - Interface LAN : 192.168.56.10  (réseau interne lan_network)
  #   - Interface DMZ : 192.168.57.10  (réseau interne dmz_network)
  #   - Rôle : routeur / pare-feu iptables
  # ============================================================
  config.vm.define "firewall" do |firewall|
    firewall.vm.hostname = "firewall"

    # Port SSH fixe (pour inventory.ini manuel)
    firewall.vm.network "forwarded_port", guest: 22, host: 2222,
      id: "ssh", auto_correct: true

    # Interface LAN (réseau privé interne - côté Database)
    firewall.vm.network "private_network",
      ip: "192.168.56.10",
      virtualbox__intnet: "lan_network"

    # Interface DMZ (réseau privé interne - côté WebServer)
    firewall.vm.network "private_network",
      ip: "192.168.57.10",
      virtualbox__intnet: "dmz_network"

    firewall.vm.provider "virtualbox" do |vb|
      vb.name   = "Firewall-VM"
      vb.memory = 512
      vb.cpus   = 1
      # Mode promiscuous pour autoriser le routage inter-réseaux
      vb.customize ["modifyvm", :id, "--nicpromisc2", "allow-all"]
      vb.customize ["modifyvm", :id, "--nicpromisc3", "allow-all"]
    end
  end

  # ============================================================
  # VM 2 : WEB SERVER  (Zone DMZ)
  #   - Interface DMZ : 192.168.57.20
  #   - Port forwarding  : hôte 8080 → guest 80
  #   - Stack            : Nginx + Node.js + npm
  # ============================================================
  config.vm.define "web" do |web|
    web.vm.hostname = "webserver"

    # Port SSH fixe
    web.vm.network "forwarded_port", guest: 22, host: 2223,
      id: "ssh", auto_correct: true

    # Accès web depuis le PC hôte : http://localhost:8080
    web.vm.network "forwarded_port", guest: 80, host: 8080,
      host_ip: "127.0.0.1"

    # Interface DMZ
    web.vm.network "private_network",
      ip: "192.168.57.20",
      virtualbox__intnet: "dmz_network"

    web.vm.provider "virtualbox" do |vb|
      vb.name   = "WebServer-VM"
      vb.memory = 1024
      vb.cpus   = 1
    end
  end

  # ============================================================
  # VM 3 : DATABASE  (Zone LAN)
  #   - Interface LAN : 192.168.56.20
  #   - Stack          : MySQL Server
  # ============================================================
  config.vm.define "db" do |db|
    db.vm.hostname = "database"

    # Port SSH fixe
    db.vm.network "forwarded_port", guest: 22, host: 2224,
      id: "ssh", auto_correct: true

    # Interface LAN
    db.vm.network "private_network",
      ip: "192.168.56.20",
      virtualbox__intnet: "lan_network"

    db.vm.provider "virtualbox" do |vb|
      vb.name   = "Database-VM"
      vb.memory = 1024
      vb.cpus   = 1
    end

    # ==========================================================
    # PROVISIONING ANSIBLE
    # Lancé automatiquement après le démarrage des 3 VMs.
    # Vagrant génère son propre inventaire SSH — aucun besoin
    # d'exécuter ansible-playbook manuellement.
    # ==========================================================
    db.vm.provision "ansible" do |ansible|
      ansible.playbook   = "playbook.yml"
      ansible.limit      = "all"          # Cible les 3 VMs
      ansible.verbose    = false
      ansible.extra_vars = {
        ansible_python_interpreter: "/usr/bin/python3"
      }
    end
  end

end
