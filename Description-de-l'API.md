URI: https://transiscope.gogocarto.fr/api/elements.json?limit=10


## JSON d'origine
```

 {
    "licence":"https://opendatacommons.org/licenses/odbl/summary/",
   "ontology":"gogofull",
   "data":[
{
         "id":"3u8x",
         "name":"Ecole Montessori de Beaus\u00e9jour",
         "geo":{
            "latitude":-20.89299,
            "longitude":55.52815
         },
         "sourceKey":"PresDeChezNous",
         "address":{
            "streetAddress":"461, rue Pointe Allisard",
            "addressLocality":"Sainte-marie",
            "postalCode":"97438",
            "addressCountry":"FR"
         },
         "createdAt":"14/03/2019 à 09:43",
         "updatedAt":"14/03/2019 à 09:43",
         "categories":[
            8,
            7,
            4
         ],
         "website":"http:\/\/www.montesourire.com",
         "abstract":"Fond\u00e9e par des enseignants et des parents, l'association Montesourire g\u00e8re l'\u00e9cole Montessori de Beaus\u00e9jour. Deux ambiances (3-6 \/ 6-11) permettent la formation et l'\u00e9ducation des jeunes bas\u00e9s sur la p\u00e9dagogie Montessori.",
         "updatedAt":"29\/12\/2017 \u00e0 18:36",
         "commitment":"",
         "showUrl":"https:\/\/presdecheznous.fr\/annuaire#\/fiche\/id\/AEP",
         "editUrl":"https:\/\/presdecheznous.fr\/elements\/edit\/AEP"
      },

```

## Description
```
data: [{
    id: string,
    name: string,
    geo: {
        latitude: float,
        longitude: float,
    },
    sourceKey: string (origine de l'information),
    address: {
        streetAddress: string,
        addressLocality: string (ville),
        postalCode: string,
        addressCountry: string (pays),
    },
    createdAt: date (dd/mm/aaaa à hh:mm),
    updatedAt: date (dd/mm/aaaa à hh:mm),
    categories:[8,7,4] (Données accessibles depuis l'uri https://transiscope.gogocarto.fr/api/gogocartojs-conf.json) (plus de détails sur la page wiki des catégories)
    website: string (site de l'entité),
    abstract: string (descriptif de l'entité),
    updatedAt: date (dd/mm/aaaa à hh:mm),
    commitment: string (vide),
    showUrl: string (pour afficher la fiche de l'entité),
}]
```