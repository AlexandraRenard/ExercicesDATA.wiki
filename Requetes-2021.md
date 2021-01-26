Welcome to the ExercicesDATA wiki!

#Requetes pour trouver des femmes  stylistes italiennes
PREFIX bd: <http://www.bigdata.com/rdf#>
PREFIX wikibase: <http://wikiba.se/ontology#>
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
select distinct ?personneLabel 
where {
?personne wdt:P31 wd:Q5 . #pour chercher des personnes humaines
 
?personne wdt:P21 wd:Q6581072 . # pour chercher des femmes
?personne wdt:P106 wd:Q3610436 . #qui occupe la fonction de styliste
?personne wdt:P27 wd:Q38 . #qui sont italiennes
SERVICE wikibase:label { 
bd:serviceParam wikibase:language "fr,en"}
}
