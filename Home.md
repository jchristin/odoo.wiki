## Installation 
1. Installer [Debian](https://www.debian.org/download) sur un ordinateur qui va servir de serveur Odoo. Une autre distribution Linux peut être utilisée mais le reste de ce document part du principe que vous utilisez Debian.
2. Ajouter l'utilisateur à la liste des *sudoers*
	1. Exécuter les lignes de commande suivantes dans un terminal
		`su - root`
		`usermod -aG sudo username`
		`exit`
	2. Redémarrer l'ordinateur
3. Installer Odoo ([documentation](https://www.odoo.com/documentation/17.0/fr/administration/on_premise/source.html))
	1. Installer Git. Exécuter la ligne de commande suivante : `sudo apt install git`
	2. Cloner le dépôt Odoo. Exécuter la ligne de commande suivante : `git clone https://github.com/jchristin/odoo.git`
	3. Installer PostgreSQL. Exécuter les lignes de commande suivante : 
		`sudo apt install postgresql postgresql-client`
		`sudo -u postgres createuser -d -R -S $USER`
		`createdb $USER`
	4. Installer les dépendances :
		`cd odoo`
		`sudo ./setup/debinstall.sh`
4. Lancer Odoo
	1. Ouvrir un terminal dans le répertoire Odoo
	2. Exécuter la ligne de commande suivante : `python3 odoo-bin`
	3. Odoo devrait être accessible en local à l'adresse [http://localhost:8069](http://localhost:8069) ou [http://192.168.1.10:8069](http://192.168.1.10:8069) sur les autres appareils.
5. Configurer Odoo ([documentation](https://www.odoo.com/documentation/17.0/fr/applications.html))
	1. Le gestionnaire de base de données se trouve à l'adresse [http://localhost:8069/web/database/manager](http://localhost:8069/web/database/manager)
	1. Dans les paramètres généraux, mettre à jour les informations concernant l'association et les utilisateurs
	2. Dans la liste des applications activer l'application "Point de Vente"
	3. Dans les paramètres d'inventaire, section Produits, activer les unités de mesure
        4. Dans les paramètres Point de Vente > Périphériques connectés, cocher IotBox et balance électronique puis renseigner l'adresse IP : 192.168.1.12:80

## Sauvegarde
- Penser à faire des sauvegardes régulières de la base de données, idéalement tout les jours
- Se rendre à l'adresse [http://localhost:8069/web/database/manager](http://localhost:8069/web/database/manager) et cliquer sur le bouton "backup"