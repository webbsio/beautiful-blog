
# 🔍 Audit technique — Beautiful Blog

## 📌 Observations générales

- Couplage fort dans l'ensemble du projet.
- Des mots de passe et informations sensibles sont exposés dans le code.
- Aucun outil de formatage ou vérification de syntaxe (ESLint, Prettier) n'est configuré.
- Le projet n’exploite pas pleinement l’architecture recommandée avec `app/` dans Next.js (App Router).
- Aucune configuration fournie pour TailwindCSS, ni pour Next.js (`next.config.js`, CORS, etc.).
- L’initialisation de la base de données est directement intégrée dans le code, au lieu d’être isolée dans une image Docker dédiée.

## 📦 `package.json`

- Recommandation : utiliser **pnpm** à la place de npm/yarn pour de meilleures performances, et une meilleure sécurité (empêche les scripts d'installation non désirés).
- Mise à jour nécessaire de `next` vers une version plus récente (la version `15.3.2` contient une vulnérabilité connue).

## 📁 Imports

- Les imports relatifs doivent être corrigés pour éviter les chemins complexes (`../../../`) et permettre une meilleure lisibilité.

## 🧾 Typage et qualité de code

- Absence de typage strict sur certaines réponses de base de données.
- Le type générique `QueryResponse` utilise `any` par défaut : cela doit être typé précisément.
- Certaines fonctions critiques ne spécifient pas le type de retour.

## 🔌 API

- Pas de configuration API centralisée.
- Variables d’environnement manquantes (`.env.local`, etc.).
- Configuration de la base de données absente ou incomplète.
- Aucune directive `import 'server-only'` pour protéger la logique serveur.

## 🗃️ Base de données

- Certaines requêtes SQL peuvent être optimisées.
- Les mots de passe utilisateurs ne sont **pas chiffrés** (⚠️ grave faille de sécurité).
- La logique de base de données n’est pas isolée du reste du code applicatif.
- Recommandation : utiliser un ORM (ex. Prisma) pour améliorer la lisibilité et la réutilisabilité.
- Les fichiers utilitaires (`lib/`) doivent être annotés avec `import 'server-only'`.
- Un middleware devrait être utilisé pour valider les utilisateurs authentifiés.
- Le `JWT_Secret` est codé en dur dans `login/route.ts` (⚠️ extrêmement risqué).

## 🧨 Sécurité et Injection

- La route de connexion est vulnérable aux injections SQL : pas de contrôle strict du `body`.
- Le token JWT n’est pas vérifié contre une clé secrète.
- Aucune expiration de token définie.
- Les données sensibles sont stockées dans `localStorage` au lieu de cookies `httpOnly`.
- Recommandation : utiliser des cookies sécurisés (`__Secure-*`, `Secure`, `SameSite`) transmis via HTTPS.

### Exemple de code concerné :

```ts
useEffect(() => {
  const token = localStorage.getItem('token');
  if (token) {
    setIsLoggedIn(true);

    if (typeof window !== 'undefined') {
      window.globalState.isLoggedIn = true;
    }

    router.push('/admin');
  }
}, [router]);
```

## 🔐 Problème d’authentification Admin

- On peut accéder à `/admin` tant que le token existe en localStorage, **sans aucune vérification cryptographique**.
- L’accès ne vérifie pas la validité du token (signature, expiration).
- Des données utilisateurs sont directement extraites du localStorage sans validation.

### Exemple de code concerné :

```ts
useEffect(() => {
  const token = localStorage.getItem('token');
  if (!token) {
    router.push('/login');
    return;
  }

  const userDataStr = localStorage.getItem('user');
  if (userDataStr) {
    try {
      const userDataObj = JSON.parse(userDataStr);
      setUserData(userDataObj);
      setIsLoggedIn(true);

      if (typeof window !== 'undefined') {
        window.globalState.isLoggedIn = true;
        window.globalState.userData = userDataObj;
      }
    } catch (err) {
      console.error('Erreur lors de la lecture des données utilisateur:', err);
    }
  }

  fetchTags();
}, []);
```

## ✏️ Création d’articles (Posts)

- La logique de création de post dupliquée alors qu’elle existe déjà côté route API.
- Trop de logique dans la page `route.ts` du post.
- La validation de l’utilisateur (`isLoggedIn`) devrait être faite côté middleware et non dans le formulaire.
- Le corps de la requête `POST` n’est pas validé.
- Les réponses de l’API ne sont pas typées.

## 🎨 Interface utilisateur (UI)

- Absence de `ErrorBoundary` dans le layout global.
- Pas de `generateMetadata()` ni `generateStaticParams()` pour la page de connexion (donc pas de pré-render).
- Le formulaire de connexion est monolithique :
  - Doit être **découpé en un composant dédié**
  - Doit utiliser **React Hook Form** et **Zod** pour une validation structurée
- Les composants client (`use client`) ne sont pas isolés — toute la page est rendue côté client.
- Aucune utilisation des **Server Components** de Next.js.
- Les formulaires ne sont ni typés ni validés.

## 🧾 Problèmes liés au layout principal

- Le script injecté via `dangerouslySetInnerHTML` peut provoquer des attaques XSS.
- Le DOM est manipulé directement (`classList.add/remove`) sans passer par React.
- L’état global est géré via `window.globalState`, ce qui est une **mauvaise pratique**.
- Recommandation : utiliser un **ThemeContext** avec TailwindCSS (`darkMode: 'class'`) pour gérer le thème de manière réactive et sécurisée.

## ✅ Recommandations générales

- Refactoriser la gestion du thème via un context React + Tailwind
- Séparer la logique client et serveur dans les pages
- Sécuriser toutes les opérations sensibles (auth, base de données, tokens)
- Introduire ESLint, Prettier, et `strict` dans `tsconfig.json`
- Ajouter un middleware global pour valider l’authentification
- Protéger le backend avec `server-only` et des imports explicites
- Supprimer tous les usages de `window.globalState`
- Utiliser des cookies sécurisés pour les tokens (et non `localStorage`)
