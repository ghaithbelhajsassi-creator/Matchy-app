# Matchy 💘 — application de matching (Symfony 7.4 + Doctrine)

## Fonctionnalités

**Cœur de l'app**
- Inscription anti-énumération avec vérification d'email (jetons SHA-256 valables 24h, renvoi limité, lien sur `/login` si non vérifié), date de naissance contrôlée (18 à 99 ans) et consentements RGPD horodatés
- Connexion, déconnexion protégée par CSRF (`POST /logout`), mot de passe oublié (`/forgot-password` / `/reset-password/{token}`, jetons SHA-256 valables 1h, invalidation de session)
- Changement de mot de passe (`/profile/password`) et politique de mots de passe robustes (`StrongPassword` : 8 à 4096 car., entropie moyenne, contrôle `NotCompromisedPassword(skipOnError: true)`)
- Profil modifiable (pseudo, date de naissance / âge calculé automatiquement, ville, bio, genre, tranche d'âge recherchée, 0 à 8 centres d'intérêt)
- **Multi-photos** : jusqu'à 6 photos par profil (JPEG/PNG/WebP, 5 Mo max, ré-encodage JPEG sans EXIF via GD si activé), réordonnancement et suppression ; servies via `/photo/{id}` avec contrôle d'accès strict
- **Découvrir** : filtres par ville, genre et tranche d'âge ; tri SQL par nombre de centres d'intérêt en commun décroissant ; exclusion des profils déjà swipés, bannis, non vérifiés ou bloqués ; boutons ❤️ Like / ✖ Passer / 🚩 Signaler / 🚫 Bloquer
- **Matchs & Chat** : match automatique sur like mutuel, liste avec badge de non-lus, rafraîchissement AJAX toutes les 3 secondes, suppression de message, vidage de conversation, signalement d'un message reçu, blocage depuis le chat

**Sécurité, Audit & RGPD**
- `User` implémente `EquatableInterface` : un compte banni, non vérifié ou dont le mot de passe vient d'être changé est déconnecté à la requête suivante
- **2FA TOTP** (`scheb/2fa-bundle`, secret chiffré AES-256-GCM en base, QR code SVG généré localement via `endroid/qr-code`, 8 codes de secours hachés à usage unique, limiteur `two_factor`) : **obligatoire pour `ROLE_ADMIN`** (désactivable en dev uniquement via `APP_DISABLE_ADMIN_2FA=1` quand `kernel.debug=true`), optionnelle pour les utilisateurs
- Protection CSRF sur toutes les actions POST, déconnexion et formulaires (`csrf.yaml` stateless + `isCsrfTokenValid()`)
- Limiteurs de débit (`rate_limiter.yaml`) : login (`5 / 15 min`), `two_factor` (`5 / 5 min`), inscription (`5 / h`), swipes (`60 / min`, `10 / min` si suspect), chat (`30 / min`, `5 / min` si suspect), signalements (`5 / h`), mot de passe oublié (`5 / h` IP, `3 / h` email), renvoi de vérification (`3 / h` IP/email), changement de mot de passe (`5 / h`), export/suppression RGPD (`3 / h`)
- Détection d'abus (`AbuseDetector`), canal Monolog `security_audit` et **journal d'audit persistant** (`AuditLog`, IP anonymisée, contexte nettoyé) consultable en lecture seule dans `/admin/audit`
- Contrôle d'accès messagerie centralisé dans `ChatVoter` (anti-IDOR) et blocage bidirectionnel (`Block`, `/blocks`)
- Administration (`ROLE_ADMIN`) : gestion des utilisateurs (`/admin`), modération des signalements (`/admin/reports` avec priorité `mineur` en tête de liste), catalogue des intérêts (`/admin/interests`), journal d'audit (`/admin/audit`)
- **RGPD** : pages légales `/cgu` et `/confidentialite`, gestion des consentements versionnés (`/consent`, `app.terms_version`), export JSON des données personnelles (`/profile/export` avec `Cache-Control: no-store, private`), suppression complète du compte avec mot de passe actuel (`/profile/delete-account`)
- En-têtes de sécurité et CSP stricte en production (`SecurityHeadersListener`, aucun JS/CSS inline)

## Configuration locale

Dans `.env.local` (MariaDB/MySQL) :
```dotenv
DATABASE_URL="mysql://root:@127.0.0.1:3306/matchy?serverVersion=10.4.32-MariaDB&charset=utf8mb4"
# Optionnel en dev (sinon les liens de vérification/reset s'affichent à l'écran en mode debug uniquement) :
# MAILER_DSN=smtp://user:pass@smtp.example.com:587
# Optionnel en dev uniquement pour tester sans scanner un QR TOTP avec un compte admin :
# APP_DISABLE_ADMIN_2FA=1
```

## Base de données, fixtures et maintenance

Sur une base vide :
```bash
php bin/console doctrine:database:create
php bin/console doctrine:schema:create
php bin/console doctrine:migrations:version --add --all --no-interaction
php bin/console doctrine:fixtures:load --no-interaction
```
*(Ne jamais charger les fixtures en production.)*

Pour appliquer de nouvelles migrations sur une base existante :
```bash
php bin/console doctrine:migrations:migrate --no-interaction
```

Commandes de maintenance & rétention (`config/services.yaml` : `app.retention.*`) :
```bash
php bin/console app:refresh-ages
php bin/console app:purge-tokens
php bin/console app:purge-audit
php bin/console app:purge-retention
```

## Lancer l'application

```bash
php -S 127.0.0.1:8000 -t public
```

## Comptes de démo (fixtures)

| Rôle | Email | Mot de passe |
|---|---|---|
| Admin | `admin@matchy.test` | `admin123` |
| Membre | `lina@matchy.test` | `password` |
| Membre | `yassine@matchy.test` | `password` |

*(En production, configurer la 2FA TOTP dès la première connexion admin.)*

## Vérification & Tests

```bash
php bin/console doctrine:schema:validate
php bin/console lint:container
php bin/console lint:twig templates
php bin/console lint:yaml config
php bin/phpunit --display-deprecations --display-warnings
```
