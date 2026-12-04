# Aliou Prep

Site de révision autonome, en français, pour préparer les admissions en école d’ingénieurs après un BUT Génie mécanique et productique.

## Utiliser le site

Ouvrir `index.html` dans un navigateur pour une consultation simple. Les QCM, fiches, filtres et statistiques fonctionnent localement ; les résultats sont conservés dans le stockage du navigateur.

Pour installer l’application sur ordinateur ou téléphone, publier le contenu de ce dossier sur un hébergeur HTTPS (par exemple GitHub Pages, Cloudflare Pages ou Netlify), puis utiliser « Installer l’application » dans le navigateur sur ordinateur ou « Ajouter à l’écran d’accueil » sur téléphone. Un serveur local sécurisé (`localhost`) convient aussi au développement. Le mode hors ligne est assuré par le service worker après la première visite.

## Contenu

- Tableau de bord avec suivi local des résultats et domaines travaillés.
- Banque d’exercices avec QCM à réponse unique et séries de cinq assertions Vrai/Faux, inspirées des formats distincts observés dans les annales ENS/Concours B.U.T. et Arts et Métiers. Les thèmes couvrent notamment les maths, la RDM, les torseurs, la géométrie, les matériaux et l’industrialisation.
- Choix du niveau, du format, du barème négatif et de la durée (15, 30, 90 ou 120 minutes). Les corrections des assertions Vrai/Faux expliquent chaque proposition.
- Génération locale de 5 variantes nouvelles à chaque clic. Elles sont ajoutées à la banque persistante du navigateur ; les paramètres numériques et corrections sont recomposés automatiquement. Des croquis SVG illustrent la flexion, les sections, les tolérances, les poutres et les forces.
- Rubrique Oral blanc avec sujets de synthèse inspirés des rapports d’entretien, minuteur de préparation de 30 minutes, questions de jury et notes enregistrées localement.
- Import et export de packs de questions en JSON pour les partager entre camarades.
- Répertoire de 20 écoles et voies à examiner, avec recherche et filtres BUT2/BUT3.
- Fiches de révision interactives, conseils de candidature et bibliothèque de liens officiels vers notices, rapports de jury et brochures PDF.
- Rubrique « Aliou t’invite » pour préparer une invitation et sélectionner les rubriques proposées.
- Mise en page responsive et configuration PWA installable.

Les annales fournies ont servi à relever les formats, barèmes, thèmes et attentes des jurys ; les exercices du site sont des créations originales d’entraînement et ne reproduisent pas leurs questions. La génération crée des variantes paramétrées sur l’appareil ; elle ne sollicite pas de modèle d’IA en ligne. Pour les sujets, rapports de jury, spécialités, calendriers et conditions d’admission, consulter les liens officiels du site. La liste d’écoles est un premier repérage et n’est pas exhaustive ; l’éligibilité d’un BUT GMP dépend de la spécialité, de la session et parfois du niveau/classement.

La rubrique d’invitation permet d’exporter un fichier que les camarades peuvent importer afin d’ajouter des questions. Dans cette version sans serveur, les cases de partage servent à préparer le contenu proposé ; elles ne constituent pas un contrôle d’accès. Des comptes, une base de données hébergée et des règles d’autorisation côté serveur seront nécessaires pour donner/révoquer de vrais droits par personne, gérer des groupes et synchroniser la progression entre appareils.
