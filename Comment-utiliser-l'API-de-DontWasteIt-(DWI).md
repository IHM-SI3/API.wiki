Welcome to the API wiki!

token est une clé privé qui permet d'utilisé les partie "senssible de l'api"

| Route | Méthode | Paramètres | Explication |
|-|-|-|-|
| /user/:id | GET | id | Récupère les informations publique d'un utilisateur (prénom, id, date de création du compte)|
| /user | POST | token, session_token | Récupère les informations d'un utilisateur (sauf mot de passe) |
| /user/register | POST | token, form_infos | Permet a un utilisateur de s'inscrire |
| /user/login | POST | token, username, password | Permet de vérifier si les identifiants correspondent et renvoie un token de session |
| /user/logout | POST | token, session_token | Permet de supprimer le token de session est donc de faire en sorte que l'utilisateur soit déconnecté |
| /user/delete | DELETE | token, session_token, password | Permet de supprimer un utilisateur |
| /user/edit | PUT | token, session_token, password, form infos | Permet de modifier un utilisateur |
| /inventory/:id | GET | id | Récupère les informations publique d'un inventaire + les info publique de son propriétaire |
| /inventory | POST | token, session id | Récupère toutes les informations de touts les inventaire de l'utilisateur connecté et ce qui lui son partagé |
| /inventory/create | POST | token, session_token, form_infos | Créer un nouvel inventaire |
| /inventory/delete | DELETE | token, session_token, inventory_id | Supprime un inventaire |
| /inventory/edit | PUT | token, session_token, inventory_id, form_infos | Modifie les informations d'un inventaire |
| /inventory/product/:id | GET | id | Récupère les informations du produit |
| /inventory/product| POST | token, session_token, inventory_id | Récupère tout les produits dans un inventaire |
| /inventory/product/add | POST | token, session_token, inventory_id, form_infos | Ajoute un produit dans un inventaire |
| /inventory/product/edit | PUT | token, session_token, inventory_id, product_id, form_infos | Modifie un produit dans un inventaire |
| /inventory/product/delete | DELETE | token, session_token, inventory_id, product_id| Supprime un produit dans un inventaire |