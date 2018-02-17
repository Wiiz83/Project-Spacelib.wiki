Si un répertoire est vide, git l'ignore. Pour y remédier, il faut créer au moins un fichier dans ces répertoires (.gitignore par exemple)

1. Télécharger la ligne de commande git (ou n'importe quelle CLI bash) :  https://git-scm.com/download/win

2. Pendant l'installation, choisir l'option qui permet de remplacer la commande find de windows

2. A la racine du projet, taper cette commande : 

> find . \( -type d -empty \) -and \( -not -regex ./\.git.* \) -exec touch {}/.gitignore \;

http://www.commandlinefu.com/commands/view/5297/add-.gitignore-files-to-all-empty-directories-recursively-from-your-current-directory