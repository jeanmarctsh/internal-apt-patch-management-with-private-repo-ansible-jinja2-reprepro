<h1 align="center"> Centralized Linux Patch Management & Infrastructure Automation </h1>

## 1. Problématique technique

L'administration d'une infrastructure Linux implique plusieurs opérations : gestion des paquets, déploiement des correctifs, configuration système, sécurisation des accès et maintien de la cohérence entre les machines.

L'utilisation directe de dépôts APT externes par les machines clientes présente plusieurs contraintes :

- Absence de centralisation des sources de paquets.
- Difficulté à contrôler les versions des paquets déployés.
- Dépendance à la disponibilité des dépôts externes.
- Difficulté à maîtriser la distribution des paquets dans les différents environnements.

Par ailleurs, l'administration manuelle de plusieurs systèmes Linux augmente les risques de dérive de configuration, d'erreurs opérationnelles et d'incohérences entre les machines.

La gestion des identités et des permissions nécessite également un mécanisme centralisé d'authentification et de contrôle d'accès aux outils d'administration.

Pour répondre à ces contraintes, le projet repose sur les composants suivants :

- **Reprepro :** hébergement et gestion d'un dépôt APT privé.
- **Ansible :** automatisation de la configuration système et des opérations de gestion des paquets.
- **AWX :** orchestration centralisée des playbooks Ansible.
- **Gitea :** hébergement et gestion du code source.
- **Windows Server Active Directory / LDAP :** centralisation de l'authentification et de la gestion des identités.

## 2. Présentation du projet

Mise en place d'une infrastructure centralisée de gestion des paquets Linux et d'automatisation des opérations d'administration système avec Ansible.

Les machines clientes Linux récupèrent les paquets et leurs dépendances depuis un dépôt APT interne, configuré comme source de paquets autorisée.

Cette architecture permet de centraliser la distribution des paquets et de limiter les téléchargements externes aux opérations effectuées par le serveur hébergeant le dépôt. Les clients accèdent ainsi aux paquets via le réseau local, réduisant la dépendance à la bande passante Internet et la latence liée aux téléchargements externes.

L'infrastructure est segmentée en deux environnements :

- **Staging :** environnement de préproduction destiné aux opérations de validation.
- **Production :** environnement destiné aux systèmes en exploitation.

L'environnement intègre également AWX, Gitea et Windows Server Active Directory afin d'assurer respectivement l'orchestration des automatisations, la gestion du code source et l'authentification centralisée.

## 3. Architecture de l'infrastructure

### Architecture globale

```bash
                         INTERNET
                            |
                            v
                  Dépôt APT officiel
                            |
                            v
                   +------------------+
                   |    DÉPÔT APT    |
                   |      PRIVÉ      |
                   |     Reprepro    |
                   +--------+---------+
                            |
                         HTTP / APT
                            |
                    +-------+-------+
                    |               |
                    v               v
                +-------+       +-------+
                | STAGE |       |  PROD |
                | Linux |       | Linux |
                +---+---+       +---+---+
                    ^               ^
                    |               |
                    +-------+-------+
                            |
                         Ansible
                            |
                           AWX
                         /     \
                        v       v
                     Gitea    Active
                            Directory
                               LDAP
```

### Composants de l'infrastructure

| Composant | Rôle technique |
|---|---|
| Reprepro | Gestion et publication du dépôt APT privé |
| Clients Linux | Nœuds administrés recevant les paquets et configurations |
| Ansible | Gestion de configuration et automatisation des opérations système |
| AWX | Orchestration et exécution centralisée des playbooks |
| Gitea | Hébergement des dépôts Git et gestion du code source |
| Windows Server AD | Gestion centralisée des comptes et des identités |
| LDAP | Protocole d'authentification entre Active Directory et AWX |

### Flux opérationnels

- **Distribution des paquets :** Dépôt APT officiel → Reprepro → Clients Linux.
- **Automatisation :** Gitea → AWX → Ansible → Nœuds Linux.
- **Authentification :** Active Directory → LDAP → AWX.

**Politique de gestion des paquets :**

Les machines clientes utilisent exclusivement le dépôt APT interne comme source de paquets autorisée. La récupération des paquets depuis les dépôts externes est effectuée au niveau du serveur hébergeant le dépôt privé.

### Cycle de vie de la configuration du dépôt APT privé

```mermaid
flowchart TD
    A["Orchestrateur Ansible/AWX"] --> B{"État de configuration de la VM"}

    B -->|Nouvelle VM| C["Nouvelle VM"]
    B -->|Configuration APT restaurée| D["VM existante après restauration"]

    C --> E["Configuration APT initiale"]
    D --> F["Vérifier la configuration APT restaurée"]

    E --> G["Rôle dédié du dépôt APT privé sur une nouvelle VM"]
    F --> H["Rôle dédié sur une VM où un un rollback a été exécuté initialement"]

    G --> I["Valider la configuration du dépôt"]
    H --> I

    I --> J["Actualiser le cache APT"]
    J --> K["Dépôt APT privé opérationnel"]
```

## 4. Fonctionnalités implémentées

| Domaine | Fonctionnalités |
|---|---|
| Gestion des paquets | Dépôt APT privé (Reprepro), distribution centralisée, gestion des dépendances et installation via le réseau local |
| Optimisation réseau | Réduction des téléchargements externes côté clients, transfert des paquets via le réseau local et limitation de la consommation de bande passante Internet |
| Sécurité | Vérification d'intégrité SHA256, Ansible Vault et durcissement SSH |
| Administration Linux | Gestion des comptes utilisateurs, installation des paquets, sauvegarde et restauration des configurations |
| Automatisation | Playbooks Ansible et rôles réutilisables |
| Orchestration | Gestion des inventaires, credentials et Job Templates dans AWX |
| Gestion du code source | Hébergement Git avec Gitea et synchronisation des projets dans AWX |
| Gestion des identités | Intégration Active Directory et authentification LDAP |
| Contrôle d'accès | Gestion des utilisateurs, équipes et permissions sur les inventaires AWX |
| Gestion des environnements | Séparation des inventaires Staging et Production |

## 5. Stack technique

| Catégorie | Technologies |
|---|---|
| Systèmes d'exploitation | Ubuntu / Linux, Windows Server |
| Automatisation | Ansible |
| Gestion des paquets | APT, Reprepro |
| Orchestration | AWX |
| Gestion de versions | Git, Gitea |
| Authentification | Active Directory, LDAP |
| Sécurité | SSH, Ansible Vault |
| Virtualisation | VMware Workstation |

## 6. Organisation du projet

```bash
autoflow/
├── Dat/
├── Error_management/
├── helper/
├── Images/
├── inventories/
│   ├── group_vars/
│   ├── prod/
│   └── stage/
├── monitoring/
├── logs/
├── playbooks/
|   ├── autoflow_manage.yml
|   ├── restore-apt-sources.yml
│   └── sources.list
├── roles/
│   ├── bootstrap_user/
│   ├── packages/
│   ├── machine-local-apt/
│   ├── rollback/
|   ├── ssh_hardening/
│   └── enable-apt-repository/
├── Videos/
├── .gitignore
├── ansible.cfg
├── README.fr.md
└── README.md
```

### Organisation logique

- `inventories/` : définition des hôtes et variables associées aux environnements.
- `inventories/stage/` : inventaire de préproduction.
- `inventories/prod/` : inventaire de production.
- `group_vars/` : variables applicables aux groupes d'hôtes.
- `playbooks/` : playbooks d'orchestration des opérations.
- `roles/` : rôles Ansible modulaires et réutilisables.
- `logs/` : fichiers de journalisation.
- `Images/` : captures d'écran des configurations et tests.

## 7. Environnement d'exécution

Ansible assure l'administration distante des machines Linux via SSH.

### Prérequis techniques

| Nœud de contrôle Ansible | Nœuds Linux administrés |
|---|---|
| Système Linux | Système Linux |
| Ansible installé | Python 3 |
| Client OpenSSH | Serveur OpenSSH |
| Paire de clés SSH | Connectivité SSH |
 
### Commandes d'administration

**1. Vérification de la connectivité SSH**

```bash
ansible workers -i inventories/stage/hosts.yml -m ping
```

**2. Création d'un compte utilisateur dédié**

```bash
ansible-playbook -i inventories/stage/hosts.yml playbooks/autoflow_manage.yml --tags "user" --limit "workers" -u worker4 -k -K
```

**3. Application du durcissement SSH**

```bash
ansible-playbook -i inventories/stage/hosts.yml playbooks/autoflow_manage.yml --tags "ssh" --limit "all:!local"
```

**4. Configuration du dépôt APT interne**

```bash
ansible-playbook -i inventories/stage/hosts.yml playbooks/autoflow_manage.yml --tags "apt" --limit "workers"
```

**5. Installation des paquets**

```bash
ansible-playbook -i inventories/stage/hosts.yml playbooks/autoflow_manage.yml --tags "install_packages" --limit "autoflows"
```

## 8. Intégration AWX et Gitea

L'intégration entre Gitea et AWX permet de centraliser la gestion du code source et l'exécution des automatisations Ansible.

### Flux d'intégration

| Étape | Opération |
|---|---|
| 1 | Hébergement du dépôt Git du projet dans Gitea |
| 2 | Synchronisation du dépôt source depuis AWX |
| 3 | Configuration des inventaires et des credentials dans AWX |
| 4 | Création des Job Templates |
| 5 | Exécution des playbooks Ansible depuis AWX |

Cette architecture permet de dissocier la gestion du code source de l'exécution des opérations d'administration.

## 9. Intégration Windows Server Active Directory / LDAP

Windows Server Active Directory est intégré à AWX via LDAP pour centraliser l'authentification des utilisateurs.

Cette intégration permet de s'appuyer sur les comptes utilisateurs existants dans Active Directory plutôt que de gérer indépendamment chaque compte dans AWX.

### Flux d'authentification

1. Création d'un compte utilisateur dans Active Directory.
2. Configuration de l'authentification LDAP dans AWX.
3. Authentification de l'utilisateur auprès d'Active Directory via LDAP.
4. Attribution des permissions AWX par l'administrateur.
5. Accès aux ressources AWX autorisées selon les permissions attribuées.

### Gestion des accès

- Authentification centralisée via Active Directory.
- Intégration LDAP avec AWX.
- Gestion des utilisateurs et des équipes AWX.
- Attribution des permissions sur les inventaires.
- Contrôle des accès aux ressources d'automatisation.

## 10. Démonstrations techniques

### Administration Linux et gestion des utilisateurs avec Ansible

![Création d'un utilisateur dédié](Images/dedicated_user-creation.png)

### Configuration du dépôt APT interne via AWX

![Configuration du dépôt APT avec AWX](Images/awx%20-%20VMware%20Workstation%2013-Nov-26%209_03_50%20AM.png)

### Gestion et installation des paquets

![État des paquets après installation](Images/packages_state_after.png)

### Synchronisation AWX et Gitea

![Synchronisation du dépôt Gitea dans AWX](Images/synchro_ok.png)

### Intégration Active Directory et authentification LDAP

![Intégration d'un utilisateur Active Directory dans AWX](Images/LDAP.png)

## 11. État d'avancement

- **Opérationnel :**
  - Dépôt APT privé avec Reprepro.
  - Rôles Ansible.
  - Orchestration des playbooks avec AWX.
  - Synchronisation du code source avec Gitea.
  - Authentification Active Directory / LDAP.

- **En validation finale (99 %) :**
  - Rôle Ansible `rollback`.
  - Fonctionnalités principales implémentées.
  - Tests finaux et ajustements mineurs en cours.

- **Planifié :**
  - Intégration de Prometheus et Grafana pour la supervision de l'infrastructure.

## 12. Projet associé

👉 [Mise en place d'un dépôt local privé Linux](https://github.com/jeanmarctsh/http-linux-local-repository)

## Évolutions prévues

Les améliorations envisagées concernent :

- Validation finale et fiabilisation du rôle Ansible `rollback`.
- Intégration de Prometheus et Grafana pour la collecte et la visualisation des métriques.
- Extension des rôles Ansible à d'autres opérations d'administration Linux.
- Renforcement des politiques de sécurité SSH.
- Amélioration de la gestion des credentials et des accès aux ressources d'automatisation.

---

## ✍️ AUTEUR

- Nom : Ngandu Jean-Marc
- [![Email](https://img.shields.io/badge/Email-red?style=for-the-badge&logo=gmail)](mailto:jeanmarctshimbombo@gmail.com)
- [![LinkedIn](https://img.shields.io/badge/LinkedIn-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/jean-marc-ngandu-b60796222)
- [![GitHub](https://img.shields.io/badge/GitHub-black?style=for-the-badge&logo=github)](https://github.com/jeanmarctsh)

