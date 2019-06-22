## Description du fonctionnement des catégories de l'API


La clé `categories` permet de définir à quelles domaines et source l'entité appartient.
Sa valeur est sous la forme d'un tableau, défini de la manière suivante:

[
1,2,3,4,5
]

Ici, le couple 1 & 2 correspond au domaine ayant l'id 1 et à la sous-catégorie avec l'id 2.
Ainsi, le couple 3 & 4 correspond au domaine ayant l'id 3 et à la sous-catégorie avec l'id 4.

Enfin, le dernier élément du tableau correspond à la source.

Les id sont uniques, que ce soit pour les catégories ou les sous catégories.

Vous pourrez récupérer ces informations depuis l'uri https://transiscope.gogocarto.fr/api/gogocartojs-conf.json

Les sources et domaines sont accessible dans :
```
data: {
   taxonomy:[{
       name: "Domaines",
       options:[{
           id,
           name,
           color,
           icon: font awesome,
           subcategories: [
                {
                   name,
                   displayInMenu,
                   displayInInfoBar,
                   options: [
                    {
                       id,
                       name ,
                        parent,
                        color,
                        icon: font awesome,
                        url ,
                        useIconForMarker ,
                        useColorForMarker 
                     }],
          }],
       },
       {
       name: "Sources",
       options:[{
           id,
           name,
           color,
           icon: font awesome,
       }]

   }]
}
```

