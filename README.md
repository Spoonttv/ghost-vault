[English version](README.en.md)

# Ghost Vault

**Un coffre-fort numérique pour les données les plus sensibles des entreprises, gardé par des agents d'intelligence artificielle.**

*Un projet de Glava Volya (Spoon)*

## Le principe

Brevets, dossiers bancaires, documents stratégiques : Ghost Vault les met à l'abri sur le serveur de l'entreprise. Rien ne sort du coffre sans l'accord de deux personnes, par exemple le dirigeant et le directeur. Une clé de recours permet de retrouver ou de remplacer une clé perdue.

Des agents IA surveillent le coffre en permanence, apprennent de chaque tentative d'intrusion et ne laissent personne lire son contenu, pas même l'administrateur. Un fichier n'est lisible qu'à la sortie légitime, et il ne reste utilisable que pendant une durée limitée.

## Architecture

```mermaid
flowchart LR
    subgraph Entreprise["Serveur de l'entreprise"]
        direction LR
        subgraph Coffre["Coffre"]
            D[("Données chiffrées")]
        end
        A{{"Agents IA de surveillance"}}
        L1["Leurre"] & L2["Leurre"]
    end
    Dir(["Dirigeant"]) -- approbation --> V{"Double accord"}
    Dirr(["Directeur"]) -- approbation --> V
    R(["Clé de recours"]) -. remplace une clé perdue .-> V
    V --> D
    D -- "sortie légitime, durée limitée" --> U(["Destinataire"])
    A -. surveillent .-> Coffre
    L1 & L2 -. alerte au moindre contact .-> A
    D -- sauvegardes chiffrées --> B[("Banque de données du client")]
```

*Schéma de principe : il ne décrit ni le code, ni l'infrastructure réelle.*

## Une défense en profondeur

Autour du vrai coffre, des leurres déclenchent l'alerte au moindre contact. Le disque est protégé contre le vol physique, et des sauvegardes chiffrées partent vers la banque de données choisie par le client.

## Un produit clé en main

Un logiciel que le client configure lui-même, sans jamais pouvoir entrer dans le coffre. En option : une clé physique sur carte à casser en deux.

## État actuel

Prototype fonctionnel, testé avec des données fictives. Le chiffrement repose sur des bibliothèques open source éprouvées, jamais sur du code maison.

## Licence

Tous droits réservés. Ce dépôt est une vitrine : le code n'est ni publié ni réutilisable sans l'accord écrit de l'auteur. Voir [LICENSE](LICENSE).
