## Organisation du dépôt

Les trois versions du projet sont disponibles sur des branches Git distinctes.
Chaque branche possède son propre README décrivant les étapes de lancement.

| Branche | Version du projet |
|---|---|
| `docker_branch` | Déploiement avec Docker et Docker Compose |
| `kubernetes` | Déploiement sur Kubernetes |
| `main` | Infrastructure hybride avec Ansible et Kubernetes |

Pour accéder à la version souhaitée, changer de branche :

```bash
git switch docker_branch
```

```bash
git switch kubernetes
```

```bash
git switch main
```

Consulter ensuite le fichier `README.md` de la branche correspondante.


# Déploiement de l'infrastructure hybride avec Ansible

Dans cette version, l'application de vote reste déployée sur Kubernetes,
tandis que la base de données PostgreSQL est installée et configurée
sur une VM GCP dédiée à l'aide d'Ansible.

## Prérequis

- Ansible, Docker et kubectl installés sur la machine locale.
- Une VM GCP accessible en SSH.
- Un cluster Kubernetes opérationnel.
- Un Firewall GCP autorisant les connexions nécessaires sur le port TCP 5432.
- Les images Docker de l'application disponibles dans le registre
  utilisé par les manifests Kubernetes.

## 1. Déploiement de PostgreSQL avec Ansible

Se placer dans le dossier Ansible :

```bash
cd ansible
```

Installer la collection PostgreSQL :

```bash
ansible-galaxy collection install community.postgresql
```

Modifier le fichier `inventory.ini` en renseignant l'adresse IP de la VM :

```ini
[database]
vm ansible_host=IP_VM
```

Exécuter le playbook :

```bash
ansible-playbook playbook.yml -u USER --private-key ~/.ssh/KEY
```

Remplacer `USER` par votre utilisateur SSH et `~/.ssh/KEY` par le chemin vers votre clé privée SSH.

## 2. Configuration des sauvegardes PostgreSQL

Depuis le dossier `ansible/`, exécuter le playbook de sauvegarde :

```bash
ansible-playbook backup.yml -u USER --private-key ~/.ssh/KEY
```

## 3. Déploiement sur Kubernetes

Revenir à la racine du projet :

```bash
cd ..
```

Modifier le manifest db-endpointslice de k8S en renseignant la même adresse
IP que celle utilisée dans `inventory.ini`.

Vérifier que les identifiants PostgreSQL définis dans le ConfigMap
et le Secret k8s correspondent à ceux configurés dans Ansible.

Déployer les manifests de l'infrastructure hybride :

```bash
kubectl apply -f k8s/
```

Vérifier l'état des ressources :

```bash
kubectl get pods
kubectl get svc
kubectl get endpointslice db-1
kubectl get jobs
```

## 4. Accès à l'application

Récupérer les adresses IP externes des services :

```bash
kubectl get svc vote-service result-service
```

Accéder aux interfaces depuis un navigateur :

- Interface de vote : `http://IP_VOTE`
- Interface de résultats : `http://IP_RESULT:4000`

## 5. Arrêt de l'application

```bash
kubectl delete -f k8s/
```
