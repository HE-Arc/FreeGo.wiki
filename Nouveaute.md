# Nouveauté depuis la présentation
Vous trouverez ci-dessous la liste de toutes les modifications faites depuis la présentation, avec si nécessaire quelques explications.

* Modification de l'onglet settings (en bas, tout à droite), pour proposé de se connecté si ce n'est pas le cas ou la création de compte.
* Amélioration de la validation des formulaires pour la création de Free Go.
* Simplification du code dans forms.py et des templates en utilisant la classe ModelForm.
* Correction de quelques problèmes d'affichage
* Ajout de la possibilité de voir la liste de nos réservations
* Création de notre propre classe User, chose recommandé dans la doc mais qui à nécéssité la suppression de toutes les anciennes migrations (du aux limites de Django par rapport aux dépendances dynamiques: https://docs.djangoproject.com/en/3.0/topics/auth/customizing/)
