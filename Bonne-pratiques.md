# Bonnes pratiques

## Commits

Syntaxe standardisée des commits : <type>(<scope>): <description>

### Les types:
	
feat => feature  
fix => bug fix  
doc => documentation  
refactor => improve code  
test => when adding missing tests  
chore => maintain devops, librairy  
spike => research  

### Le scope:
	
Le scope peut être: project, front ou back

### La description:

Doit être au présent, en anglais, sans majuscule et expliquer ce que fait le commit

## Récupérer le projet

Pour récupérer le projet utiliser la commande `git clone https://github.com/LeopoldBriand-bot/DizifyMusic.git`
Puis dans le dossier front : `npm ci`  
**Ne pas utiliser `npm install` si l'on ajoute pas de nouvelles dépendances !**