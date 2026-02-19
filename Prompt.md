# Vous souhaitez créer une application similaire ou développer un fork de cette application ? Voici le prompt utilisé sur ChatGPT/Codex :

Je souhaite créer une application en HTML/CSS/JS.

Cette dernière permet de suivre les immersions d'un élève d'un établissement A dans un établissement B.

Un premier onglet permet de créer une immersion.
Dans une première partie, on crée un élève, en saisissant son établissement d'origine, son nom, son prénom et sa classe. Sa classe en une case en saisie libre.
Une deuxième partie permet de créer l'immersion. On saisit l'établissement d'accueil et le cursus demandé. Le cursus demandé est une saisie libre. Ensuite on peut valider cette immersion.

Un deuxième onglet permet de lister les immersions futures, en cours et passées (en comparant la date de fin d'immersion avec la date du jour). Des filtres sont disponibles pour obtenir les immersions par établissement d'origine, par classe d'origine, par établissement d'accueil et par cursus demandé. Sur cet onglet, on pourra indiquer l'avancement de ces immersions parmi. plusieurs états :
1. Immersion demandée par l'élève
2. Document donné à l'élève
3. Document complété rendu par l'élève
4. Immersion demandée à l'établissement
5. Réponse positive de l'établissement
6. Réponse négative de l'établissement
7. Immersion terminée - En attente du bilan d'immersion
8. Immersion terminée - Bilan d'immersion reçu
La carte change de couleur en fonction du statut de l'immersion.

On pourra aussi supprimer l'immersion grâce à une icône poubelle.

Un placeholder de bouton "Exporter en PDF" sera présent pour chaque immersion. Il permettra de générer un document de demande d'immersion, cette fonction sera ajoutée plus tard. Il est inutile de le coder maintenant.

Un troisième onglet nommé "Demande de réaffectation" permet de lister les immersions passées et de leurs apposer un des états suivant :
- Pas de demande de réaffectation
- Réaffectation demandée par l'élève - Dossier à donner à l'élève
- Dossier de demande de réaffectation donné à l'élève
- Dossier de demande de réaffectation rendu par l'élève
- Dossier de demande de réaffectation envoyé au FoQualE
- Réaffectation acceptée par la DSDEN
- Réaffectation refusée par la DSDEN
L'état d'avancement de l'immersion sera affiché sur chaque demande. En fonction de cet état, le bord s'éclairera d'une couleur différente au survol.

Une case "Ne pas faire apparaitre les réaffectations traitées" sera disponible. Elle filtrera les demandes de réaffectation acceptée par la DSDEN et refusées par la DSDEN

On pourra aussi supprimer l'immersion grâce à une icône poubelle.

Un placeholder de bouton "Exporter en PDF" sera présent pour chaque réaffectation. Il permettra de générer un document de demande de réaffectation, cette fonction sera ajoutée plus tard. Il est inutile de le coder maintenant.

Un quatrième onglet servira de tableau de bord. Dans ce tableau de bord, on pourra trouver 4 cartes récapitulant le nombre d'immersions demandées, d'avis positifs et d'avis négatifs, 2 cartes récapitulant le nombre de réaffectations demandées, acceptées ainsi qu'un tableau récapitulant le nombre d'immersions avec en ligne chaque établissement d'origine et en colonne chaque établissement d'accueil. entre les différents établissements ainsi qu'un tableau représentant les statistiques d'immersions et de réaffectation

Le style sera inspiré du Material design et du glassmorphisme, les couleurs principales seront #420E1B et #E61F52. Un pop-up signalera la création d'une immersion ainsi que les changements d'état d'une immersion ou le changement d'état d'une réaffectation.

Les données pourront être enregistrées au format JSON et réimportées plus tard. l'export par défaut se fait a la racine de l'application.