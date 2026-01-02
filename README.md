# TP 25 : Conteneurisation des Microservices avec Docker + Découverte via Consul  
# Par: Rim EL ABBASSI
---

## Objectifs du TP
À la fin de ce lab, vous serez capable de :  
- Expliquer l’intérêt de Docker en architecture microservices.  
- Créer un **Dockerfile multi-stage** pour un microservice Spring Boot.  
- Orchestrer plusieurs conteneurs (**MySQL, Consul, Gateway, Client, Voiture, phpMyAdmin**) avec Docker Compose.  
- Comprendre la différence entre `localhost` (machine hôte) et les noms DNS Docker (`mysql`, `consul`).  
- Vérifier l’enregistrement automatique des services dans **Consul**.  
- Diagnostiquer les problèmes classiques (ports, réseau, base, dépendances).

---

## Scénario
Une architecture microservices existe déjà :  
- **Service Client**  
- **Service Voiture**  
- **Gateway**  

En local classique, chaque service démarre séparément avec des adresses fixes.  
Dans ce TP :  
- Tout sera démarré en un seul clic grâce à **Docker Compose**.  
- La **découverte de services** sera assurée par **Consul**, permettant aux services de communiquer sans adresses codées en dur.



<img width="1101" height="453" alt="image" src="https://github.com/user-attachments/assets/0448ac0e-9389-451d-8ab0-c05abab136b5" />

<img width="1004" height="390" alt="image" src="https://github.com/user-attachments/assets/8edd9bfd-0509-44d7-b5e7-8439116dd947" />

<img width="1097" height="420" alt="image" src="https://github.com/user-attachments/assets/24d6495a-5b70-4604-b5ac-b08205abd88f" />
