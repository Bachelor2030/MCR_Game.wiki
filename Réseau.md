# Structure générale
Client : stateless\
Serveur : stateful

A chaque modification de l'état du jeu, ce dernier est envoyé sous forme de fichier JSON aux clients (les deux joueurs). Le serveur est composée d'en tout cas 4 threads :

- 1 pour "bind" les nouvelles connexions.
- 2 pour communiquer avec les joueurs.
- 1 pour la logique du jeu.

Si le joueur envoi une action "légale" (décidée par le back-end), le back-end effectue l'action et renvoi le nouvel état du jeu aux joueurs, si l'action est illégale (pas le tour du joueur en question, pas une action reconnue/possible), il renvoi un code d'erreur indiquant le problème.

Il y aura donc un serveur, crée par un des deux joueurs, qui gère toute la logique du jeu et deux clients qui ne font qu'afficher ce qu'ils reçoivent du serveur. Les clients parsent le json et re-créent l'état du jeu, qu'ils affichent dans la GUI. Il s'occupent aussi de récupérer les actions entrées par les joueurs et les envoient au serveur.

# Codes d'erreur
_a définir_

# Représentation JSON du jeu
- Init game: [once]
	- \# de lignes
	- longueur d'une ligne
	- [Player specific] Add x shown cards to hands [Card, Card...]
	- [Player specific] Your turn (Bool)
	- [Player specific] Player name / enemy name

- Update: [whenever there is something new]
	- Creature: Create at line x pos y [Creature]
	- Creature: Move at line x pos y, z steps
	- Creature: Change x HP (still alive)
	- Creature: Change x armor
	- Creature: Change x AP
	- Creature: Change x MP
	- Creature: Change x Damage
	- Creature: Put to sleep
	- Creature: Stop sleeping
	- Creature: Die
	- Player: Change card at pos x
	- Player: Add card [Card]
	- Trap: New Trap at line x pos y [Trap]
	- Dofus: Line x, Enemy (Bool), reveal
	- Dofus: Line x, Enemy (Bool), remove x health

- Objects representation:
	- [Card]:
		- Card sprite
		- AP Cost
		- Description
		- Either:
			- Creature card
				- HP
				- MP
				- Damage
			- Trap card
			- Spell card
	- [Creature]:
		- Sprite name
		- HP
		- Armor
		- MP
		- Damage
		- Sleeping?
	- [Trap]:
		- Sprite
	- [Dofus]
		- Hidden (Bool)
		- HP