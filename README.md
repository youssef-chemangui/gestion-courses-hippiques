# Gestion des commandes — Tartines d'Autrefois × Pâtisserie Lallemand

Application web (HTML / CSS / JavaScript) hébergée sur Netlify, avec Supabase pour la base de données, la synchronisation entre tablettes, les photos et les comptes.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Pages de l'application |
| `style.css` | Mise en forme |
| `app.js` | Logique : connexion, commandes, gâteaux, corbeille, équipe |
| `supabase-connexion.sql` | Création des profils, des rôles, des droits d'accès et du compte administrateur |
| `supabase-mise-a-jour.sql` | Pseudo automatique et gestion des rôles (à lancer après le précédent) |

## Installation

1. Supabase > SQL Editor : exécuter `supabase-connexion.sql`, puis `supabase-mise-a-jour.sql`.
2. Supabase > Authentication > Sign In / Providers > Email : désactiver **Allow new users to sign up**.
3. Netlify : déployer `index.html`, `style.css` et `app.js` à la racine du site.

## Comptes

- Le pseudo est créé automatiquement : prénom + initiale du nom (`EmilieL`), puis `EmilieL1`, `EmilieL2`… si le pseudo existe déjà.
- L'administratrice crée, supprime et promeut les membres depuis l'onglet **Équipe**.
- Chaque personne peut changer son mot de passe avec le bouton **Mot de passe** en haut à droite.

## Mot de passe oublié

**Un membre** : l'administratrice ouvre l'onglet **Équipe**, clique sur **Nouveau mot de passe** à côté de son nom et lui communique le mot de passe provisoire.

**L'administratrice** : la réinitialisation se fait uniquement depuis Supabase, par le responsable technique.

1. Ouvrir Supabase > SQL Editor > New query.
2. Remplacer `NouveauMotDePasse` (8 caractères minimum) et, si besoin, le pseudo `EmilieL`.
3. Cliquer sur **Run**. Supabase doit afficher « 1 row affected » ; si c'est 0, le pseudo est mal écrit.

```sql
update auth.users
set encrypted_password = extensions.crypt('NouveauMotDePasse', extensions.gen_salt('bf')),
    updated_at = now()
where email = lower('EmilieL') || '@tartines.local';
```

Pour la déconnecter de tous ses appareils (en cas de doute sur la sécurité du compte) :

```sql
delete from auth.sessions
where user_id = (select id from auth.users where email = lower('EmilieL') || '@tartines.local');
```

Ensuite, la personne se connecte avec le mot de passe provisoire et le remplace aussitôt avec le bouton **Mot de passe**.

## Sécurité

- Ne jamais mettre de clé `service_role` dans le code : seule la clé publique (`sb_publishable_...`) est utilisée.
- Ne pas conserver de mot de passe en clair dans les fichiers SQL ou dans les conversations.
- Les adresses `pseudo@tartines.local` sont internes : aucun e-mail n'est envoyé.
