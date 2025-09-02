## Base de donnée
### MCD
<img width="768" height="638" alt="image" src="https://github.com/user-attachments/assets/fb5b4966-648a-457e-b419-6318b9f82401" />

### MLD
<img width="714" height="246" alt="image" src="https://github.com/user-attachments/assets/ce81ce31-3aa4-47f7-bb2e-95794b5f86e8" />


## Routes
### Types de routes

### Pizzas
- **GET** `/pizzas` → Liste toutes les pizzas  
- **GET** `/pizzas/:id` → Récupère une pizza par son ID  
- **POST** `/pizzas` → Ajoute une nouvelle pizza  
- **PUT** `/pizzas/:id` → Met à jour une pizza existante  
- **DELETE** `/pizzas/:id` → Supprime une pizza  

### Ingrédients
- **GET** `/ingredients` → Liste tous les ingrédients  
- **POST** `/ingredients` → Ajoute un ingrédient  
- **DELETE** `/ingredients/:id` → Supprime un ingrédient  

### Catégories
- **GET** `/categories` → Liste toutes les catégories  
- **POST** `/categories` → Ajoute une catégorie  
- **DELETE** `/categories/:id` → Supprime une catégorie  

---

## Modélisation de la base de données

- **Pizza** : représente chaque pizza proposée (*nom, prix, image*).  
- **Ingrédient** : liste tous les ingrédients disponibles.  
- **Pizza_contien_Ingrédient** : table de liaison (*relation N–N*) qui relie les pizzas à leurs ingrédients.  




