# Cas d'utilisations et user-stories

## Acteurs
- **Administrateur** (a) : Responsable de la mise à jour des données (transports, émissions, trajets disponibles).
- **Utilisateur** (u) : Personne souhaitant comparer l'empreinte carbone des moyens de transport.

## Scénario 1 : Comparer les émissions de CO2 entre train et avion

### Objectif  
L’utilisateur veut savoir si le train ou l’avion est plus écologique pour un trajet donné.

### Déroulement  
1. (u) Accède à l’application web.
2. (u) Saisit son **point de départ** et **destination**.
3. (u) Sélectionne les **modes de transport à comparer** (train, avion).
4. (système) Affiche les résultats avec les émissions de CO2 par mode de transport.
5. (u) Consulte les informations et prend une décision.

### Extension  
- Si le trajet recherché n’est pas disponible, l’application informe l’utilisateur et attend une mise à jour par l’administrateur.

---

## Scénario 2 : Ajout d’un nouveau mode de transport (Administrateur)

### Objectif  
L’administrateur ajoute un **nouveau moyen de transport** dans la base de données.

### Déroulement  
1. (a) Se connecte à l’interface d’administration.
2. (a) Accède à la section "Gestion des transports".
3. (a) Ajoute un **nouveau mode de transport** avec :
   - Nom du transport
   - Facteur d’émission CO2/km
   - Type (local, national, international)
4. (a) Valide l’ajout.
5. (système) Met à jour la base de données et rend le transport disponible pour les utilisateurs.

---

## Scénario 3 : Mise à jour des émissions de CO2 (Administrateur)

### Objectif 
 
Un administrateur met à jour les données d’émission de CO2.

### Déroulement  

1. (a) Se connecte à l’interface d’administration.
2. (a) Accède à la section "Facteurs d’émission".
3. (a) Sélectionne un mode de transport existant.
4. (a) Modifie les valeurs d’émission CO2/km selon les nouvelles données.
5. (a) Valide la mise à jour.
6. (système) Enregistre les nouvelles valeurs et met à jour les résultats des comparaisons.

---

## Scénario 4 : Comparaison générale des émissions entre les transports

### Objectif  
L’utilisateur souhaite comparer l’empreinte carbone de plusieurs modes de transport.

### Déroulement  
1. (u) Accède à l’application web.
2. (u) Indique un **point de départ** et une **destination**.
3. (système) Affiche les émissions de CO2 pour différents moyens de transport.
4. (u) Compare les résultats et prend une décision.

### Extension  
- Si le trajet recherché n’existe pas, l’utilisateur reçoit un message indiquant que l’admin doit le mettre à jour.

---

## Users-cases

- (u) une personne qui veut partir en voyage et qui hésite entre prendre le train ou l'avion, il veut savoir qu'est ce qui pollue le moins.
- (a) un nouveau transport a été crée, il rajoute dans la bdd
- (a) mets à jour les émissions de CO2
- (u) juste comparer les émissions entre les transports
- (u)  l'application propose des alternatives à faible impact carbone basées sur les résultats.

---

## Maquette
### Home page
![image](uploads/cbde3cd5791af964c0086f3540661a73/image.png)

### Admin page
![image](uploads/57bcd32cfbc751d600cc20cf2e20ccf0/image.png)