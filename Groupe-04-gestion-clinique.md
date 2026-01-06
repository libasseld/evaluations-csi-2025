# 🏥 Projet 2 : Application de Gestion de Clinique

## 📋 Description du Projet

Développer une API RESTful pour la gestion d'une clinique médicale. L'application permet de gérer les patients, médecins, rendez-vous et ordonnances avec trois types d'utilisateurs : **Patients**, **Médecins** et **Réceptionnistes**.

---

## 🎯 Objectifs Pédagogiques

- Implémenter l'authentification JWT avec plusieurs rôles
- Gérer des opérations CRUD avec des contraintes métier
- Maîtriser les relations Eloquent complexes
- Implémenter la validation des disponibilités
- Créer une collection Postman organisée

---

## 🗄️ Schéma de Base de Données

### Tables et Relations

```
┌─────────────────┐       ┌─────────────────┐
│     users       │       │  specialties    │
├─────────────────┤       ├─────────────────┤
│ id              │       │ id              │
│ name            │       │ name            │
│ email           │       │ description     │
│ password        │       │ created_at      │
│ role            │       │ updated_at      │
│ phone           │       └────────┬────────┘
│ created_at      │                │
│ updated_at      │                │
└────────┬────────┘                │
         │                         │
         │                         │
┌────────▼────────┐       ┌────────▼────────┐
│    patients     │       │    doctors      │
├─────────────────┤       ├─────────────────┤
│ id              │       │ id              │
│ user_id         │──FK   │ user_id         │──── FK
│ date_of_birth   │       │ specialty_id    │──── FK
│ gender          │       │ license_number  │
│ blood_type      │       │ consultation_fee│
│ address         │       │ bio             │
│ emergency_contact│      │ created_at      │
│ created_at      │       │ updated_at      │
│ updated_at      │       └────────┬────────┘
└────────┬────────┘                │
         │                         │
         │         ┌───────────────┤
         │         │               │
         │  ┌──────▼───────┐       │
         │  │ availabilities│      │
         │  ├──────────────┤       │
         │  │ id           │       │
         │  │ doctor_id    │──FK───┘
         │  │ day_of_week  │
         │  │ start_time   │
         │  │ end_time     │
         │  │ is_available │
         │  │ created_at   │
         │  │ updated_at   │
         │  └──────────────┘
         │
┌────────▼────────┐       ┌─────────────────┐
│  appointments   │       │  prescriptions  │
├─────────────────┤       ├─────────────────┤
│ id              │       │ id              │
│ patient_id      │──FK   │ appointment_id  │──── FK
│ doctor_id       │──FK   │ diagnosis       │
│ date            │       │ medications     │
│ time            │       │ notes           │
│ reason          │       │ created_at      │
│ status          │       │ updated_at      │
│ notes           │       └─────────────────┘
│ created_at      │
│ updated_at      │
└─────────────────┘

┌─────────────────┐
│ medical_records │
├─────────────────┤
│ id              │
│ patient_id      │──── FK
│ doctor_id       │──── FK
│ appointment_id  │──── FK
│ type            │
│ description     │
│ attachments     │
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
    $table->enum('role', ['patient', 'doctor', 'receptionist'])->default('patient');
    $table->string('phone')->nullable();
    $table->timestamps();
});
```

#### Migration `specialties`
```php
Schema::create('specialties', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->text('description')->nullable();
    $table->timestamps();
});
```

#### Migration `patients`
```php
Schema::create('patients', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->date('date_of_birth');
    $table->enum('gender', ['male', 'female', 'other']);
    $table->string('blood_type')->nullable();
    $table->text('address')->nullable();
    $table->string('emergency_contact')->nullable();
    $table->text('allergies')->nullable();
    $table->timestamps();
});
```

#### Migration `doctors`
```php
Schema::create('doctors', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->foreignId('specialty_id')->constrained()->onDelete('cascade');
    $table->string('license_number')->unique();
    $table->decimal('consultation_fee', 10, 2)->default(0);
    $table->text('bio')->nullable();
    $table->timestamps();
});
```

#### Migration `availabilities`
```php
Schema::create('availabilities', function (Blueprint $table) {
    $table->id();
    $table->foreignId('doctor_id')->constrained()->onDelete('cascade');
    $table->enum('day_of_week', ['monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday', 'sunday']);
    $table->time('start_time');
    $table->time('end_time');
    $table->boolean('is_available')->default(true);
    $table->timestamps();
    
    $table->unique(['doctor_id', 'day_of_week']);
});
```

#### Migration `appointments`
```php
Schema::create('appointments', function (Blueprint $table) {
    $table->id();
    $table->foreignId('patient_id')->constrained()->onDelete('cascade');
    $table->foreignId('doctor_id')->constrained()->onDelete('cascade');
    $table->date('date');
    $table->time('time');
    $table->string('reason');
    $table->enum('status', ['scheduled', 'confirmed', 'in_progress', 'completed', 'cancelled', 'no_show'])->default('scheduled');
    $table->text('notes')->nullable();
    $table->timestamps();
});
```

#### Migration `prescriptions`
```php
Schema::create('prescriptions', function (Blueprint $table) {
    $table->id();
    $table->foreignId('appointment_id')->constrained()->onDelete('cascade');
    $table->text('diagnosis');
    $table->text('medications'); // Liste des médicaments prescrits
    $table->text('notes')->nullable();
    $table->timestamps();
});
```

#### Migration `medical_records`
```php
Schema::create('medical_records', function (Blueprint $table) {
    $table->id();
    $table->foreignId('patient_id')->constrained()->onDelete('cascade');
    $table->foreignId('doctor_id')->constrained()->onDelete('cascade');
    $table->foreignId('appointment_id')->nullable()->constrained()->onDelete('set null');
    $table->enum('type', ['consultation', 'lab_result', 'imaging', 'procedure', 'note']);
    $table->text('description');
    $table->json('attachments')->nullable();
    $table->timestamps();
});
```

---

## 🔐 Authentification

### Endpoints d'Authentification

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| POST | `/api/auth/register` | Inscription (patients uniquement) | Public |
| POST | `/api/auth/register/doctor` | Inscription médecin | Réceptionniste |
| POST | `/api/auth/login` | Connexion | Public |
| POST | `/api/auth/logout` | Déconnexion | Authentifié |
| GET | `/api/auth/profile` | Profil utilisateur | Authentifié |
| PUT | `/api/auth/profile` | Mise à jour profil | Authentifié |

### Corps des Requêtes

#### POST `/api/auth/register` (Patient)
```json
{
    "name": "Amadou Diallo",
    "email": "amadou@example.com",
    "password": "password123",
    "password_confirmation": "password123",
    "phone": "+221771234567",
    "date_of_birth": "1990-05-15",
    "gender": "male",
    "blood_type": "O+",
    "address": "Dakar, Sénégal",
    "emergency_contact": "+221777654321"
}
```

#### POST `/api/auth/register/doctor`
```json
{
    "name": "Dr. Fatou Sow",
    "email": "dr.sow@clinique.com",
    "password": "password123",
    "password_confirmation": "password123",
    "phone": "+221781234567",
    "specialty_id": 1,
    "license_number": "MED-2025-001",
    "consultation_fee": 25000,
    "bio": "Spécialiste en médecine générale avec 10 ans d'expérience"
}
```

---

## 👨‍⚕️ CRUD Médecins

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/doctors` | Liste des médecins | Public |
| GET | `/api/doctors/{id}` | Détail d'un médecin | Public |
| PUT | `/api/doctors/{id}` | Modifier un médecin | Médecin/Réceptionniste |
| DELETE | `/api/doctors/{id}` | Supprimer un médecin | Réceptionniste |
| GET | `/api/doctors/{id}/availabilities` | Disponibilités d'un médecin | Public |
| POST | `/api/doctors/{id}/availabilities` | Définir disponibilités | Médecin |
| GET | `/api/doctors/specialty/{id}` | Médecins par spécialité | Public |

### Paramètres de Filtrage (GET `/api/doctors`)

| Paramètre | Type | Description |
|-----------|------|-------------|
| `specialty_id` | integer | Filtrer par spécialité |
| `available_date` | date | Médecins disponibles à cette date |
| `search` | string | Recherche par nom |

### Corps des Requêtes

#### POST `/api/doctors/{id}/availabilities`
```json
{
    "availabilities": [
        {
            "day_of_week": "monday",
            "start_time": "08:00",
            "end_time": "12:00",
            "is_available": true
        },
        {
            "day_of_week": "monday",
            "start_time": "14:00",
            "end_time": "18:00",
            "is_available": true
        },
        {
            "day_of_week": "wednesday",
            "start_time": "08:00",
            "end_time": "16:00",
            "is_available": true
        }
    ]
}
```

---

## 👤 CRUD Patients

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/patients` | Liste des patients | Médecin/Réceptionniste |
| GET | `/api/patients/{id}` | Détail d'un patient | Médecin/Réceptionniste/Patient (soi-même) |
| PUT | `/api/patients/{id}` | Modifier un patient | Patient (soi-même)/Réceptionniste |
| DELETE | `/api/patients/{id}` | Supprimer un patient | Réceptionniste |
| GET | `/api/patients/{id}/medical-history` | Historique médical | Médecin/Patient (soi-même) |
| GET | `/api/patients/{id}/appointments` | Rendez-vous du patient | Médecin/Patient (soi-même) |

### Réponse GET `/api/patients/{id}/medical-history`
```json
{
    "success": true,
    "data": {
        "patient": {
            "id": 1,
            "name": "Amadou Diallo",
            "date_of_birth": "1990-05-15",
            "blood_type": "O+",
            "allergies": "Pénicilline"
        },
        "records": [
            {
                "id": 1,
                "date": "2025-01-10",
                "type": "consultation",
                "doctor": "Dr. Fatou Sow",
                "diagnosis": "Grippe saisonnière",
                "medications": "Paracétamol 1000mg - 3 fois par jour pendant 5 jours"
            }
        ]
    }
}
```

---

## 📅 CRUD Rendez-vous

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/appointments` | Liste des rendez-vous | Authentifié |
| GET | `/api/appointments/{id}` | Détail d'un rendez-vous | Authentifié |
| POST | `/api/appointments` | Créer un rendez-vous | Patient/Réceptionniste |
| PUT | `/api/appointments/{id}` | Modifier un rendez-vous | Réceptionniste |
| PUT | `/api/appointments/{id}/status` | Changer le statut | Médecin/Réceptionniste |
| DELETE | `/api/appointments/{id}` | Annuler un rendez-vous | Patient/Réceptionniste |
| GET | `/api/appointments/date/{date}` | Rendez-vous par date | Médecin/Réceptionniste |
| GET | `/api/doctors/{id}/appointments` | Rendez-vous d'un médecin | Médecin |
| GET | `/api/appointments/available-slots` | Créneaux disponibles | Public |

### Corps des Requêtes

#### POST `/api/appointments`
```json
{
    "doctor_id": 1,
    "date": "2025-01-20",
    "time": "09:30",
    "reason": "Consultation générale - Maux de tête persistants"
}
```

#### PUT `/api/appointments/{id}/status`
```json
{
    "status": "completed",
    "notes": "Patient en bonne santé, prescription de vitamines"
}
```

#### GET `/api/appointments/available-slots?doctor_id=1&date=2025-01-20`
```json
{
    "success": true,
    "data": {
        "doctor": {
            "id": 1,
            "name": "Dr. Fatou Sow"
        },
        "date": "2025-01-20",
        "available_slots": [
            "08:00", "08:30", "09:00", "10:00", 
            "10:30", "11:00", "14:00", "14:30", 
            "15:00", "15:30", "16:00"
        ]
    }
}
```

---

## 💊 CRUD Ordonnances

| Méthode | Endpoint | Description | Accès |
|---------|----------|-------------|-------|
| GET | `/api/prescriptions` | Mes ordonnances | Patient |
| GET | `/api/prescriptions/{id}` | Détail d'une ordonnance | Patient/Médecin |
| POST | `/api/prescriptions` | Créer une ordonnance | Médecin |
| PUT | `/api/prescriptions/{id}` | Modifier une ordonnance | Médecin |
| DELETE | `/api/prescriptions/{id}` | Supprimer une ordonnance | Médecin |
| GET | `/api/appointments/{id}/prescription` | Ordonnance d'un RDV | Patient/Médecin |

### Corps des Requêtes

#### POST `/api/prescriptions`
```json
{
    "appointment_id": 1,
    "diagnosis": "Infection respiratoire haute",
    "medications": "1. Amoxicilline 500mg - 3 fois par jour pendant 7 jours (prendre pendant les repas)\n2. Paracétamol 1000mg - Si douleur, max 3 fois/jour pendant 5 jours",
    "notes": "Repos recommandé pendant 3 jours"
}
```

---

## ⚡ Fonctionnalités Supplémentaires

### 1. Vérification de Disponibilité des Médecins

```php
// AppointmentController
public function checkAvailability(Request $request)
{
    $doctor = Doctor::findOrFail($request->doctor_id);
    $date = Carbon::parse($request->date);
    $dayOfWeek = strtolower($date->format('l'));
    
    // Vérifier si le médecin travaille ce jour
    $availability = $doctor->availabilities()
        ->where('day_of_week', $dayOfWeek)
        ->where('is_available', true)
        ->first();
    
    if (!$availability) {
        return response()->json([
            'available' => false,
            'message' => 'Le médecin ne travaille pas ce jour'
        ]);
    }
    
    // Récupérer les créneaux déjà pris
    $bookedSlots = Appointment::where('doctor_id', $doctor->id)
        ->where('date', $date->format('Y-m-d'))
        ->whereNotIn('status', ['cancelled', 'no_show'])
        ->pluck('time')
        ->toArray();
    
    // Générer les créneaux disponibles (30 min chaque)
    $slots = [];
    $start = Carbon::parse($availability->start_time);
    $end = Carbon::parse($availability->end_time);
    
    while ($start < $end) {
        $slot = $start->format('H:i');
        if (!in_array($slot, $bookedSlots)) {
            $slots[] = $slot;
        }
        $start->addMinutes(30);
    }
    
    return response()->json([
        'available' => count($slots) > 0,
        'slots' => $slots
    ]);
}
```

### 2. Liste des Rendez-vous par Date et Médecin

```php
// GET /api/appointments?doctor_id=1&date=2025-01-20&status=scheduled
public function index(Request $request)
{
    $query = Appointment::with(['patient.user', 'doctor.user']);
    
    if ($request->user()->role === 'patient') {
        $query->where('patient_id', $request->user()->patient->id);
    } elseif ($request->user()->role === 'doctor') {
        $query->where('doctor_id', $request->user()->doctor->id);
    }
    
    if ($request->doctor_id) {
        $query->where('doctor_id', $request->doctor_id);
    }
    if ($request->date) {
        $query->whereDate('date', $request->date);
    }
    if ($request->status) {
        $query->where('status', $request->status);
    }
    
    return $query->orderBy('date')->orderBy('time')->paginate(15);
}
```

### 3. Historique Médical Complet par Patient

```php
// PatientController
public function medicalHistory($id)
{
    $patient = Patient::with([
        'appointments' => function ($query) {
            $query->where('status', 'completed')
                  ->with(['doctor.user', 'doctor.specialty', 'prescription'])
                  ->orderByDesc('date');
        },
        'medicalRecords' => function ($query) {
            $query->with('doctor.user')->orderByDesc('created_at');
        }
    ])->findOrFail($id);
    
    // Vérifier l'autorisation
    $this->authorize('viewMedicalHistory', $patient);
    
    return new PatientMedicalHistoryResource($patient);
}
```

---

## 📝 Validation des Données

### AppointmentRequest
```php
public function rules()
{
    return [
        'doctor_id' => 'required|exists:doctors,id',
        'date' => 'required|date|after_or_equal:today',
        'time' => 'required|date_format:H:i',
        'reason' => 'required|string|max:500'
    ];
}

public function withValidator($validator)
{
    $validator->after(function ($validator) {
        if (!$this->isSlotAvailable()) {
            $validator->errors()->add('time', 'Ce créneau n\'est pas disponible');
        }
    });
}
```

### PrescriptionRequest
```php
public function rules()
{
    return [
        'appointment_id' => 'required|exists:appointments,id',
        'diagnosis' => 'required|string',
        'medications' => 'required|string',
        'notes' => 'nullable|string'
    ];
}
```

---

## 🔒 Middleware et Autorisations

### Routes Protégées
```php
// routes/api.php
Route::middleware(['auth:sanctum'])->group(function () {
    // Routes Patient
    Route::middleware(['role:patient'])->group(function () {
        Route::get('my-appointments', [AppointmentController::class, 'myAppointments']);
        Route::get('my-prescriptions', [PrescriptionController::class, 'myPrescriptions']);
    });
    
    // Routes Médecin
    Route::middleware(['role:doctor'])->group(function () {
        Route::get('doctor/appointments', [AppointmentController::class, 'doctorAppointments']);
        Route::post('prescriptions', [PrescriptionController::class, 'store']);
        Route::put('appointments/{id}/status', [AppointmentController::class, 'updateStatus']);
    });
    
    // Routes Réceptionniste
    Route::middleware(['role:receptionist'])->group(function () {
        Route::post('auth/register/doctor', [AuthController::class, 'registerDoctor']);
        Route::apiResource('patients', PatientController::class);
    });
});
```

---

## 📮 Collection Postman - Structure

```
📁 Clinique API
├── 📁 Auth
│   ├── Register Patient
│   ├── Register Doctor (Receptionist)
│   ├── Login
│   ├── Logout
│   └── Profile
├── 📁 Doctors
│   ├── List Doctors
│   ├── Get Doctor
│   ├── Update Doctor
│   ├── Doctor Availabilities
│   ├── Set Availabilities
│   └── Doctors by Specialty
├── 📁 Patients
│   ├── List Patients
│   ├── Get Patient
│   ├── Update Patient
│   ├── Medical History
│   └── Patient Appointments
├── 📁 Appointments
│   ├── List Appointments
│   ├── Get Appointment
│   ├── Create Appointment
│   ├── Update Appointment
│   ├── Change Status
│   ├── Cancel Appointment
│   ├── Available Slots
│   └── Appointments by Date
├── 📁 Prescriptions
│   ├── List Prescriptions
│   ├── Get Prescription
│   ├── Create Prescription
│   └── Update Prescription
└── 📁 Specialties
    ├── List Specialties
    └── Get Specialty
```

### Variables d'Environnement Postman
```json
{
    "base_url": "http://localhost:8000/api",
    "patient_token": "",
    "doctor_token": "",
    "receptionist_token": ""
}
```

---

## ✅ Critères d'Évaluation

| Critère | Points |
|---------|--------|
| Authentification JWT multi-rôles | 15 |
| CRUD Médecins complet | 10 |
| CRUD Patients complet | 10 |
| CRUD Rendez-vous complet | 20 |
| CRUD Ordonnances complet | 15 |
| Vérification disponibilité | 10 |
| Historique médical | 5 |
| Validation des données | 5 |
| Collection Postman complète | 10 |
| **Total** | **100** |

### Bonus (jusqu'à 10 points supplémentaires)
- Pagination implémentée (+2)
- Seeders pour les données de test (+2)
- Notification par email pour rappel RDV (+3)
- Tests unitaires (+3)

---

## 📚 Ressources Utiles

- [Documentation Laravel Sanctum](https://laravel.com/docs/sanctum)
- [Laravel Policies](https://laravel.com/docs/authorization#creating-policies)
- [Carbon Date Handling](https://carbon.nesbot.com/docs/)
- [Form Request Validation](https://laravel.com/docs/validation)

---

## 📅 Date de Rendu : 31/01/2026




