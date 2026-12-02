# Mise à jour Matchy : photos, tranche d'âge, sécurité

## Installation
1. Copier ces fichiers dans le projet (en gardant les chemins).
2. `php bin/console doctrine:migrations:migrate`
3. `php bin/console cache:clear`
4. Vérifier que `extension=gd` est activée dans php.ini (XAMPP : déjà activée en général).

Les anciens utilisateurs n'ont pas de photo (cercle avec leur initiale) et ont la tranche 18-99 par défaut.
