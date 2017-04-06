# Architecture du site

Afin de mener à bien notre projet nous avons découpé le site de l’ASPTT en 6 Bundles distincts. Un Bundle est un ensemble de fichiers et de répertoires permettant d’implémenter une ou plusieurs fonctionnalités.

## AppBundle :
C’est le cœur de l’application, ce Bundle contient toutes les templates (public, admin, layout) et tous les Controllers qui gère l’affichage des pages « publiques » (« Planning », « Info », « Team », « Post », « Contact ») et la page d’accueil d’administration.

## EventBundle : 
Ce Bundle gère la partie « Blog » du site, il est constitué de trois entités : 
* « Post » l’article de l’événement, est aussi liée avec l’entité « Image », qui est dans le TeamBundle. 
* « PostCategory » (catégorie « Handball » et « Club »).
* « Seo » pour le référencement. 
La partie administration est composée d’un CRUD, le PostRepository contient des méthodes permettant de trier les « Posts » par catégorie, par date et de s’assurer qu’ils soient validés pour être afficher.
[[https://github.com/manolo317/fil-rouge/blob/dev/images-wiki/post.png|alt=bdd eventbundle]]

## InfoBundle :
Il s’occupe de l’édition des pages d’informations du site (« Histoire du club », « Charte » et « Edito ») avec ses entités associés et un CRUD avec seulement les méthodes Update et Read.
[[https://github.com/manolo317/fil-rouge/blob/dev/images-wiki/info.png|alt=bdd infobundle]]

## PlaceBundle :
Il permet de gérer les gymnases, entité « Place » et est en relation avec les modules Planning et Team (cf. schéma), pour associer des lieux aux matchs et entrainements. Il contient un CRUD.

## PlanningBundle :
Ce module s’occupe de la gestion des plannings (planning annuel des matchs, planning week-end et planning des entrainements) (cf. schéma). Pour cela, il y a quatre entités :
* « DateEvent » : les entités dates, où on ajouter et supprimer des matchs. Gestion (Create et Delete seulement)
* « Event » : les matchs que l’on va lier à un date à une équipe. Gestion CRUD
* « Day » : un tableau de jour de la semaine pour les entrainements.
* « Training » : un entrainement lié à un jour, une équipe, une salle. Gestion CRUD

## TeamBundle :
C’est la partie gestion d’équipe, qui va être lié avec PlanningBundle et UserBundle (cf. schéma).
Il contient trois entités :
*  « Team » : l’équipe qui contient des relations avec les plannings, les matchs et les membres du club. Gestion CRUD.
* « Category » : les équipes sont découpées en plusieurs catégories (Sénior, jeunes, enfants et loisirs).
* « Image » : une image est associée à une équipe, un sytème d’upload est mis en place lors de la création d’une équipe.

## UserBundle :
Il est découpé en deux partie, avec d’un côté la partie administration et sécurité, et de l’autre la partie membres du club.
Côté administration, on a utilisé le bundle FOSUserBundle, qui sécurise la partie administration du site, avec un Firewall et son accès authentifié et sécurisé. Avec l’entité « Admin » qui étend le « BaseUser » de FOSUserBundle. Pour modifier l’admin (username, password, role) voir la liste des commandes.
La partie membres du club contient deux entités :
* « User » : le membre du club, lié ou non à une équipe. Gérer par un CRUD
* « Position » : le rôle d’un membre dans le club (on peut en avoir plusieurs). Possibilité d’ajouter un rôle avec un CRUD.
[[https://github.com/manolo317/fil-rouge/blob/dev/images-wiki/bdd.png|alt=bdd]]






