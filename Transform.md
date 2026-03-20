# Intro 
Nous allons essayer d'expliquer ici comment gérer la transformation des données.

Nous commencerons par les tables intermédiaires, puis nous passerons à la base de données finale.

Repérez vous avec cette image. 
- en violet sont les lien de staging et le reste des couleurs dépend des difficulté d'implémentation.

![mld and transform](./images/Transform.jpg "mld and transform")

# Facile ROUGE

## Staging Signalement

| Staging column | Destination table and column | description |
|-------- |--------| --------|
| Urgence     | table urgence   | Valeur par défaut ?     |
| Status     | table etats_tickets   | Valeur par défaut ?    |

## Staging inventaire

| Staging column | Destination table and column | description |
|-------- |--------| --------|
| type     | table types_inventaires   |   |
| matériaux     | table matériaux   |   |
| état     | table etats_inventaires   | Valeur par défaut ?    |

## Staging intervention

| Staging column | Destination table and column | description |
|-------- |--------| --------|
| type _intervention     | table type _intervention   | À uniformiser  |

## Staging Fournisseurs

| Staging column | Destination table and column | description |
|-------- |--------| --------|
| type_materiel     | table type_materiel   | À uniformiser |


# Moyen VERT

## Staging Signalement

| Staging column | Destination table and column | description |
|-------- |--------| --------|
| remarques     | table types_signalements   | À définir à la main |

Pour les remarques, il faut analyser les valeurs et définir quelque part quelles valeurs sont choisissent et pourquoi. 
Ex. objet cassé pour Vitrine cassée ou défectueuse pour Éclaire mal

## Staging Etat-facture

| Staging column | Destination table and column | description |
|-------- |--------| --------|
| -     | table etats_signalements  | À définir à la main |

Il n'existe pas de données existantes pour ces valeurs, lors ce que nous insérerons ces valeurs, nous définiront la valeur de non définie.

Valeurs : non définie, payé, non payée (valeur par défaut)