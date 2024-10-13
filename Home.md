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
	2. Cloner le dépôt Odoo. Exécuter la ligne de commande suivante : `git clone https://github.com/odoo/odoo.git`
	3. Installer PostgreSQL. Exécuter les lignes de commande suivante : 
		`sudo apt install postgresql postgresql-client`
		`sudo -u postgres createuser -d -R -S $USER`
		`createdb $USER`
	4. Installer les dépendances :
		`cd odoo`
		`sudo ./setup/debinstall.sh`
4. Lancer Odoo
	1. Exécuter la ligne de commande suivante : `python3 odoo-bin -d arru --without-demo=all` ('arru' étant le nom de la base de données)
	2. Odoo devrait être accessible à l'adresse [http://localhost:8069](http://localhost:8069)
	3. Se connecter avec le compte administrateur de base : utilisez admin comme adresse email et, à nouveau, admin comme mot de passe
5. Configurer Odoo ([documentation](https://www.odoo.com/documentation/17.0/fr/applications.html))
	1. Créer un mot de passe pour la base de donnée : [http://localhost:8069/web/database/manager](http://localhost:8069/web/database/manager)
	2. Dans les paramètres généraux, ajouter la langue française et passer en Français
	3. Dans les paramètres généraux, mettre à jour les informations concernant l'association et les utilisateurs
	5. Dans la liste des applications activer l'application "Point de Vente"
	5. Dans les paramètres d'inventaire, section Produits, activer les unités de mesure