# Démonstration du projet Ansible

## 1. Déploiement de PostgreSQL avec Ansible

```bash
cd ansible
ansible-playbook -i inventory.ini playbook.yml -u yaoureda --private-key ~/.ssh/ansible_key
```


## 2. Déploiement Kubernetes et démonstration de l'application

### 2.1. Déployer l'application

```bash
cd ..
```

```bash
kubectl get nodes --request-timeout=10s
```

```bash
kubectl delete job generate-votes-job
```

```bash
kubectl apply -f k8s/
```

```bash
kubectl get pods
```

### 2.2. Vérifier le lien entre Kubernetes et PostgreSQL

```bash
kubectl get svc db
kubectl get endpointslice db-1
```


### 2.3. Afficher les frontends

Dans un premier terminal, lancer :

```bash
kubectl port-forward svc/vote-service 8080:80
```

Accéder au frontend Vote :

[http://localhost:8080](http://localhost:8080)

Dans un deuxième terminal, lancer :

```bash
kubectl port-forward svc/result-service 4000:4000
```

Accéder au frontend Result :

[http://localhost:4000](http://localhost:4000)


### 2.4. Vérifier que les votes sont enregistrés sur la VM

Dans un troisième terminal, se connecter à la VM :

```bash
ssh -i ~/.ssh/ansible_key yaoureda@34.179.218.10
```

Afficher les votes enregistrés dans PostgreSQL :

```bash
sudo -u postgres psql -d voting_db -c "SELECT * FROM votes;"
```

## 3. Sauvegarde de la base de données

Depuis la racine du projet :

```bash
cd ansible
```

Exécuter le playbook de sauvegarde :

```bash
ansible-playbook -i inventory.ini backup.yml -u yaoureda --private-key ~/.ssh/ansible_key
```


```bash
ls -lh backups/
```

Afficher les votes présents dans la sauvegarde :

```bash
grep -A 10 "COPY public.votes" backups/voting_db.sql
```

**Résultat attendu :** le fichier `voting_db.sql` est présent
sur notre ordinateur et contient les votes enregistrés.


## 4. Advanced system tuning
# parametres qui permettent d'optimiser l'utilisation de la RAM de la VM

Se connecter à la VM :

```bash
ssh -i ~/.ssh/ansible_key yaoureda@34.179.218.10
```

### 4.1. Vérifier le paramètre du noyau Linux vm.vfs_cache_pressure

```bash
sudo sysctl vm.vfs_cache_pressure
```

### 4.2. Vérifier shared_buffers

Afficher la quantité totale de RAM de la VM :

```bash
free -m
```

Afficher la valeur de shared_buffers :

```bash
sudo -u postgres psql -c "SHOW shared_buffers;"
```