## Description du fonctionnement du champ recherche avec l'API

Recherche par zone de carte rectangulaire: POST https://transiscope.gogocarto.fr/api/elements

paramètres:
```
{
    bounds:4.25034,43.8677,5.41626,44.01603;
    boundsJson:[{"_southWest":{"lat":43.8677,"lng":4.25034},"_northEast":{"lat":44.01603,"lng":5.41626}},         {"_southWest":{"lat":0,"lng":0},"_northEast":{"lat":0,"lng":0}},{"_southWest":{"lat":0,"lng":0},"_northEast":{"lat":0,"lng":0}},{"_southWest":{"lat":0,"lng":0},"_northEast":{"lat":0,"lng":0}}]
} 
```

Nous pouvons également récuperer les données en ne fournissant qu'un texte, comme le nom d'une fille.

URI: GET https://transiscope.gogocarto.fr/api/elements/search?text=[texte]

