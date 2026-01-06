# 🛒 Projet 1 : Plateforme E-commerce Simple

## 📋 Description du Projet

Développer une API RESTful pour une plateforme e-commerce permettant la gestion de produits, catégories, commandes et paniers. L'application doit gérer deux types d'utilisateurs : **Clients** et **Vendeurs**.

---

## 🎯 Objectifs Pédagogiques

- Maîtriser l'authentification JWT avec Laravel Sanctum
- Implémenter des opérations CRUD complètes
- Gérer les relations Eloquent (OneToMany, ManyToMany)
- Valider les données avec les Form Requests
- Créer une collection Postman organisée

---

## 🗄️ Schéma de Base de Données

### Tables et Relations

```
┌─────────────────┐       ┌─────────────────┐
│     users       │       │   categories    │
├─────────────────┤       ├─────────────────┤
│ id              │       │ id              │
│ name            │       │ name            │
│ email           │       │ description     │
│ password        │       │ image           │
│ role            │       │ created_at      │
│ phone           │       │ updated_at      │
│ address         │       └────────┬────────┘
│ created_at      │                │
│ updated_at      │                │ 1:N
└────────┬────────┘                │
         │                ┌────────▼────────┐
         │                │    products     │
         │                ├─────────────────┤
         │ 1:N            │ id              │
         │                │ name            │
         │                │ description     │
         │                │ price           │
         │                │ stock           │
         │                │ image           │
         │                │ category_id     │──── FK
         │                │ vendor_id       │──── FK (users)
         │                │ created_at      │
         │                │ updated_at      │
         │                └────────┬────────┘
         │                         │
         │                         │ N:M (via cart_items)
         │                         │
┌────────▼────────┐       ┌────────▼────────┐
│     carts       │       │   cart_items    │
├─────────────────┤       ├─────────────────┤
│ id              │       │ id              │
│ user_id         │──FK   │ cart_id         │──── FK
│ status          │       │ product_id      │──── FK
│ created_at      │       │ quantity        │
│ updated_at      │       │ created_at      │
└────────┬────────┘       │ updated_at      │
         │                └─────────────────┘
         │
         │ 1:N
         │
┌────────▼────────┐       ┌─────────────────┐
│     orders      │       │  order_items    │
├─────────────────┤       ├─────────────────┤
│ id              │       │ id              │
│ user_id         │──FK   │ order_id        │──── FK
│ total_amount    │       │ product_id      │──── FK
│ status          │       │ quantity        │
│ shipping_address│       │ unit_price      │
│ payment_method  │       │ created_at      │
│ created_at      │       │ updated_at      │
│ updated_at      │       └─────────────────┘
└─────────────────┘
```

### Migrations Laravel

#### Migration `users`
```php
Schema::create('users', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('email')->unique();
    $table->string('password');
    $table->enum('role', ['client', 'vendor'])->default('client');
    $table->string('phone')->nullable();
    $table->text('address')->nullable();
    $table->timestamps();
});
```

#### Migration `categories`
```php
Schema::create('categories', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->text('description')->nullable();
    $table->string('image')->nullable();
    $table->timestamps();
});
```

#### Migration `products`
```php
Schema::create('products', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->text('description');
    $table->decimal('price', 10, 2);
    $table->integer('stock')->default(0);
    $table->string('image')->nullable();
    $table->foreignId('category_id')->constrained()->onDelete('cascade');
    $table->foreignId('vendor_id')->constrained('users')->onDelete('cascade');
    $table->timestamps();
});
```

#### Migration `carts`
```php
Schema::create('carts', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->enum('status', ['active', 'converted', 'abandoned'])->default('active');
    $table->timestamps();
});
```

#### Migration `cart_items`
```php
Schema::create('cart_items', function (Blueprint $table) {
    $table->id();
    $table->foreignId('cart_id')->constrained()->onDelete('cascade');
    $table->foreignId('product_id')->constrained()->onDelete('cascade');
    $table->integer('quantity')->default(1);
    $table->timestamps();
});
```

#### Migration `orders`
```php
Schema::create('orders', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->decimal('total_amount', 10, 2);
    $table->enum('status', ['pending', 'confirmed', 'shipped', 'delivered', 'cancelled'])->default('pending');
    $table->text('shipping_address');
    $table->string('payment_method');
    $table->timestamps();
});
```

#### Migration `order_items`
```php
Schema::create('order_items', function (Blueprint $table) {
    $table->id();
    $table->foreignId('order_id')->constrained()->onDelete('cascade');
    $table->foreignId('product_id')->constrained()->onDelete('cascade');
    $table->integer('quantity');
    $table->decimal('unit_price', 10, 2);
    $table->timestamps();
});
```

---

## 🔐 Authentification

### Endpoints d'Authentification

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| POST | `/api/auth/register` | Inscription d'un utilisateur | Public |
| POST | `/api/auth/login` | Connexion d'un utilisateur | Public |
| POST | `/api/auth/logout` | Déconnexion | Authentifié |
| GET | `/api/auth/profile` | Profil de l'utilisateur connecté | Authentifié |
| PUT | `/api/auth/profile` | Mise à jour du profil | Authentifié |

### Corps des Requêtes

#### POST `/api/auth/register`
```json
{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "password123",
    "password_confirmation": "password123",
    "role": "client",
    "phone": "+221771234567",
    "address": "Dakar, Sénégal"
}
```

#### POST `/api/auth/login`
```json
{
    "email": "john@example.com",
    "password": "password123"
}
```

### Réponses Attendues

#### Succès Inscription/Connexion (200/201)
```json
{
    "success": true,
    "message": "Connexion réussie",
    "data": {
        "user": {
            "id": 1,
            "name": "John Doe",
            "email": "john@example.com",
            "role": "client"
        },
        "token": "1|abc123xyz..."
    }
}
```

---

## 📦 CRUD Catégories

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/categories` | Liste des catégories | Public |
| GET | `/api/categories/{id}` | Détail d'une catégorie | Public |
| POST | `/api/categories` | Créer une catégorie | Vendor |
| PUT | `/api/categories/{id}` | Modifier une catégorie | Vendor |
| DELETE | `/api/categories/{id}` | Supprimer une catégorie | Vendor |

### Corps des Requêtes

#### POST/PUT `/api/categories`
```json
{
    "name": "Électronique",
    "description": "Produits électroniques et gadgets",
    "image": "categories/electronique.jpg"
}
```

---

## 🛍️ CRUD Produits

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/products` | Liste des produits | Public |
| GET | `/api/products/{id}` | Détail d'un produit | Public |
| POST | `/api/products` | Créer un produit | Vendor |
| PUT | `/api/products/{id}` | Modifier un produit | Vendor (propriétaire) |
| DELETE | `/api/products/{id}` | Supprimer un produit | Vendor (propriétaire) |
| GET | `/api/products/category/{id}` | Produits par catégorie | Public |
| GET | `/api/vendors/{id}/products` | Produits d'un vendeur | Public |

### Paramètres de Filtrage (GET `/api/products`)

| Paramètre | Type | Description |
|-----------|------|-------------|
| `category_id` | integer | Filtrer par catégorie |
| `min_price` | decimal | Prix minimum |
| `max_price` | decimal | Prix maximum |
| `search` | string | Recherche par nom |
| `sort_by` | string | Tri (price, name, created_at) |
| `sort_order` | string | Ordre (asc, desc) |
| `per_page` | integer | Pagination |

### Corps des Requêtes

#### POST/PUT `/api/products`
```json
{
    "name": "iPhone 15 Pro",
    "description": "Dernier smartphone Apple avec puce A17",
    "price": 899000,
    "stock": 50,
    "category_id": 1,
    "image": "products/iphone15.jpg"
}
```

---

## 🛒 CRUD Panier

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/cart` | Voir son panier | Client |
| POST | `/api/cart/items` | Ajouter au panier | Client |
| PUT | `/api/cart/items/{id}` | Modifier quantité | Client |
| DELETE | `/api/cart/items/{id}` | Retirer du panier | Client |
| DELETE | `/api/cart/clear` | Vider le panier | Client |
| GET | `/api/cart/total` | Calculer le total | Client |

### Corps des Requêtes

#### POST `/api/cart/items`
```json
{
    "product_id": 1,
    "quantity": 2
}
```

#### PUT `/api/cart/items/{id}`
```json
{
    "quantity": 3
}
```

### Réponse GET `/api/cart`
```json
{
    "success": true,
    "data": {
        "id": 1,
        "status": "active",
        "items": [
            {
                "id": 1,
                "product": {
                    "id": 1,
                    "name": "iPhone 15 Pro",
                    "price": 899000
                },
                "quantity": 2,
                "subtotal": 1798000
            }
        ],
        "total": 1798000,
        "items_count": 2
    }
}
```

---

## 📋 CRUD Commandes

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/orders` | Mes commandes | Client |
| GET | `/api/orders/{id}` | Détail d'une commande | Client (propriétaire) |
| POST | `/api/orders` | Créer une commande | Client |
| PUT | `/api/orders/{id}/status` | Modifier le statut | Vendor |
| DELETE | `/api/orders/{id}` | Annuler une commande | Client |
| GET | `/api/vendors/orders` | Commandes reçues | Vendor |

### Corps des Requêtes

#### POST `/api/orders`
```json
{
    "shipping_address": "123 Rue de Dakar, Sénégal",
    "payment_method": "card"
}
```
> **Note**: La commande est créée à partir du panier actif. Le stock est automatiquement décrémenté.

#### PUT `/api/orders/{id}/status`
```json
{
    "status": "shipped"
}
```

### Réponse GET `/api/orders`
```json
{
    "success": true,
    "data": [
        {
            "id": 1,
            "total_amount": 1798000,
            "status": "confirmed",
            "shipping_address": "123 Rue de Dakar",
            "payment_method": "card",
            "created_at": "2025-01-15T10:30:00",
            "items": [
                {
                    "product_name": "iPhone 15 Pro",
                    "quantity": 2,
                    "unit_price": 899000
                }
            ]
        }
    ],
    "meta": {
        "current_page": 1,
        "total": 5,
        "per_page": 10
    }
}
```

---

## ⚡ Fonctionnalités Supplémentaires

### 1. Gestion du Stock

```php
// Dans OrderController lors de la création
public function store(Request $request)
{
    DB::transaction(function () use ($request) {
        // Vérifier et décrémenter le stock
        foreach ($cart->items as $item) {
            $product = $item->product;
            if ($product->stock < $item->quantity) {
                throw new Exception("Stock insuffisant pour {$product->name}");
            }
            $product->decrement('stock', $item->quantity);
        }
        // Créer la commande...
    });
}
```

### 2. Calcul du Total du Panier

```php
// Dans Cart Model
public function getTotalAttribute()
{
    return $this->items->sum(function ($item) {
        return $item->product->price * $item->quantity;
    });
}
```

### 3. Historique des Commandes par Client

```php
// GET /api/orders?status=delivered
// GET /api/orders?from_date=2025-01-01&to_date=2025-01-31
```

### 4. Filtrage Avancé des Produits

```php
// ProductController
public function index(Request $request)
{
    $query = Product::with(['category', 'vendor']);
    
    if ($request->category_id) {
        $query->where('category_id', $request->category_id);
    }
    if ($request->min_price) {
        $query->where('price', '>=', $request->min_price);
    }
    if ($request->max_price) {
        $query->where('price', '<=', $request->max_price);
    }
    if ($request->search) {
        $query->where('name', 'like', "%{$request->search}%");
    }
    
    return $query->paginate($request->per_page ?? 15);
}
```

---

## 📝 Validation des Données

### ProductRequest
```php
public function rules()
{
    return [
        'name' => 'required|string|max:255',
        'description' => 'required|string',
        'price' => 'required|numeric|min:0',
        'stock' => 'required|integer|min:0',
        'category_id' => 'required|exists:categories,id',
        'image' => 'nullable|image|max:2048'
    ];
}
```

### OrderRequest
```php
public function rules()
{
    return [
        'shipping_address' => 'required|string|max:500',
        'payment_method' => 'required|in:card,cash,mobile_money'
    ];
}
```

---

## 🔒 Middleware et Autorisations

### Middleware de Rôle
```php
// app/Http/Middleware/CheckRole.php
public function handle($request, Closure $next, ...$roles)
{
    if (!in_array($request->user()->role, $roles)) {
        return response()->json(['error' => 'Accès non autorisé'], 403);
    }
    return $next($request);
}
```

### Routes Protégées
```php
// routes/api.php
Route::middleware(['auth:sanctum'])->group(function () {
    // Routes Client
    Route::middleware(['role:client'])->group(function () {
        Route::apiResource('cart', CartController::class);
        Route::post('orders', [OrderController::class, 'store']);
    });
    
    // Routes Vendor
    Route::middleware(['role:vendor'])->group(function () {
        Route::apiResource('products', ProductController::class)->except(['index', 'show']);
        Route::put('orders/{order}/status', [OrderController::class, 'updateStatus']);
    });
});
```

---

## 📮 Collection Postman - Structure

```
📁 E-commerce API
├── 📁 Auth
│   ├── Register
│   ├── Login
│   ├── Logout
│   └── Profile
├── 📁 Categories
│   ├── List Categories
│   ├── Get Category
│   ├── Create Category
│   ├── Update Category
│   └── Delete Category
├── 📁 Products
│   ├── List Products
│   ├── Get Product
│   ├── Create Product
│   ├── Update Product
│   ├── Delete Product
│   └── Filter Products
├── 📁 Cart
│   ├── Get Cart
│   ├── Add Item
│   ├── Update Item
│   ├── Remove Item
│   ├── Clear Cart
│   └── Get Total
└── 📁 Orders
    ├── List Orders
    ├── Get Order
    ├── Create Order
    ├── Update Status
    └── Cancel Order
```

### Variables d'Environnement Postman
```json
{
    "base_url": "http://localhost:8000/api",
    "token": "",
    "user_id": ""
}
```

---

## ✅ Critères d'Évaluation

| Critère | Points |
|---------|--------|
| Authentification JWT fonctionnelle | 15 |
| CRUD Catégories complet | 10 |
| CRUD Produits complet | 15 |
| CRUD Panier complet | 15 |
| CRUD Commandes complet | 15 |
| Gestion du stock | 5 |
| Calcul du total | 5 |
| Filtrage des produits | 5 |
| Validation des données | 5 |
| Collection Postman complète | 10 |
| **Total** | **100** |

### Bonus (jusqu'à 10 points supplémentaires)
- Pagination implémentée (+2)
- Seeders pour les données de test (+2)
- Tests unitaires (+3)
- Upload d'images (+3)

---

## 📚 Ressources Utiles

- [Documentation Laravel Sanctum](https://laravel.com/docs/sanctum)
- [Documentation Eloquent ORM](https://laravel.com/docs/eloquent)
- [Form Request Validation](https://laravel.com/docs/validation#form-request-validation)
- [API Resources](https://laravel.com/docs/eloquent-resources)

---

## 📅 Date de Rendu : 31/01/2026




