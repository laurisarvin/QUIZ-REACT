# Q1
le problème est que le composant retourne 2 éléments JSX sans éléments parents

function Titre() {
return (
<>
<h1>Verdure</h1>
<p>La jardinerie de quartier</p>
</>
);
}

# Q2

 C'est l'option b
 b.function Carte({ titre }) { … }

 # Q3

Le paragraphe affiche 3.

On ne peut pas simplement utiliser n = n + 1, car modifier directement une variable d'état ne déclenche pas le nouveau rendu du composant. Il faut utiliser setN.

# Q4

map() renvoie un nouveau tableau contenant un élément CartePlante pour chaque plante du tableau plantes.

La propriété key permet à React d'identifier chaque élément de la liste de manière unique et de gérer efficacement les mises à jour.


# Q5

il affichera Lyon et Bron en minuscule

# Q6

. Cas 1 : il affiche le panier est vide
. Cas 2: Rien ne s'affiche car 0 est considéré comme une valeur fausse

# Q7

C'est l'option B

# Q8

L'état du panier doit être placé dans le composant parent commun à CartePlante et Panier, par exemple App.

Le parent transmet une fonction à CartePlante avec les props. Lorsque l'utilisateur clique sur Ajouter , cette fonction met à jour le panier.


# Q9

Il manque onChange c'est pour cela

# Q10

Il faut ajouter await

# Q11
C'est Faux car Une réponse HTTP 404 ne déclenche pas automatiquement le catch de fetch. Il faut vérifier la propriété response.ok pour détecter les erreurs HTTP.


# Q12

data.nom retourne undefined parce que data est un tableau contenant plusieurs objets, et non un objet directement.

Pour obtenir le nom de la première commune, on écrit : data[0].nom


# Q13

1-b
2-c
3-a

# Q14

le fetch est appelé dans le corps du composant, donc à chaque rendu  comme setCommunes provoque un nouveau rendu, cela crée une boucle infinie de requêtes. 

On l'évite avec useEffect(() => { charger(); }, []), qui exécute le chargement une seule fois au montage.

# Q15

1. Au premier affichage, la variable d’état ouvert est initialisée à false grâce à useState(false).

On affiche donc :

- Le nom du produit (nom) comme titre.
- Un bouton « Détails ».
- Le prix n'est pas affiché.

2. Lorsqu'on clique sur le bouton, setOuvert(!ouvert) inverse la valeur de ouvert.

Elle passe de false à true.

On affiche alors :

- Le nom du produit.
- Le bouton devient « Masquer ».
- Le prix (prix) apparaît avec le symbole €.

3. Les props de Fiche sont :

- nom : le nom du produit.
- prix : le prix du produit.

# Q16:

1. Erreur : On modifie directement le tableau lus au lieu de créer un nouveau tableau, ce qui n'est pas recommandé en React.

2. Erreur : On réutilise la même référence du tableau, donc React peut ne pas détecter le changement.
3. Erreur : Chaque élément créé par map() doit avoir une propriété key unique pour aider React à identifier les éléments.
4. Erreur : Le texte « Lu » est affiché systématiquement, même lorsque le livre n'a pas été marqué comme lu ; il faut vérifier si son identifiant est présent dans lus.

# Q17:
L'ordre est 
A - C - B



