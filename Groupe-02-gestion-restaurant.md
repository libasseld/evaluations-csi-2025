# 🍽️ Projet 3 : Système de Gestion de Restaurant

## 📋 Description du Projet

Développer une API RESTful pour la gestion d'un restaurant. L'application permet de gérer les menus, commandes, tables et ingrédients avec trois types d'utilisateurs : **Clients**, **Serveurs** et **Gérant**.

---

## 🎯 Objectifs Pédagogiques

- Implémenter l'authentification JWT avec gestion des rôles
- Maîtriser les opérations CRUD avec logique métier complexe
- Gérer les statuts et transitions d'états
- Implémenter des calculs automatiques
- Créer une collection Postman organisée

---

## 🗄️ Schéma de Base de Données

### Tables et Relations

```
┌─────────────────┐       ┌─────────────────┐
│     users       │       │    tables       │
├─────────────────┤       ├─────────────────┤
│ id              │       │ id              │
│ name            │       │ number          │
│ email           │       │ capacity        │
│ password        │       │ status          │
│ role            │       │ location        │
│ phone           │       │ created_at      │
│ created_at      │       │ updated_at      │
│ updated_at      │       └────────┬────────┘
└────────┬────────┘                │
         │                         │
         │                         │
         │         ┌───────────────┘
         │         │
┌────────▼─────────▼──┐   ┌─────────────────┐
│   reservations      │   │   categories    │
├─────────────────────┤   ├─────────────────┤
│ id                  │   │ id              │
│ user_id             │──FK│ name            │
│ table_id            │──FK│ description     │
│ date                │   │ image           │
│ time                │   │ display_order   │
│ guests_count        │   │ created_at      │
│ status              │   │ updated_at      │
│ special_requests    │   └────────┬────────┘
│ created_at          │            │
│ updated_at          │            │
└─────────────────────┘            │ 1:N
                                   │
                          ┌────────▼────────┐
                          │   menu_items    │
                          ├─────────────────┤
                          │ id              │
                          │ name            │
                          │ description     │
                          │ price           │
                          │ image           │
                          │ category_id     │──── FK
                          │ is_available    │
                          │ preparation_time│
                          │ created_at      │
                          │ updated_at      │
                          └────────┬────────┘
                                   │
                                   │ N:M
┌─────────────────┐       ┌────────▼────────┐
│   ingredients   │       │ menu_ingredients│
├─────────────────┤       ├─────────────────┤
│ id              │       │ id              │
│ name            │◄──────│ ingredient_id   │──── FK
│ unit            │       │ menu_item_id    │──── FK
│ stock_quantity  │       │ quantity_needed │
│ min_stock       │       │ created_at      │
│ cost_per_unit   │       │ updated_at      │
│ created_at      │       └─────────────────┘
│ updated_at      │
└─────────────────┘

┌─────────────────┐       ┌─────────────────┐
│     orders      │       │   order_items   │
├─────────────────┤       ├─────────────────┤
│ id              │       │ id              │
│ user_id         │──FK   │ order_id        │──── FK
│ table_id        │──FK   │ menu_item_id    │──── FK
│ server_id       │──FK   │ quantity        │
│ status          │       │ unit_price      │
│ subtotal        │       │ special_notes   │
│ tax             │       │ status          │
│ total           │       │ created_at      │
│ payment_method  │       │ updated_at      │
│ payment_status  │       └─────────────────┘
│ notes           │
│ created_at      │
│ updated_at      │
└─────────────────┘

┌─────────────────┐
│  daily_reports  │
├─────────────────┤
│ id              │
│ date            │
│ total_orders    │
│ total_revenue   │
│ total_customers │
│ best_seller_id  │
│ created_at      │
│ updated_at      │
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
    $table->enum('role', ['client', 'server', 'manager'])->default('client');
    $table->string('phone')->nullable();
    $table->timestamps();
});
```

#### Migration `tables`
```php
Schema::create('tables', function (Blueprint $table) {
    $table->id();
    $table->integer('number')->unique();
    $table->integer('capacity');
    $table->string('location')->nullable(); // terrasse, intérieur, salon privé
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
    $table->integer('display_order')->default(0);
    $table->timestamps();
});
```

#### Migration `menu_items`
```php
Schema::create('menu_items', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->text('description');
    $table->decimal('price', 10, 2);
    $table->string('image')->nullable();
    $table->foreignId('category_id')->constrained()->onDelete('cascade');
    $table->boolean('is_available')->default(true);
    $table->integer('preparation_time')->default(15); // en minutes
    $table->timestamps();
});
```

#### Migration `ingredients`
```php
Schema::create('ingredients', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('unit'); // kg, litre, pièce
    $table->decimal('stock_quantity', 10, 2)->default(0);
    $table->decimal('min_stock', 10, 2)->default(0);
    $table->decimal('cost_per_unit', 10, 2)->default(0);
    $table->timestamps();
});
```

#### Migration `menu_ingredients` (pivot)
```php
Schema::create('menu_ingredients', function (Blueprint $table) {
    $table->id();
    $table->foreignId('menu_item_id')->constrained()->onDelete('cascade');
    $table->foreignId('ingredient_id')->constrained()->onDelete('cascade');
    $table->decimal('quantity_needed', 10, 3);
    $table->timestamps();
});
```

#### Migration `reservations`
```php
Schema::create('reservations', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->foreignId('table_id')->constrained()->onDelete('cascade');
    $table->date('date');
    $table->time('time');
    $table->integer('guests_count');
    $table->enum('status', ['pending', 'confirmed', 'cancelled', 'completed'])->default('pending');
    $table->text('special_requests')->nullable();
    $table->timestamps();
});
```

#### Migration `orders`
```php
Schema::create('orders', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->nullable()->constrained()->onDelete('set null');
    $table->foreignId('table_id')->constrained()->onDelete('cascade');
    $table->foreignId('server_id')->nullable()->constrained('users')->onDelete('set null');
    $table->enum('status', ['pending', 'confirmed', 'preparing', 'ready', 'served', 'completed', 'cancelled'])->default('pending');
    $table->decimal('subtotal', 10, 2)->default(0);
    $table->decimal('tax', 10, 2)->default(0);
    $table->decimal('total', 10, 2)->default(0);
    $table->enum('payment_method', ['cash', 'card', 'mobile_money'])->nullable();
    $table->enum('payment_status', ['pending', 'paid', 'refunded'])->default('pending');
    $table->text('notes')->nullable();
    $table->timestamps();
});
```

#### Migration `order_items`
```php
Schema::create('order_items', function (Blueprint $table) {
    $table->id();
    $table->foreignId('order_id')->constrained()->onDelete('cascade');
    $table->foreignId('menu_item_id')->constrained()->onDelete('cascade');
    $table->integer('quantity');
    $table->decimal('unit_price', 10, 2);
    $table->text('special_notes')->nullable();
    $table->enum('status', ['pending', 'preparing', 'ready', 'served'])->default('pending');
    $table->timestamps();
});
```

#### Migration `daily_reports`
```php
Schema::create('daily_reports', function (Blueprint $table) {
    $table->id();
    $table->date('date')->unique();
    $table->integer('total_orders')->default(0);
    $table->decimal('total_revenue', 12, 2)->default(0);
    $table->integer('total_customers')->default(0);
    $table->foreignId('best_seller_id')->nullable()->constrained('menu_items')->onDelete('set null');
    $table->timestamps();
});
```

---

## 🔐 Authentification

### Endpoints d'Authentification

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| POST | `/api/auth/register` | Inscription client | Public |
| POST | `/api/auth/register/staff` | Inscription employé | Gérant |
| POST | `/api/auth/login` | Connexion | Public |
| POST | `/api/auth/logout` | Déconnexion | Authentifié |
| GET | `/api/auth/profile` | Profil utilisateur | Authentifié |

### Corps des Requêtes

#### POST `/api/auth/register`
```json
{
    "name": "Moussa Ndiaye",
    "email": "moussa@example.com",
    "password": "password123",
    "password_confirmation": "password123",
    "phone": "+221771234567"
}
```

#### POST `/api/auth/register/staff`
```json
{
    "name": "Awa Diop",
    "email": "awa@restaurant.com",
    "password": "password123",
    "password_confirmation": "password123",
    "role": "server",
    "phone": "+221781234567"
}
```

---

## 🍕 CRUD Menu (Plats)

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/menu` | Liste des plats | Public |
| GET | `/api/menu/{id}` | Détail d'un plat | Public |
| POST | `/api/menu` | Créer un plat | Gérant |
| PUT | `/api/menu/{id}` | Modifier un plat | Gérant |
| DELETE | `/api/menu/{id}` | Supprimer un plat | Gérant |
| PUT | `/api/menu/{id}/availability` | Changer disponibilité | Gérant/Serveur |
| GET | `/api/menu/category/{id}` | Plats par catégorie | Public |

### Paramètres de Filtrage (GET `/api/menu`)

| Paramètre | Type | Description |
|-----------|------|-------------|
| `category_id` | integer | Filtrer par catégorie |
| `available` | boolean | Plats disponibles uniquement |
| `min_price` | decimal | Prix minimum |
| `max_price` | decimal | Prix maximum |
| `search` | string | Recherche par nom |

### Corps des Requêtes

#### POST/PUT `/api/menu`
```json
{
    "name": "Thieboudienne",
    "description": "Plat national sénégalais à base de riz et poisson",
    "price": 3500,
    "category_id": 1,
    "preparation_time": 25,
    "is_available": true,
    "image": "menu/thieboudienne.jpg",
    "ingredients": [
        {"ingredient_id": 1, "quantity_needed": 0.3},
        {"ingredient_id": 2, "quantity_needed": 0.5}
    ]
}
```

---

## 🪑 CRUD Tables

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/tables` | Liste des tables | Serveur/Gérant |
| GET | `/api/tables/{id}` | Détail d'une table | Serveur/Gérant |
| POST | `/api/tables` | Créer une table | Gérant |
| PUT | `/api/tables/{id}` | Modifier une table | Gérant |
| DELETE | `/api/tables/{id}` | Supprimer une table | Gérant |
| GET | `/api/tables/available` | Tables disponibles | Public |

### Corps des Requêtes

#### POST/PUT `/api/tables`
```json
{
    "number": 5,
    "capacity": 4,
    "location": "terrasse"
}
```

### Réponse GET `/api/tables`
```json
{
    "success": true,
    "data": [
        {
            "id": 1,
            "number": 1,
            "capacity": 2,
            "location": "intérieur"
        },
        {
            "id": 2,
            "number": 2,
            "capacity": 4,
            "location": "terrasse"
        }
    ]
}
```

---

## 📝 CRUD Commandes

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/orders` | Liste des commandes | Serveur/Gérant |
| GET | `/api/orders/{id}` | Détail d'une commande | Authentifié |
| POST | `/api/orders` | Créer une commande | Client/Serveur |
| PUT | `/api/orders/{id}` | Modifier une commande | Serveur |
| PUT | `/api/orders/{id}/status` | Changer le statut | Serveur |
| POST | `/api/orders/{id}/items` | Ajouter des items | Serveur |
| DELETE | `/api/orders/{id}/items/{itemId}` | Retirer un item | Serveur |
| POST | `/api/orders/{id}/pay` | Payer la commande | Serveur |
| GET | `/api/orders/{id}/bill` | Générer la facture | Serveur |
| GET | `/api/tables/{id}/orders` | Commandes d'une table | Serveur |

### Corps des Requêtes

#### POST `/api/orders`
```json
{
    "table_id": 3,
    "items": [
        {
            "menu_item_id": 1,
            "quantity": 2,
            "special_notes": "Sans oignon"
        },
        {
            "menu_item_id": 5,
            "quantity": 1
        }
    ],
    "notes": "Client pressé"
}
```

#### PUT `/api/orders/{id}/status`
```json
{
    "status": "preparing"
}
```

#### POST `/api/orders/{id}/pay`
```json
{
    "payment_method": "card"
}
```

### Réponse GET `/api/orders/{id}/bill`
```json
{
    "success": true,
    "data": {
        "order_id": 15,
        "table_number": 3,
        "date": "2025-01-15",
        "time": "13:45",
        "server": "Awa Diop",
        "items": [
            {
                "name": "Thieboudienne",
                "quantity": 2,
                "unit_price": 3500,
                "total": 7000
            },
            {
                "name": "Bissap",
                "quantity": 1,
                "unit_price": 500,
                "total": 500
            }
        ],
        "subtotal": 7500,
        "tax": 1350,
        "total": 8850,
        "payment_status": "pending"
    }
}
```

---

## 🥕 CRUD Ingrédients

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/ingredients` | Liste des ingrédients | Gérant |
| GET | `/api/ingredients/{id}` | Détail d'un ingrédient | Gérant |
| POST | `/api/ingredients` | Créer un ingrédient | Gérant |
| PUT | `/api/ingredients/{id}` | Modifier un ingrédient | Gérant |
| DELETE | `/api/ingredients/{id}` | Supprimer un ingrédient | Gérant |
| PUT | `/api/ingredients/{id}/stock` | Mettre à jour le stock | Gérant |
| GET | `/api/ingredients/low-stock` | Ingrédients en rupture | Gérant |

### Corps des Requêtes

#### POST/PUT `/api/ingredients`
```json
{
    "name": "Riz parfumé",
    "unit": "kg",
    "stock_quantity": 50,
    "min_stock": 10,
    "cost_per_unit": 800
}
```

#### PUT `/api/ingredients/{id}/stock`
```json
{
    "quantity": 25,
    "operation": "add"
}
```

---

## ⚡ Fonctionnalités Supplémentaires

### 1. Calcul Automatique de la Facture

```php
// Order Model
public function calculateTotals()
{
    $subtotal = $this->items->sum(function ($item) {
        return $item->unit_price * $item->quantity;
    });
    
    $taxRate = 0.18; // 18% TVA
    $tax = $subtotal * $taxRate;
    $total = $subtotal + $tax;
    
    $this->update([
        'subtotal' => $subtotal,
        'tax' => $tax,
        'total' => $total
    ]);
    
    return $this;
}

// Observer pour recalculer automatiquement
class OrderItemObserver
{
    public function saved(OrderItem $item)
    {
        $item->order->calculateTotals();
    }
    
    public function deleted(OrderItem $item)
    {
        $item->order->calculateTotals();
    }
}
```

### 2. Gestion du Stock d'Ingrédients

```php
// Lors de la confirmation d'une commande
public function confirmOrder(Order $order)
{
    DB::transaction(function () use ($order) {
        foreach ($order->items as $item) {
            $menuItem = $item->menuItem;
            
            foreach ($menuItem->ingredients as $ingredient) {
                $quantityNeeded = $ingredient->pivot->quantity_needed * $item->quantity;
                
                if ($ingredient->stock_quantity < $quantityNeeded) {
                    throw new Exception("Stock insuffisant pour {$ingredient->name}");
                }
                
                $ingredient->decrement('stock_quantity', $quantityNeeded);
                
                // Vérifier si le stock est bas
                if ($ingredient->stock_quantity <= $ingredient->min_stock) {
                    // Notification au gérant
                    event(new LowStockAlert($ingredient));
                }
            }
        }
        
        $order->update(['status' => 'confirmed']);
    });
}
```

### 3. Rapport des Ventes Journalières

```php
// ReportController
public function dailyReport(Request $request)
{
    $date = $request->date ?? today();
    
    $orders = Order::whereDate('created_at', $date)
        ->where('status', 'completed')
        ->where('payment_status', 'paid')
        ->get();
    
    $itemsSold = OrderItem::whereHas('order', function ($query) use ($date) {
        $query->whereDate('created_at', $date)
              ->where('status', 'completed');
    })->selectRaw('menu_item_id, SUM(quantity) as total_quantity')
      ->groupBy('menu_item_id')
      ->orderByDesc('total_quantity')
      ->first();
    
    $report = [
        'date' => $date->format('Y-m-d'),
        'total_orders' => $orders->count(),
        'total_revenue' => $orders->sum('total'),
        'total_customers' => $orders->unique('user_id')->count(),
        'average_order_value' => $orders->avg('total'),
        'best_seller' => $itemsSold ? MenuItem::find($itemsSold->menu_item_id) : null,
        'payment_breakdown' => [
            'cash' => $orders->where('payment_method', 'cash')->sum('total'),
            'card' => $orders->where('payment_method', 'card')->sum('total'),
            'mobile_money' => $orders->where('payment_method', 'mobile_money')->sum('total')
        ]
    ];
    
    // Sauvegarder le rapport
    DailyReport::updateOrCreate(
        ['date' => $date],
        [
            'total_orders' => $report['total_orders'],
            'total_revenue' => $report['total_revenue'],
            'total_customers' => $report['total_customers'],
            'best_seller_id' => $itemsSold?->menu_item_id
        ]
    );
    
    return response()->json(['success' => true, 'data' => $report]);
}
```

---

## 📝 Validation des Données

### OrderRequest
```php
public function rules()
{
    return [
        'table_id' => 'required|exists:tables,id',
        'items' => 'required|array|min:1',
        'items.*.menu_item_id' => 'required|exists:menu_items,id',
        'items.*.quantity' => 'required|integer|min:1',
        'items.*.special_notes' => 'nullable|string|max:255',
        'notes' => 'nullable|string|max:500'
    ];
}

public function withValidator($validator)
{
    $validator->after(function ($validator) {
        // Vérifier que la table est disponible
        $table = Table::find($this->table_id);
        if ($table && !in_array($table->status, ['free', 'occupied'])) {
            $validator->errors()->add('table_id', 'Cette table n\'est pas disponible');
        }
        
        // Vérifier que les plats sont disponibles
        foreach ($this->items as $index => $item) {
            $menuItem = MenuItem::find($item['menu_item_id']);
            if ($menuItem && !$menuItem->is_available) {
                $validator->errors()->add(
                    "items.{$index}.menu_item_id", 
                    "{$menuItem->name} n'est pas disponible"
                );
            }
        }
    });
}
```

---

## 🔒 Middleware et Autorisations

### Routes Protégées
```php
// routes/api.php
Route::middleware(['auth:sanctum'])->group(function () {
    // Routes Client
    Route::middleware(['role:client'])->group(function () {
        Route::post('reservations', [ReservationController::class, 'store']);
        Route::get('my-reservations', [ReservationController::class, 'myReservations']);
    });
    
    // Routes Serveur
    Route::middleware(['role:server,manager'])->group(function () {
        Route::apiResource('orders', OrderController::class);
        Route::put('orders/{id}/status', [OrderController::class, 'updateStatus']);
    });
    
    // Routes Gérant
    Route::middleware(['role:manager'])->group(function () {
        Route::apiResource('menu', MenuController::class)->except(['index', 'show']);
        Route::apiResource('tables', TableController::class)->except(['index']);
        Route::apiResource('ingredients', IngredientController::class);
        Route::get('reports/daily', [ReportController::class, 'dailyReport']);
    });
});
```

---

## 📮 Collection Postman - Structure

```
📁 Restaurant API
├── 📁 Auth
│   ├── Register Client
│   ├── Register Staff
│   ├── Login
│   ├── Logout
│   └── Profile
├── 📁 Menu
│   ├── List Menu
│   ├── Get Menu Item
│   ├── Create Menu Item
│   ├── Update Menu Item
│   ├── Delete Menu Item
│   ├── Toggle Availability
│   └── Menu by Category
├── 📁 Tables
│   ├── List Tables
│   ├── Get Table
│   ├── Create Table
│   ├── Update Table
│   ├── Delete Table
│   └── Available Tables
├── 📁 Orders
│   ├── List Orders
│   ├── Get Order
│   ├── Create Order
│   ├── Update Order
│   ├── Update Status
│   ├── Add Items
│   ├── Remove Item
│   ├── Pay Order
│   └── Generate Bill
├── 📁 Ingredients
│   ├── List Ingredients
│   ├── Get Ingredient
│   ├── Create Ingredient
│   ├── Update Ingredient
│   ├── Update Stock
│   └── Low Stock Alert
├── 📁 Reservations
│   ├── Create Reservation
│   ├── My Reservations
│   └── Update Status
└── 📁 Reports
    └── Daily Report
```

### Variables d'Environnement Postman
```json
{
    "base_url": "http://localhost:8000/api",
    "client_token": "",
    "server_token": "",
    "manager_token": ""
}
```

---

## ✅ Critères d'Évaluation

| Critère | Points |
|---------|--------|
| Authentification JWT multi-rôles | 15 |
| CRUD Menu complet | 15 |
| CRUD Tables complet | 10 |
| CRUD Commandes complet | 20 |
| CRUD Ingrédients complet | 10 |
| Calcul automatique facture | 10 |
| Gestion stock ingrédients | 5 |
| Rapport ventes journalières | 5 |
| Collection Postman complète | 10 |
| **Total** | **100** |

### Bonus (jusqu'à 10 points supplémentaires)
- Système de réservation (+3)
- Notifications temps réel (+2)
- Seeders pour les données de test (+2)
- Tests unitaires (+3)

---

## 📚 Ressources Utiles

- [Documentation Laravel Sanctum](https://laravel.com/docs/sanctum)
- [Eloquent Relationships](https://laravel.com/docs/eloquent-relationships)
- [Database Transactions](https://laravel.com/docs/database#database-transactions)
- [Observers](https://laravel.com/docs/eloquent#observers)

---

## 📅 Date de Rendu : 31/01/2026




