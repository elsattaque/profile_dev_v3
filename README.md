# Profil développeur interactif – Version 3

## Description de l'application

Cette application Android affiche le profil d'une développeuse : avatar, nom, rôle, description, compétences, projets et contact. C'est une évolution de la version 2.
L'application est maintenant interactive :
- rechercher un projet par son titre, une technologie ou sa description ;
- ajouter ou retirer un projet des favoris (icône cœur) ;
- afficher tous les projets ou uniquement les favoris ;
- voir le nombre de projets affichés, qui change avec la recherche et le filtre ;
- afficher ou masquer les informations de contact.

Les données restent locales et écrites dans le code Kotlin.

## États gérés par l'application

Dans le ViewModel (classe ProfileUiState) :
- searchQuery : le texte de recherche
- showOnlyFavorites : le filtre "favoris uniquement"
- favoriteProjectIds : les identifiants des projets favoris
- projects : la liste de projets affichée (filtrée)

Dans un composable (état local) :
- showContact : afficher ou masquer les informations de contact

## État local

> Quel état avez-vous conservé directement dans un composable et pourquoi ?

L'état showContact est conservé dans le composable ContactSection avec rememberSaveable { mutableStateOf(false) }.
C'est un simple état d'affichage qui ne concerne que cette zone de l'écran : il n'a pas d'impact sur les projets ni sur le reste de l'application, donc il n'a pas besoin d'être dans le ViewModel. rememberSaveable permet de garder la valeur si l'écran est recréé (rotation par exemple).

## State Hoisting

> Pourquoi votre composable d'écran principal peut-il être considéré comme stateless ?

ProfileScreen ne stocke aucun état principal : il reçoit les valeurs (projects, searchQuery, showOnlyFavorites, favoriteProjectIds) en paramètres et les actions de l'utilisateur sous forme de callbacks (onSearchQueryChange, onToggleFavoritesFilter, onFavoriteClick). Il ne fait qu'afficher et signaler les événements, il ne décide pas comment l'état est stocké. C'est pour ça qu'il peut être utilisé directement dans les previews avec des valeurs fixes.

## ViewModel

> Quel est le rôle de votre ViewModel dans cette application ?

ProfileViewModel gère l'état principal de l'écran. Il contient la liste complète des projets, et il met à jour l'état quand l'utilisateur tape une recherche, active ou désactive le filtre favoris, ou ajoute / retire un favori. À chaque action, il recalcule la liste des projets affichés avec la fonction filterProjects. Il ne dépend d'aucun composant Compose.

## StateFlow

> Comment l'interface est-elle informée lorsqu'un état change ?

Le ViewModel garde un MutableStateFlow privé (_uiState) qu'il est le seul à pouvoir modifier, et expose une version publique en lecture seule (uiState, un StateFlow). Quand une action arrive, il publie un nouvel état avec update { copy(...) }.
Le container collecte ce StateFlow avec collectAsState() : à chaque nouvel état publié, Compose recompose l'écran avec les nouvelles valeurs, et l'interface se met à jour toute seule.

## Organisation du code

- ProjectUi : les données d'un projet (id, title, description, technologies)
- ProfileUiState : l'état de l'écran (projets affichés, recherche, filtre, favoris)
- ProfileViewModel : gère l'état et les actions (recherche, filtre, favoris)
- ProfileContainer : récupère le ViewModel, collecte le StateFlow et transmet l'état et les fonctions du ViewModel à l'écran
- ProfileScreen : écran principal stateless, reçoit les valeurs et les callbacks
- ProfileCard : la fiche qui affiche tout le contenu dans une LazyColumn
- ProjectSearchField : le champ de recherche
- ProjectCard : la carte d'un projet avec son bouton favori
- ContactSection : la zone de contact avec son état local (afficher / masquer)
- ProfileHeader, ProfileAvatar, SkillItem, ContactField, AvailabilityBanner, ActionButton : composables réutilisés des versions précédentes

Deux previews utilisent directement ProfileScreen, sans ViewModel :
- recherche vide, tous les projets, aucun favori (thème clair) ;
- recherche "Kotlin", filtre favoris activé, deux projets favoris (thème sombre).

## Capture d'écran

![Capture de l'application](CaptureEcranV3.png)
