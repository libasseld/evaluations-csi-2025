# 🚗 Projet 4 : Plateforme de Location de Véhicules

## 📋 Description du Projet

Développer une API RESTful pour une plateforme de location de véhicules. L'application permet de gérer les véhicules, réservations, clients et paiements avec deux types d'utilisateurs : **Clients** et **Administrateurs**.

---

## 🎯 Objectifs Pédagogiques

- Implémenter l'authentification JWT
- Gérer des réservations avec vérification de disponibilité
- Implémenter des calculs automatiques de prix
- Créer des statistiques et rapports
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
│ password        │       │ created_at      │
│ role            │       │ updated_at      │
│ phone           │       └────────┬────────┘
│ license_number  │                │
│ address         │                │ 1:N
│ created_at      │                │
│ updated_at      │       ┌────────▼────────┐
└────────┬────────┘       │    vehicles     │
         │                ├─────────────────┤
         │                │ id              │
         │                │ brand           │
         │                │ model           │
         │                │ year            │
         │                │ license_plate   │
         │                │ category_id     │──── FK
         │                │ daily_rate      │
         │                │ fuel_type       │
         │                │ transmission    │
         │                │ seats           │
         │                │ image           │
         │                │ status          │
         │                │ mileage         │
         │                │ created_at      │
         │                │ updated_at      │
         │                └────────┬────────┘
         │                         │
         │ 1:N                     │ 1:N
         │                         │
┌────────▼─────────────────────────▼──┐
│           rentals                   │
├─────────────────────────────────────┤
│ id                                  │
│ user_id                             │──── FK
│ vehicle_id                          │──── FK
│ start_date                          │
│ end_date                            │
│ pickup_location                     │
│ return_location                     │
│ status                              │
│ daily_rate                          │
│ insurance_rate                      │
│ total_days                          │
│ subtotal                            │
│ insurance_total                     │
│ total_amount                        │
│ notes                               │
│ created_at                          │
│ updated_at                          │
└──────────────────┬──────────────────┘
                   │
                   │ 1:1
                   │
         ┌─────────▼─────────┐
         │     payments      │
         ├───────────────────┤
         │ id                │
         │ rental_id         │──── FK
         │ amount            │
         │ payment_method    │
         │ transaction_id    │
         │ status            │
         │ paid_at           │
         │ created_at        │
         │ updated_at        │
         └───────────────────┘

┌─────────────────┐
│    insurances   │
├─────────────────┤
│ id              │
│ name            │
│ description     │
│ daily_rate      │
│ coverage        │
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
    $table->enum('role', ['client', 'admin'])->default('client');
    $table->string('phone')->nullable();
    $table->string('license_number')->nullable();
    $table->date('license_expiry')->nullable();
    $table->text('address')->nullable();
    $table->timestamps();
});
```

#### Migration `categories`
```php
Schema::create('categories', function (Blueprint $table) {
    $table->id();
    $table->string('name'); // Économique, Compact, SUV, Luxe
    $table->text('description')->nullable();
    $table->timestamps();
});
```

#### Migration `vehicles`
```php
Schema::create('vehicles', function (Blueprint $table) {
    $table->id();
    $table->string('brand');
    $table->string('model');
    $table->integer('year');
    $table->string('license_plate')->unique();
    $table->foreignId('category_id')->constrained()->onDelete('cascade');
    $table->decimal('daily_rate', 10, 2);
    $table->enum('fuel_type', ['essence', 'diesel', 'electric', 'hybrid']);
    $table->enum('transmission', ['manual', 'automatic']);
    $table->integer('seats');
    $table->string('image')->nullable();
    $table->enum('status', ['available', 'rented', 'maintenance', 'unavailable'])->default('available');
    $table->integer('mileage')->default(0);
    $table->timestamps();
});
```

#### Migration `insurances`
```php
Schema::create('insurances', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->text('description');
    $table->decimal('daily_rate', 10, 2);
    $table->text('coverage');
    $table->timestamps();
});
```

#### Migration `rentals`
```php
Schema::create('rentals', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->foreignId('vehicle_id')->constrained()->onDelete('cascade');
    $table->foreignId('insurance_id')->nullable()->constrained()->onDelete('set null');
    $table->date('start_date');
    $table->date('end_date');
    $table->string('pickup_location');
    $table->string('return_location');
    $table->enum('status', ['pending', 'confirmed', 'active', 'completed', 'cancelled'])->default('pending');
    $table->decimal('daily_rate', 10, 2);
    $table->decimal('insurance_rate', 10, 2)->default(0);
    $table->integer('total_days');
    $table->decimal('subtotal', 10, 2);
    $table->decimal('insurance_total', 10, 2)->default(0);
    $table->decimal('total_amount', 10, 2);
    $table->text('notes')->nullable();
    $table->timestamps();
});
```

#### Migration `payments`
```php
Schema::create('payments', function (Blueprint $table) {
    $table->id();
    $table->foreignId('rental_id')->constrained()->onDelete('cascade');
    $table->decimal('amount', 10, 2);
    $table->enum('payment_method', ['card', 'cash', 'mobile_money', 'bank_transfer']);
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
| GET | `/api/auth/profile` | Profil utilisateur | Authentifié |
| PUT | `/api/auth/profile` | Mise à jour profil | Authentifié |

### Corps des Requêtes

#### POST `/api/auth/register`
```json
{
    "name": "Ibrahima Fall",
    "email": "ibrahima@example.com",
    "password": "password123",
    "password_confirmation": "password123",
    "phone": "+221771234567",
    "license_number": "SN-2020-123456",
    "license_expiry": "2027-05-15",
    "address": "Dakar, Sénégal"
}
```

---

## 🚙 CRUD Véhicules

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/vehicles` | Liste des véhicules | Public |
| GET | `/api/vehicles/{id}` | Détail d'un véhicule | Public |
| POST | `/api/vehicles` | Créer un véhicule | Admin |
| PUT | `/api/vehicles/{id}` | Modifier un véhicule | Admin |
| DELETE | `/api/vehicles/{id}` | Supprimer un véhicule | Admin |
| GET | `/api/vehicles/available` | Véhicules disponibles | Public |
| PUT | `/api/vehicles/{id}/status` | Changer le statut | Admin |
| GET | `/api/vehicles/{id}/rentals` | Historique de location | Admin |

### Paramètres de Filtrage (GET `/api/vehicles`)

| Paramètre | Type | Description |
|-----------|------|-------------|
| `category_id` | integer | Filtrer par catégorie |
| `min_price` | decimal | Tarif minimum |
| `max_price` | decimal | Tarif maximum |
| `transmission` | string | Type de transmission |
| `fuel_type` | string | Type de carburant |
| `seats` | integer | Nombre de places |
| `start_date` | date | Disponible à partir de |
| `end_date` | date | Disponible jusqu'à |

### Corps des Requêtes

#### POST/PUT `/api/vehicles`
```json
{
    "brand": "Toyota",
    "model": "Corolla",
    "year": 2023,
    "license_plate": "DK-1234-AB",
    "category_id": 2,
    "daily_rate": 35000,
    "fuel_type": "essence",
    "transmission": "automatic",
    "seats": 5,
    "mileage": 15000,
    "image": "vehicles/corolla.jpg"
}
```

---

## 📋 CRUD Locations

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/rentals` | Liste des locations | Admin |
| GET | `/api/rentals/{id}` | Détail d'une location | Authentifié |
| POST | `/api/rentals` | Créer une location | Client |
| PUT | `/api/rentals/{id}` | Modifier une location | Admin |
| PUT | `/api/rentals/{id}/status` | Changer le statut | Admin |
| DELETE | `/api/rentals/{id}` | Annuler une location | Client/Admin |
| GET | `/api/my-rentals` | Mes locations | Client |
| GET | `/api/rentals/{id}/invoice` | Générer facture | Authentifié |
| GET | `/api/rentals/check-availability` | Vérifier disponibilité | Public |

### Corps des Requêtes

#### POST `/api/rentals`
```json
{
    "vehicle_id": 1,
    "start_date": "2025-02-01",
    "end_date": "2025-02-05",
    "pickup_location": "Aéroport Dakar",
    "return_location": "Aéroport Dakar",
    "insurance_id": 2,
    "notes": "Arrivée prévue à 14h"
}
```

#### GET `/api/rentals/check-availability`
```
?vehicle_id=1&start_date=2025-02-01&end_date=2025-02-05
```

### Réponse
```json
{
    "success": true,
    "data": {
        "available": true,
        "vehicle": {
            "id": 1,
            "brand": "Toyota",
            "model": "Corolla",
            "daily_rate": 35000
        },
        "calculation": {
            "total_days": 5,
            "daily_rate": 35000,
            "subtotal": 175000,
            "insurance_name": "Tous Risques",
            "insurance_daily": 5000,
            "insurance_total": 25000,
            "total_amount": 200000
        }
    }
}
```

---

## 💰 CRUD Paiements

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/payments` | Liste des paiements | Admin |
| GET | `/api/payments/{id}` | Détail d'un paiement | Authentifié |
| POST | `/api/rentals/{id}/pay` | Effectuer un paiement | Client |
| PUT | `/api/payments/{id}/status` | Changer le statut | Admin |
| POST | `/api/payments/{id}/refund` | Rembourser | Admin |

### Corps des Requêtes

#### POST `/api/rentals/{id}/pay`
```json
{
    "payment_method": "card",
    "transaction_id": "TXN-2025-001234"
}
```

---

## 👤 CRUD Clients

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/clients` | Liste des clients | Admin |
| GET | `/api/clients/{id}` | Détail d'un client | Admin |
| PUT | `/api/clients/{id}` | Modifier un client | Admin |
| DELETE | `/api/clients/{id}` | Supprimer un client | Admin |
| GET | `/api/clients/{id}/rentals` | Historique locations | Admin |

---

## ⚡ Fonctionnalités Supplémentaires

### 1. Vérification de Disponibilité par Période

```php
// VehicleService
public function checkAvailability($vehicleId, $startDate, $endDate)
{
    $vehicle = Vehicle::findOrFail($vehicleId);
    
    // Vérifier le statut du véhicule
    if ($vehicle->status !== 'available') {
        return ['available' => false, 'reason' => 'Véhicule non disponible'];
    }
    
    // Vérifier les locations existantes
    $conflictingRental = Rental::where('vehicle_id', $vehicleId)
        ->whereNotIn('status', ['cancelled', 'completed'])
        ->where(function ($query) use ($startDate, $endDate) {
            $query->whereBetween('start_date', [$startDate, $endDate])
                  ->orWhereBetween('end_date', [$startDate, $endDate])
                  ->orWhere(function ($q) use ($startDate, $endDate) {
                      $q->where('start_date', '<=', $startDate)
                        ->where('end_date', '>=', $endDate);
                  });
        })->exists();
    
    return [
        'available' => !$conflictingRental,
        'vehicle' => $vehicle
    ];
}
```

### 2. Calcul Automatique du Prix

```php
// RentalService
public function calculatePrice($vehicleId, $startDate, $endDate, $insuranceId = null)
{
    $vehicle = Vehicle::findOrFail($vehicleId);
    
    $start = Carbon::parse($startDate);
    $end = Carbon::parse($endDate);
    $totalDays = $end->diffInDays($start) + 1;
    
    $dailyRate = $vehicle->daily_rate;
    $subtotal = $dailyRate * $totalDays;
    
    $insuranceTotal = 0;
    $insuranceRate = 0;
    
    if ($insuranceId) {
        $insurance = Insurance::findOrFail($insuranceId);
        $insuranceRate = $insurance->daily_rate;
        $insuranceTotal = $insuranceRate * $totalDays;
    }
    
    return [
        'total_days' => $totalDays,
        'daily_rate' => $dailyRate,
        'subtotal' => $subtotal,
        'insurance_rate' => $insuranceRate,
        'insurance_total' => $insuranceTotal,
        'total_amount' => $subtotal + $insuranceTotal
    ];
}
```

### 3. Historique des Locations par Client

```php
// GET /api/my-rentals?status=completed&year=2025
public function myRentals(Request $request)
{
    $query = Rental::where('user_id', auth()->id())
        ->with(['vehicle', 'payment']);
    
    if ($request->status) {
        $query->where('status', $request->status);
    }
    if ($request->year) {
        $query->whereYear('start_date', $request->year);
    }
    
    $rentals = $query->orderByDesc('created_at')->paginate(10);
    
    return response()->json([
        'success' => true,
        'data' => $rentals,
        'summary' => [
            'total_rentals' => $rentals->total(),
            'total_spent' => Rental::where('user_id', auth()->id())
                ->where('status', 'completed')->sum('total_amount')
        ]
    ]);
}
```

### 4. Statistiques des Véhicules les Plus Loués

```php
// ReportController
public function vehicleStatistics(Request $request)
{
    $period = $request->period ?? 'month'; // month, year
    
    $stats = Rental::selectRaw('
            vehicle_id,
            COUNT(*) as rental_count,
            SUM(total_amount) as total_revenue,
            AVG(total_days) as avg_duration
        ')
        ->where('status', 'completed')
        ->when($period === 'month', fn($q) => $q->whereMonth('created_at', now()->month))
        ->when($period === 'year', fn($q) => $q->whereYear('created_at', now()->year))
        ->groupBy('vehicle_id')
        ->orderByDesc('rental_count')
        ->limit(10)
        ->get();
    
    $stats->load('vehicle:id,brand,model,license_plate');
    
    return response()->json([
        'success' => true,
        'data' => [
            'most_rented' => $stats,
            'period' => $period,
            'total_revenue' => $stats->sum('total_revenue'),
            'total_rentals' => $stats->sum('rental_count')
        ]
    ]);
}
```

---

## 📝 Validation des Données

### RentalRequest
```php
public function rules()
{
    return [
        'vehicle_id' => 'required|exists:vehicles,id',
        'start_date' => 'required|date|after_or_equal:today',
        'end_date' => 'required|date|after:start_date',
        'pickup_location' => 'required|string|max:255',
        'return_location' => 'required|string|max:255',
        'insurance_id' => 'nullable|exists:insurances,id',
        'notes' => 'nullable|string|max:500'
    ];
}

public function withValidator($validator)
{
    $validator->after(function ($validator) {
        $service = new VehicleService();
        $availability = $service->checkAvailability(
            $this->vehicle_id,
            $this->start_date,
            $this->end_date
        );
        
        if (!$availability['available']) {
            $validator->errors()->add('vehicle_id', 'Ce véhicule n\'est pas disponible pour cette période');
        }
    });
}
```

---

## 📮 Collection Postman - Structure

```
📁 Location Véhicules API
├── 📁 Auth
│   ├── Register
│   ├── Login
│   ├── Logout
│   └── Profile
├── 📁 Vehicles
│   ├── List Vehicles
│   ├── Get Vehicle
│   ├── Create Vehicle
│   ├── Update Vehicle
│   ├── Delete Vehicle
│   ├── Update Status
│   ├── Available Vehicles
│   └── Filter Vehicles
├── 📁 Rentals
│   ├── List Rentals
│   ├── Get Rental
│   ├── Create Rental
│   ├── Update Rental
│   ├── Update Status
│   ├── Cancel Rental
│   ├── My Rentals
│   ├── Check Availability
│   └── Generate Invoice
├── 📁 Payments
│   ├── List Payments
│   ├── Get Payment
│   ├── Make Payment
│   ├── Update Status
│   └── Refund
├── 📁 Clients
│   ├── List Clients
│   ├── Get Client
│   └── Client Rentals
├── 📁 Categories
│   ├── List Categories
│   └── Get Category
└── 📁 Statistics
    ├── Vehicle Stats
    └── Revenue Report
```

---

## ✅ Critères d'Évaluation

| Critère | Points |
|---------|--------|
| Authentification JWT | 15 |
| CRUD Véhicules complet | 15 |
| CRUD Locations complet | 20 |
| CRUD Clients complet | 10 |
| CRUD Paiements complet | 10 |
| Vérification disponibilité | 10 |
| Calcul automatique prix | 5 |
| Historique locations | 5 |
| Collection Postman complète | 10 |
| **Total** | **100** |

### Bonus (jusqu'à 10 points supplémentaires)
- Statistiques véhicules les plus loués (+3)
- Génération de facture PDF (+3)
- Seeders pour les données de test (+2)
- Tests unitaires (+2)

---

## 📅 Date de Rendu : 31/01/2026




