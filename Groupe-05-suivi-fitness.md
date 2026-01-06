# 💪 Projet 5 : Application de Gestion de Salle de Fitness

## 📋 Description du Projet

Développer une API RESTful pour la gestion d'une salle de fitness. L'application permet de gérer les clients, les abonnements, les exercices, les programmes d'entraînement et les paiements avec deux types d'utilisateurs : **Clients** et **Coachs/Admin**.

---

## 🎯 Objectifs Pédagogiques

- Implémenter l'authentification JWT
- Gérer des relations entre entités
- Implémenter une gestion des abonnements et paiements
- Créer des rapports financiers
- Créer une collection Postman organisée

---

## 🗄️ Schéma de Base de Données

### Tables et Relations

```
┌─────────────────┐       ┌─────────────────┐
│     users       │       │  exercise_cats  │
├─────────────────┤       ├─────────────────┤
│ id              │       │ id              │
│ name            │       │ name            │
│ email           │       │ description     │
│ password        │       │ icon            │
│ role            │       │ created_at      │
│ phone           │       │ updated_at      │
│ avatar          │       └────────┬────────┘
│ address         │                │
│ date_of_birth   │                │ 1:N
│ gender          │                │
│ created_at      │       ┌────────▼────────┐
│ updated_at      │       │   exercises     │
└────────┬────────┘       ├─────────────────┤
         │                │ id              │
         │                │ name            │
         │                │ description     │
         │                │ category_id     │──── FK
         │                │ difficulty      │
         │                │ muscle_group    │
         │                │ equipment       │
         │                │ video_url       │
         │                │ image           │
         │                │ created_by      │──── FK (users)
         │                │ created_at      │
         │                │ updated_at      │
         │                └────────┬────────┘
         │                         │
┌────────▼────────┐       ┌────────▼────────┐
│ subscription_   │       │ program_exercises│
│    plans        │       ├─────────────────┤
├─────────────────┤       │ id              │
│ id              │       │ program_id      │──── FK
│ name            │       │ exercise_id     │──── FK
│ description     │       │ sets            │
│ duration_months │       │ reps            │
│ price           │       │ rest_seconds    │
│ features        │       │ order           │
│ is_active       │       │ day_of_week     │
│ created_at      │       │ created_at      │
│ updated_at      │       │ updated_at      │
└────────┬────────┘       └─────────────────┘
         │
         │                ┌─────────────────┐
┌────────▼────────┐       │    programs     │
│  subscriptions  │       ├─────────────────┤
├─────────────────┤       │ id              │
│ id              │       │ name            │
│ user_id         │──FK   │ description     │
│ plan_id         │──FK   │ coach_id        │──── FK
│ start_date      │       │ difficulty      │
│ end_date        │       │ duration_weeks  │
│ status          │       │ goal            │
│ created_at      │       │ image           │
│ updated_at      │       │ is_public       │
└────────┬────────┘       │ created_at      │
         │                │ updated_at      │
         │                └─────────────────┘
┌────────▼────────┐
│    payments     │       ┌─────────────────┐
├─────────────────┤       │ user_programs   │
│ id              │       ├─────────────────┤
│ user_id         │──FK   │ id              │
│ subscription_id │──FK   │ user_id         │──── FK
│ amount          │       │ program_id      │──── FK
│ payment_method  │       │ started_at      │
│ transaction_id  │       │ status          │
│ status          │       │ created_at      │
│ paid_at         │       │ updated_at      │
│ created_at      │       └─────────────────┘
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
    $table->enum('role', ['client', 'coach', 'admin'])->default('client');
    $table->string('phone')->nullable();
    $table->string('avatar')->nullable();
    $table->text('address')->nullable();
    $table->date('date_of_birth')->nullable();
    $table->enum('gender', ['male', 'female'])->nullable();
    $table->timestamps();
});
```

#### Migration `exercise_categories`
```php
Schema::create('exercise_categories', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->text('description')->nullable();
    $table->string('icon')->nullable();
    $table->timestamps();
});
```

#### Migration `exercises`
```php
Schema::create('exercises', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->text('description');
    $table->foreignId('category_id')->constrained('exercise_categories')->onDelete('cascade');
    $table->enum('difficulty', ['beginner', 'intermediate', 'advanced']);
    $table->string('muscle_group');
    $table->string('equipment')->nullable();
    $table->string('video_url')->nullable();
    $table->string('image')->nullable();
    $table->foreignId('created_by')->nullable()->constrained('users')->onDelete('set null');
    $table->timestamps();
});
```

#### Migration `programs`
```php
Schema::create('programs', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->text('description');
    $table->foreignId('coach_id')->constrained('users')->onDelete('cascade');
    $table->enum('difficulty', ['beginner', 'intermediate', 'advanced']);
    $table->integer('duration_weeks');
    $table->enum('goal', ['weight_loss', 'muscle_gain', 'endurance', 'flexibility', 'general_fitness']);
    $table->string('image')->nullable();
    $table->boolean('is_public')->default(false);
    $table->timestamps();
});
```

#### Migration `program_exercises` (pivot)
```php
Schema::create('program_exercises', function (Blueprint $table) {
    $table->id();
    $table->foreignId('program_id')->constrained()->onDelete('cascade');
    $table->foreignId('exercise_id')->constrained()->onDelete('cascade');
    $table->integer('sets')->default(3);
    $table->integer('reps')->nullable();
    $table->integer('rest_seconds')->default(60);
    $table->integer('order')->default(0);
    $table->enum('day_of_week', ['monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday', 'sunday']);
    $table->timestamps();
});
```

#### Migration `user_programs`
```php
Schema::create('user_programs', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->foreignId('program_id')->constrained()->onDelete('cascade');
    $table->timestamp('started_at');
    $table->enum('status', ['active', 'paused', 'completed', 'abandoned'])->default('active');
    $table->timestamps();
});
```

#### Migration `subscription_plans`
```php
Schema::create('subscription_plans', function (Blueprint $table) {
    $table->id();
    $table->string('name'); // Basic, Premium, VIP
    $table->text('description');
    $table->integer('duration_months'); // 1, 3, 6, 12
    $table->decimal('price', 10, 2);
    $table->text('features'); // Liste des avantages
    $table->boolean('is_active')->default(true);
    $table->timestamps();
});
```

#### Migration `subscriptions`
```php
Schema::create('subscriptions', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->foreignId('plan_id')->constrained('subscription_plans')->onDelete('cascade');
    $table->date('start_date');
    $table->date('end_date');
    $table->enum('status', ['active', 'expired', 'cancelled', 'pending'])->default('pending');
    $table->timestamps();
});
```

#### Migration `payments`
```php
Schema::create('payments', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->foreignId('subscription_id')->constrained()->onDelete('cascade');
    $table->decimal('amount', 10, 2);
    $table->enum('payment_method', ['cash', 'card', 'mobile_money', 'bank_transfer']);
    $table->string('transaction_id')->nullable();
    $table->enum('status', ['pending', 'completed', 'failed', 'refunded'])->default('pending');
    $table->timestamp('paid_at')->nullable();
    $table->timestamps();
});
```

---

## 🔐 Authentification

### Endpoints d'Authentification

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| POST | `/api/auth/register` | Inscription client | Public |
| POST | `/api/auth/login` | Connexion | Public |
| POST | `/api/auth/logout` | Déconnexion | Authentifié |
| GET | `/api/auth/profile` | Profil | Authentifié |
| PUT | `/api/auth/profile` | Mise à jour profil | Authentifié |

### Corps des Requêtes

#### POST `/api/auth/register`
```json
{
    "name": "Ousmane Diallo",
    "email": "ousmane@example.com",
    "password": "password123",
    "password_confirmation": "password123",
    "phone": "+221771234567",
    "address": "Dakar, Sénégal",
    "date_of_birth": "1995-03-20",
    "gender": "male"
}
```

---

## 👥 CRUD Clients

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/clients` | Liste des clients | Admin/Coach |
| GET | `/api/clients/{id}` | Détail d'un client | Admin/Coach |
| POST | `/api/clients` | Créer un client | Admin |
| PUT | `/api/clients/{id}` | Modifier un client | Admin |
| DELETE | `/api/clients/{id}` | Supprimer un client | Admin |
| GET | `/api/clients/{id}/subscriptions` | Abonnements d'un client | Admin/Coach |
| GET | `/api/clients/{id}/payments` | Paiements d'un client | Admin |
| GET | `/api/clients/active` | Clients avec abonnement actif | Admin/Coach |
| GET | `/api/clients/expired` | Clients avec abonnement expiré | Admin |

### Paramètres de Filtrage (GET `/api/clients`)

| Paramètre | Type | Description |
|-----------|------|-------------|
| `status` | string | Filtrer par statut d'abonnement |
| `search` | string | Recherche par nom ou email |
| `gender` | string | Filtrer par genre |

### Réponse GET `/api/clients`
```json
{
    "success": true,
    "data": [
        {
            "id": 1,
            "name": "Ousmane Diallo",
            "email": "ousmane@example.com",
            "phone": "+221771234567",
            "gender": "male",
            "subscription": {
                "plan": "Premium",
                "status": "active",
                "end_date": "2025-06-15"
            }
        }
    ],
    "meta": {
        "total": 150,
        "active_subscriptions": 120,
        "expired_subscriptions": 30
    }
}
```

---

## 📋 CRUD Abonnements (Plans)

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/plans` | Liste des plans | Public |
| GET | `/api/plans/{id}` | Détail d'un plan | Public |
| POST | `/api/plans` | Créer un plan | Admin |
| PUT | `/api/plans/{id}` | Modifier un plan | Admin |
| DELETE | `/api/plans/{id}` | Supprimer un plan | Admin |

### Corps des Requêtes

#### POST/PUT `/api/plans`
```json
{
    "name": "Premium",
    "description": "Accès illimité à tous les équipements et cours",
    "duration_months": 6,
    "price": 150000,
    "features": "Accès illimité, 2 séances coaching/mois, Vestiaire privé, Parking gratuit",
    "is_active": true
}
```

### Réponse GET `/api/plans`
```json
{
    "success": true,
    "data": [
        {
            "id": 1,
            "name": "Basic",
            "description": "Accès aux équipements de base",
            "duration_months": 1,
            "price": 25000,
            "features": "Accès aux machines, Vestiaire commun"
        },
        {
            "id": 2,
            "name": "Premium",
            "description": "Accès illimité",
            "duration_months": 6,
            "price": 150000,
            "features": "Accès illimité, 2 séances coaching/mois"
        }
    ]
}
```

---

## 📝 CRUD Souscriptions

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/subscriptions` | Liste des souscriptions | Admin |
| GET | `/api/subscriptions/{id}` | Détail d'une souscription | Admin/Client (soi-même) |
| POST | `/api/subscriptions` | Créer une souscription | Admin/Client |
| PUT | `/api/subscriptions/{id}` | Modifier une souscription | Admin |
| PUT | `/api/subscriptions/{id}/cancel` | Annuler une souscription | Admin/Client |
| GET | `/api/subscriptions/expiring` | Souscriptions qui expirent bientôt | Admin |
| GET | `/api/my-subscription` | Ma souscription active | Client |

### Corps des Requêtes

#### POST `/api/subscriptions`
```json
{
    "user_id": 1,
    "plan_id": 2,
    "start_date": "2025-01-01"
}
```

### Réponse GET `/api/my-subscription`
```json
{
    "success": true,
    "data": {
        "id": 1,
        "plan": {
            "name": "Premium",
            "features": "Accès illimité, 2 séances coaching/mois"
        },
        "start_date": "2025-01-01",
        "end_date": "2025-06-30",
        "status": "active",
        "days_remaining": 167
    }
}
```

---

## 💰 CRUD Paiements

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/payments` | Liste des paiements | Admin |
| GET | `/api/payments/{id}` | Détail d'un paiement | Admin/Client (soi-même) |
| POST | `/api/payments` | Enregistrer un paiement | Admin |
| PUT | `/api/payments/{id}/status` | Changer le statut | Admin |
| GET | `/api/payments/pending` | Paiements en attente | Admin |
| GET | `/api/my-payments` | Mes paiements | Client |

### Corps des Requêtes

#### POST `/api/payments`
```json
{
    "user_id": 1,
    "subscription_id": 1,
    "amount": 150000,
    "payment_method": "mobile_money",
    "transaction_id": "TXN-2025-001234"
}
```

### Réponse GET `/api/payments`
```json
{
    "success": true,
    "data": [
        {
            "id": 1,
            "user": {
                "id": 1,
                "name": "Ousmane Diallo"
            },
            "subscription": {
                "plan": "Premium"
            },
            "amount": 150000,
            "payment_method": "mobile_money",
            "status": "completed",
            "paid_at": "2025-01-01T10:30:00"
        }
    ]
}
```

---

## 🏋️ CRUD Exercices

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/exercises` | Liste des exercices | Authentifié |
| GET | `/api/exercises/{id}` | Détail d'un exercice | Authentifié |
| POST | `/api/exercises` | Créer un exercice | Coach/Admin |
| PUT | `/api/exercises/{id}` | Modifier un exercice | Coach/Admin |
| DELETE | `/api/exercises/{id}` | Supprimer un exercice | Coach/Admin |
| GET | `/api/exercises/category/{id}` | Exercices par catégorie | Authentifié |

### Corps des Requêtes

#### POST/PUT `/api/exercises`
```json
{
    "name": "Squats",
    "description": "Exercice de base pour les jambes",
    "category_id": 1,
    "difficulty": "beginner",
    "muscle_group": "legs",
    "equipment": "none",
    "video_url": "https://youtube.com/...",
    "image": "exercises/squats.jpg"
}
```

---

## 📋 CRUD Programmes

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/programs` | Liste des programmes | Authentifié |
| GET | `/api/programs/{id}` | Détail d'un programme | Authentifié |
| POST | `/api/programs` | Créer un programme | Coach |
| PUT | `/api/programs/{id}` | Modifier un programme | Coach |
| DELETE | `/api/programs/{id}` | Supprimer un programme | Coach |
| POST | `/api/programs/{id}/exercises` | Ajouter exercices | Coach |
| POST | `/api/programs/{id}/subscribe` | S'inscrire au programme | Client |
| GET | `/api/my-programs` | Mes programmes | Client |

### Corps des Requêtes

#### POST `/api/programs`
```json
{
    "name": "Programme Débutant - 4 semaines",
    "description": "Programme complet pour débutants",
    "difficulty": "beginner",
    "duration_weeks": 4,
    "goal": "general_fitness",
    "is_public": true,
    "image": "programs/beginner.jpg"
}
```

---

## ⚡ Fonctionnalités Supplémentaires

### 1. Vérification de l'Abonnement Actif

```php
// SubscriptionService
public function hasActiveSubscription($userId)
{
    return Subscription::where('user_id', $userId)
        ->where('status', 'active')
        ->where('end_date', '>=', now())
        ->exists();
}

public function getActiveSubscription($userId)
{
    return Subscription::where('user_id', $userId)
        ->where('status', 'active')
        ->where('end_date', '>=', now())
        ->with('plan')
        ->first();
}
```

### 2. Activation Automatique après Paiement

```php
// PaymentController
public function store(Request $request)
{
    $payment = Payment::create([
        'user_id' => $request->user_id,
        'subscription_id' => $request->subscription_id,
        'amount' => $request->amount,
        'payment_method' => $request->payment_method,
        'transaction_id' => $request->transaction_id,
        'status' => 'completed',
        'paid_at' => now()
    ]);
    
    // Activer l'abonnement
    $subscription = Subscription::find($request->subscription_id);
    $subscription->update(['status' => 'active']);
    
    return response()->json([
        'success' => true,
        'message' => 'Paiement enregistré et abonnement activé',
        'data' => $payment
    ]);
}
```

### 3. Rapport Financier

```php
// ReportController
public function financialReport(Request $request)
{
    $startDate = $request->start_date ?? now()->startOfMonth();
    $endDate = $request->end_date ?? now()->endOfMonth();
    
    $payments = Payment::whereBetween('paid_at', [$startDate, $endDate])
        ->where('status', 'completed')
        ->get();
    
    $report = [
        'period' => [
            'start' => $startDate->format('Y-m-d'),
            'end' => $endDate->format('Y-m-d')
        ],
        'total_revenue' => $payments->sum('amount'),
        'total_payments' => $payments->count(),
        'by_payment_method' => [
            'cash' => $payments->where('payment_method', 'cash')->sum('amount'),
            'card' => $payments->where('payment_method', 'card')->sum('amount'),
            'mobile_money' => $payments->where('payment_method', 'mobile_money')->sum('amount'),
            'bank_transfer' => $payments->where('payment_method', 'bank_transfer')->sum('amount')
        ],
        'new_subscriptions' => Subscription::whereBetween('created_at', [$startDate, $endDate])->count(),
        'expired_subscriptions' => Subscription::where('end_date', '<', now())
            ->where('status', 'active')
            ->count()
    ];
    
    return response()->json(['success' => true, 'data' => $report]);
}
```

### 4. Liste des Abonnements Expirant Bientôt

```php
// SubscriptionController
public function expiringSoon()
{
    $subscriptions = Subscription::where('status', 'active')
        ->whereBetween('end_date', [now(), now()->addDays(7)])
        ->with(['user', 'plan'])
        ->get();
    
    return response()->json([
        'success' => true,
        'data' => $subscriptions,
        'count' => $subscriptions->count()
    ]);
}
```

---

## 📝 Validation des Données

### SubscriptionRequest
```php
public function rules()
{
    return [
        'user_id' => 'required|exists:users,id',
        'plan_id' => 'required|exists:subscription_plans,id',
        'start_date' => 'required|date|after_or_equal:today'
    ];
}
```

### PaymentRequest
```php
public function rules()
{
    return [
        'user_id' => 'required|exists:users,id',
        'subscription_id' => 'required|exists:subscriptions,id',
        'amount' => 'required|numeric|min:0',
        'payment_method' => 'required|in:cash,card,mobile_money,bank_transfer',
        'transaction_id' => 'nullable|string'
    ];
}
```

### PlanRequest
```php
public function rules()
{
    return [
        'name' => 'required|string|max:255',
        'description' => 'required|string',
        'duration_months' => 'required|integer|min:1',
        'price' => 'required|numeric|min:0',
        'features' => 'required|string',
        'is_active' => 'boolean'
    ];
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
        Route::get('my-subscription', [SubscriptionController::class, 'mySubscription']);
        Route::get('my-payments', [PaymentController::class, 'myPayments']);
        Route::get('my-programs', [ProgramController::class, 'myPrograms']);
        Route::post('programs/{id}/subscribe', [ProgramController::class, 'subscribe']);
    });
    
    // Routes Coach
    Route::middleware(['role:coach,admin'])->group(function () {
        Route::apiResource('programs', ProgramController::class)->except(['index', 'show']);
        Route::apiResource('exercises', ExerciseController::class)->except(['index', 'show']);
        Route::get('clients', [ClientController::class, 'index']);
    });
    
    // Routes Admin
    Route::middleware(['role:admin'])->group(function () {
        Route::apiResource('clients', ClientController::class);
        Route::apiResource('plans', PlanController::class);
        Route::apiResource('subscriptions', SubscriptionController::class);
        Route::apiResource('payments', PaymentController::class);
        Route::get('reports/financial', [ReportController::class, 'financialReport']);
        Route::get('subscriptions/expiring', [SubscriptionController::class, 'expiringSoon']);
    });
});
```

---

## 📮 Collection Postman - Structure

```
📁 Fitness API
├── 📁 Auth
│   ├── Register
│   ├── Login
│   ├── Logout
│   └── Profile
├── 📁 Clients
│   ├── List Clients
│   ├── Get Client
│   ├── Create Client
│   ├── Update Client
│   ├── Delete Client
│   ├── Client Subscriptions
│   ├── Client Payments
│   ├── Active Clients
│   └── Expired Clients
├── 📁 Plans
│   ├── List Plans
│   ├── Get Plan
│   ├── Create Plan
│   ├── Update Plan
│   └── Delete Plan
├── 📁 Subscriptions
│   ├── List Subscriptions
│   ├── Get Subscription
│   ├── Create Subscription
│   ├── Cancel Subscription
│   ├── My Subscription
│   └── Expiring Soon
├── 📁 Payments
│   ├── List Payments
│   ├── Get Payment
│   ├── Create Payment
│   ├── Update Status
│   ├── Pending Payments
│   └── My Payments
├── 📁 Exercises
│   ├── List Exercises
│   ├── Get Exercise
│   ├── Create Exercise
│   ├── Update Exercise
│   └── Delete Exercise
├── 📁 Programs
│   ├── List Programs
│   ├── Get Program
│   ├── Create Program
│   ├── Add Exercises
│   ├── Subscribe
│   └── My Programs
└── 📁 Reports
    └── Financial Report
```

### Variables d'Environnement Postman
```json
{
    "base_url": "http://localhost:8000/api",
    "client_token": "",
    "coach_token": "",
    "admin_token": ""
}
```

---

## ✅ Critères d'Évaluation

| Critère | Points |
|---------|--------|
| Authentification JWT | 15 |
| CRUD Clients complet | 15 |
| CRUD Plans d'abonnement | 10 |
| CRUD Souscriptions complet | 15 |
| CRUD Paiements complet | 15 |
| CRUD Exercices complet | 10 |
| CRUD Programmes complet | 10 |
| Rapport financier | 5 |
| Collection Postman complète | 5 |
| **Total** | **100** |

### Bonus (jusqu'à 10 points supplémentaires)
- Alerte abonnements expirant (+3)
- Filtrage avancé des clients (+2)
- Seeders pour les données de test (+2)
- Tests unitaires (+3)

---

## 📚 Ressources Utiles

- [Documentation Laravel Sanctum](https://laravel.com/docs/sanctum)
- [Eloquent Relationships](https://laravel.com/docs/eloquent-relationships)
- [Form Request Validation](https://laravel.com/docs/validation)
- [API Resources](https://laravel.com/docs/eloquent-resources)

---

## 📅 Date de Rendu : 31/01/2026



