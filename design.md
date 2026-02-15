# SUVIDHA - Design Document

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [System Components](#system-components)
3. [AI/ML Design](#aiml-design)
4. [Data Models](#data-models)
5. [API Design](#api-design)
6. [UI/UX Design](#uiux-design)
7. [Security Design](#security-design)
8. [Deployment Architecture](#deployment-architecture)

---

## 1. Architecture Overview

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        SUVIDHA KIOSK                            │
│  ┌────────────┐  ┌──────────────┐  ┌────────────┐             │
│  │  Touchscreen│  │   Camera     │  │ Microphone │             │
│  │   Display   │  │   (OCR)      │  │  (Voice)   │             │
│  └──────┬──────┘  └──────┬───────┘  └──────┬─────┘             │
│         │                │                  │                    │
│         └────────────────┴──────────────────┘                    │
│                          │                                       │
│                  ┌───────▼────────┐                             │
│                  │  Flutter App   │                             │
│                  │  (Frontend)    │                             │
│                  └───────┬────────┘                             │
└──────────────────────────┼──────────────────────────────────────┘
                           │ HTTPS/REST
                           │
        ┌──────────────────▼──────────────────┐
        │      SUVIDHA BACKEND (Cloud)        │
        │                                      │
        │  ┌─────────────────────────────┐   │
        │  │     FastAPI Server          │   │
        │  │  ┌──────────────────────┐   │   │
        │  │  │  Voice Service       │   │   │
        │  │  │  (Intent Recognition)│   │   │
        │  │  └──────────────────────┘   │   │
        │  │  ┌──────────────────────┐   │   │
        │  │  │  OCR Service         │   │   │
        │  │  │  (Bill Scanning)     │   │   │
        │  │  └──────────────────────┘   │   │
        │  │  ┌──────────────────────┐   │   │
        │  │  │  Payment Service     │   │   │
        │  │  │  (UPI + Cash)        │   │   │
        │  │  └──────────────────────┘   │   │
        │  └─────────────────────────────┘   │
        │                                      │
        │  ┌─────────────────────────────┐   │
        │  │   Database (Supabase)        │   │
        │  │   PostgreSQL                 │   │
        │  └─────────────────────────────┘   │
        └──────────────────┬───────────────────┘
                           │
        ┌──────────────────┴───────────────────┐
        │                                       │
   ┌────▼─────┐  ┌────────▼────┐  ┌──────▼─────┐
   │ Bhashini │  │    BBPS     │  │   UIDAI    │
   │   API    │  │  (Bills)    │  │ (Aadhaar)  │
   │ (Voice)  │  │             │  │            │
   └──────────┘  └─────────────┘  └────────────┘
```

### 1.2 Design Principles

1. **Voice-First:** Primary interface is voice, not touch
2. **Offline-Capable:** Core functions work without internet
3. **Fault-Tolerant:** Graceful degradation if AI fails
4. **Secure by Default:** All data encrypted, audit trails
5. **Inclusive Design:** Works for illiterate, elderly, disabled
6. **Scalable:** Supports 10,000+ kiosks from Day 1

### 1.3 Technology Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Frontend** | Flutter 3.0+ | Cross-platform, beautiful UI, fast |
| **Backend** | FastAPI (Python) | Async, high-performance, easy AI integration |
| **Database** | PostgreSQL (Supabase) | Reliable, scalable, real-time |
| **Voice AI** | Bhashini API / Google Speech | Government stack, multilingual |
| **OCR** | Google ML Kit / Tesseract | Accurate, offline-capable |
| **Payments** | UPI / BBPS | Standard, interoperable |
| **Hosting** | AWS / GCP | Scalable, reliable, compliant |
| **Caching** | Redis | Fast, reduces DB load |
| **CDN** | CloudFlare | Fast asset delivery |

---

## 2. System Components

### 2.1 Frontend (Flutter App)

**Purpose:** Kiosk user interface  
**Platform:** Android tablet (locked to kiosk mode)  
**Key Features:**
- Voice recording and playback
- Camera access for bill scanning
- QR code display for UPI
- Receipt printing (via thermal printer)
- Offline mode with data sync

**Component Diagram:**

```
┌────────────────────────────────────────────┐
│          Flutter Application               │
│                                            │
│  ┌──────────────────────────────────────┐ │
│  │         Presentation Layer           │ │
│  │  ┌──────┐  ┌──────┐  ┌──────┐       │ │
│  │  │ Home │  │Voice │  │ Bill │       │ │
│  │  │Screen│  │Screen│  │Screen│  ...  │ │
│  │  └──────┘  └──────┘  └──────┘       │ │
│  └──────────────────────────────────────┘ │
│                                            │
│  ┌──────────────────────────────────────┐ │
│  │         Business Logic Layer         │ │
│  │  ┌──────────┐  ┌─────────────┐      │ │
│  │  │   Bill   │  │   Payment   │      │ │
│  │  │ Manager  │  │   Manager   │ ...  │ │
│  │  └──────────┘  └─────────────┘      │ │
│  └──────────────────────────────────────┘ │
│                                            │
│  ┌──────────────────────────────────────┐ │
│  │         Service Layer                │ │
│  │  ┌─────────┐  ┌─────────┐           │ │
│  │  │   API   │  │  Voice  │           │ │
│  │  │ Service │  │ Service │    ...    │ │
│  │  └─────────┘  └─────────┘           │ │
│  └──────────────────────────────────────┘ │
│                                            │
│  ┌──────────────────────────────────────┐ │
│  │         Data Layer                   │ │
│  │  ┌──────────┐  ┌──────────┐         │ │
│  │  │  Local   │  │  Cache   │         │ │
│  │  │  Storage │  │  Manager │         │ │
│  │  └──────────┘  └──────────┘         │ │
│  └──────────────────────────────────────┘ │
└────────────────────────────────────────────┘
```

### 2.2 Backend (FastAPI Server)

**Purpose:** Business logic, AI processing, API endpoints  
**Architecture:** Microservices-ready monolith  
**Key Services:**

1. **Voice Service** - Speech-to-text, intent recognition
2. **OCR Service** - Bill image processing
3. **Bill Service** - Lookup, validation, caching
4. **Payment Service** - UPI QR, transaction processing
5. **Grievance Service** - Complaint management
6. **IoT Service** - Waste sensor data processing

**Service Architecture:**

```
┌───────────────────────────────────────────────┐
│            API Gateway (FastAPI)               │
│  ┌──────────────────────────────────────────┐ │
│  │   Rate Limiting, Auth, CORS, Logging     │ │
│  └──────────────────────────────────────────┘ │
└───────────────┬───────────────────────────────┘
                │
    ┌───────────┼───────────┐
    │           │           │
┌───▼────┐  ┌──▼─────┐  ┌──▼─────┐
│ Voice  │  │  OCR   │  │Payment │
│Service │  │Service │  │Service │
└───┬────┘  └───┬────┘  └───┬────┘
    │           │           │
    └───────────┴───────────┘
                │
         ┌──────▼──────┐
         │  Database   │
         │ (Supabase)  │
         └─────────────┘
```

### 2.3 Database Design

**Technology:** PostgreSQL (via Supabase)  
**Key Tables:**

```sql
users (
  user_id PK,
  aadhaar_number UNIQUE,
  name,
  phone_number,
  address,
  preferred_language,
  created_at,
  updated_at
)

bills (
  bill_id PK,
  user_id FK,
  consumer_id UNIQUE,
  service_type,
  billing_period,
  amount,
  due_date,
  status,
  created_at,
  updated_at
)

payments (
  payment_id PK,
  bill_id FK,
  user_id FK,
  amount,
  payment_method,
  payment_status,
  transaction_reference,
  payment_timestamp,
  receipt_url
)

grievances (
  grievance_id PK,
  user_id FK,
  category,
  description,
  location,
  image_url,
  status,
  submitted_at,
  resolved_at,
  admin_response
)

waste_sensors (
  sensor_id PK,
  location,
  latitude,
  longitude,
  fill_level,
  last_updated,
  next_collection
)

kiosks (
  kiosk_id PK,
  location,
  latitude,
  longitude,
  status,
  last_active,
  total_transactions
)

transactions_log (
  log_id PK,
  kiosk_id FK,
  user_id FK,
  transaction_type,
  status,
  error_message,
  timestamp
)
```

**Indexing Strategy:**
- Primary keys on all tables
- Unique index on consumer_id (bills)
- Composite index on (user_id, created_at) for fast user history
- GiST index on (latitude, longitude) for location queries

---

## 3. AI/ML Design

### 3.1 Voice Processing Architecture

```
┌────────────────────────────────────────────────┐
│           Voice Input (Audio Stream)           │
└─────────────────┬──────────────────────────────┘
                  │
         ┌────────▼────────┐
         │   Preprocessing │
         │  - Noise removal│
         │  - Normalization│
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │   Speech-to-Text│
         │  (Bhashini API) │
         │                 │
         │  Input: Audio   │
         │  Output: "bijli │
         │   ka bill"      │
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │ Intent Classifier│
         │                 │
         │  Model: Pattern │
         │  matching +     │
         │  Confidence     │
         │                 │
         │  Intent:        │
         │  PAY_ELECTRICITY│
         │  Confidence: 95%│
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │Entity Extraction│
         │                 │
         │  Extract:       │
         │  - Service type │
         │  - Consumer ID  │
         │  - Amount       │
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │  Response Gen   │
         │  (Template-based│
         │   + TTS)        │
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │  Voice Output   │
         │  "Namaste! Main │
         │   aapki madad   │
         │   karunga"      │
         └─────────────────┘
```

### 3.2 Intent Classification Model

**Approach:** Hybrid (Pattern Matching + ML-ready)

**Phase 1 (MVP):** Pattern-Based
```python
intent_patterns = {
    'PAY_ELECTRICITY_BILL': [
        r'(bijli|electricity|light|current).*(bill|bharna|payment)',
        r'(bill|bharna).*(bijli|electricity)',
    ],
    'PAY_WATER_BILL': [
        r'(paani|water|jal).*(bill|bharna|payment)',
    ],
    # ... more patterns
}

def classify_intent(text):
    for intent, patterns in intent_patterns.items():
        for pattern in patterns:
            if re.search(pattern, text, re.IGNORECASE):
                return intent, confidence_score
    return 'UNKNOWN', 0.0
```

**Phase 2 (Future):** ML-Based
- Model: BERT fine-tuned on Hindi civic services data
- Training data: 10,000+ labeled utterances
- Features: Word embeddings, context vectors
- Output: Intent + confidence (0-1)

### 3.3 OCR Pipeline

```
┌────────────────────────────────────────────┐
│      Bill Image (Camera Capture)          │
└─────────────────┬──────────────────────────┘
                  │
         ┌────────▼────────┐
         │ Image Enhancement│
         │  - Resize       │
         │  - Grayscale    │
         │  - Contrast++   │
         │  - Denoise      │
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │  Text Detection │
         │  (Google ML Kit)│
         │                 │
         │  Output: Bounding│
         │  boxes around   │
         │  text regions   │
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │ Text Recognition│
         │  (Tesseract 5)  │
         │                 │
         │  Output: Raw    │
         │  text string    │
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │ Data Extraction │
         │  (Regex + Rules)│
         │                 │
         │  Extract:       │
         │  - Consumer ID  │
         │  - Amount       │
         │  - Due Date     │
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │   Validation    │
         │  - Format check │
         │  - Checksum     │
         │  - Database     │
         │    lookup       │
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │  Structured Data│
         │  {              │
         │   consumer_id,  │
         │   amount,       │
         │   due_date      │
         │  }              │
         └─────────────────┘
```

**Regex Patterns:**
```python
patterns = {
    'consumer_id': [
        r'Consumer\s*No[\s:]*([A-Z0-9]{10,20})',
        r'Account\s*No[\s:]*([A-Z0-9]{10,20})',
    ],
    'amount': [
        r'Total\s*Amount[\s:]*₹?\s*(\d+(?:\.\d{2})?)',
        r'Bill\s*Amount[\s:]*₹?\s*(\d+(?:\.\d{2})?)',
    ],
    'due_date': [
        r'Due\s*Date[\s:]*(\d{2}[/-]\d{2}[/-]\d{4})',
    ]
}
```

---

## 4. Data Models

### 4.1 Domain Models (Backend)

```python
from pydantic import BaseModel
from enum import Enum
from datetime import datetime

class ServiceType(str, Enum):
    ELECTRICITY = "electricity"
    WATER = "water"
    GAS = "gas"
    MUNICIPAL_TAX = "municipal_tax"

class BillStatus(str, Enum):
    PENDING = "pending"
    PAID = "paid"
    OVERDUE = "overdue"
    CANCELLED = "cancelled"

class Bill(BaseModel):
    bill_id: str
    user_id: str
    consumer_id: str
    service_type: ServiceType
    billing_period: str
    amount: float
    due_date: datetime
    status: BillStatus
    created_at: datetime
    updated_at: datetime

class Payment(BaseModel):
    payment_id: str
    bill_id: str
    user_id: str
    amount: float
    payment_method: str
    payment_status: str
    transaction_reference: str
    payment_timestamp: datetime
    receipt_url: Optional[str]

class VoiceIntent(str, Enum):
    PAY_ELECTRICITY_BILL = "pay_electricity_bill"
    PAY_WATER_BILL = "pay_water_bill"
    PAY_GAS_BILL = "pay_gas_bill"
    CHECK_BILL_STATUS = "check_bill_status"
    REGISTER_GRIEVANCE = "register_grievance"
    CHECK_WASTE_COLLECTION = "check_waste_collection"
    UNKNOWN = "unknown"

class VoiceResponse(BaseModel):
    intent: VoiceIntent
    confidence: float
    extracted_entities: dict
    response_text: str
    response_audio: Optional[str]  # Base64 audio
```

---

## 5. API Design

### 5.1 REST API Endpoints

**Base URL:** `https://api.suvidha.gov.in/v1`

#### Authentication
```
POST /auth/login
Request:
{
  "aadhaar_number": "123456789012",
  "otp": "123456"
}
Response:
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1...",
  "user": { ... }
}
```

#### Voice Processing
```
POST /api/voice/process
Request:
{
  "text_input": "Bijli ka bill bharna hai",
  "language": "hi"
}
Response:
{
  "intent": "pay_electricity_bill",
  "confidence": 0.95,
  "extracted_entities": {
    "service_type": "electricity"
  },
  "response_text": "Namaste! Main aapki madad karunga."
}
```

#### OCR Bill Scanning
```
POST /api/ocr/scan
Request:
{
  "image_data": "base64_encoded_image",
  "document_type": "electricity_bill"
}
Response:
{
  "consumer_id": "ELEC1234567890",
  "bill_amount": 450.00,
  "due_date": "2026-02-10",
  "confidence": 0.87
}
```

#### Bill Lookup
```
GET /api/bills/lookup/{consumer_id}
Response:
{
  "success": true,
  "bill_found": true,
  "bill_details": {
    "bill_id": "bill_001",
    "consumer_id": "ELEC1234567890",
    "service_type": "electricity",
    "amount": 450.00,
    "due_date": "2026-02-10T23:59:59",
    "status": "pending"
  }
}
```

#### Payment Initiation
```
POST /api/payment/initiate
Request:
{
  "bill_id": "bill_001",
  "consumer_id": "ELEC1234567890",
  "payment_method": "upi"
}
Response:
{
  "success": true,
  "qr_code": "base64_qr_image",
  "transaction_ref": "TXN20260210ABC123",
  "amount": 450.00
}
```

#### Payment Confirmation
```
POST /api/payment/confirm
Request:
{
  "bill_id": "bill_001",
  "user_id": "user_001",
  "amount": 450.00,
  "payment_method": "cash",
  "transaction_reference": "TXN20260210ABC123"
}
Response:
{
  "success": true,
  "payment_id": "PAY20260210XYZ789",
  "receipt_id": "REC123456",
  "message": "Payment successful"
}
```

#### Grievance Submission
```
POST /api/grievance/submit
Request:
{
  "user_id": "user_001",
  "category": "Electricity",
  "description": "Power outage since morning",
  "location": "Sector 14, Gurugram"
}
Response:
{
  "success": true,
  "grievance_id": "GRV001",
  "reference_number": "GRV001",
  "message": "Grievance registered successfully"
}
```

#### Waste Sensors
```
GET /api/waste/sensors
Response:
{
  "success": true,
  "sensors": [
    {
      "sensor_id": "sensor_001",
      "location": "Sector 14 Market",
      "fill_level": 85,
      "next_collection": "2026-02-11T06:00:00"
    }
  ]
}
```

### 5.2 API Response Format

**Success Response:**
```json
{
  "success": true,
  "data": { ... },
  "message": "Operation successful",
  "timestamp": "2026-02-10T12:00:00Z"
}
```

**Error Response:**
```json
{
  "success": false,
  "error": {
    "code": "BILL_NOT_FOUND",
    "message": "No bill found for consumer ID",
    "details": "Consumer ID: ELEC1234567890"
  },
  "timestamp": "2026-02-10T12:00:00Z"
}
```

---

## 6. UI/UX Design

### 6.1 Design Principles

1. **Large Touch Targets:** Minimum 80x80px buttons
2. **High Contrast:** WCAG AAA compliance (7:1 ratio)
3. **Voice Feedback:** Every action confirmed audibly
4. **Simple Navigation:** Maximum 3 taps to complete task
5. **Error Recovery:** Clear error messages in Hindi
6. **Timeout Handling:** Return to home after 2 minutes inactivity

### 6.2 Color Scheme

```
Primary Blue: #2196F3 (Government services)
Success Green: #4CAF50 (Payment success)
Warning Orange: #FF9800 (Pending bills)
Error Red: #F44336 (Overdue, errors)
Background: #FAFAFA (Light gray)
Text: #212121 (Almost black)
```

### 6.3 Screen Flow

```
┌─────────────┐
│   Splash    │
│   Screen    │
└──────┬──────┘
       │
┌──────▼──────┐
│    Home     │◄──────────────┐
│   Screen    │               │
└──────┬──────┘               │
       │                      │
   ┌───┴───┬────────┐         │
   │       │        │         │
┌──▼───┐ ┌─▼────┐ ┌─▼────┐   │
│Elec- │ │Water │ │ Gas  │   │
│tric  │ │      │ │      │   │
└──┬───┘ └──┬───┘ └──┬───┘   │
   │        │        │        │
   └────────┴────────┘        │
          │                   │
    ┌─────▼──────┐            │
    │   Voice    │            │
    │   Input    │            │
    └─────┬──────┘            │
          │                   │
    ┌─────▼──────┐            │
    │   Bill     │            │
    │  Scanner   │            │
    └─────┬──────┘            │
          │                   │
    ┌─────▼──────┐            │
    │   Bill     │            │
    │  Details   │            │
    └─────┬──────┘            │
          │                   │
    ┌─────▼──────┐            │
    │  Payment   │            │
    │   Screen   │            │
    └─────┬──────┘            │
          │                   │
    ┌─────▼──────┐            │
    │  Receipt   │            │
    │   Screen   │────────────┘
    └────────────┘
```

### 6.4 Accessibility Features

- **Voice Navigation:** Entire app navigable by voice
- **Screen Reader:** TalkBack support for Android
- **Large Fonts:** Minimum 18sp for body text
- **Haptic Feedback:** Vibration on button press
- **Audio Cues:** Sound effects for success/error
- **Timeout Warnings:** "Aap abhi bhi yahaan hain?" before timeout

---

## 7. Security Design

### 7.1 Security Architecture

```
┌──────────────────────────────────────────┐
│           Security Layers                │
│                                          │
│  ┌────────────────────────────────────┐ │
│  │  1. Network Security               │ │
│  │     - HTTPS/TLS 1.3                │ │
│  │     - Certificate Pinning          │ │
│  │     - VPN for Kiosk-Server         │ │
│  └────────────────────────────────────┘ │
│                                          │
│  ┌────────────────────────────────────┐ │
│  │  2. Authentication & Authorization │ │
│  │     - Aadhaar-based auth           │ │
│  │     - JWT tokens (short-lived)     │ │
│  │     - Role-based access control    │ │
│  └────────────────────────────────────┘ │
│                                          │
│  ┌────────────────────────────────────┐ │
│  │  3. Data Protection                │ │
│  │     - Encryption at rest (AES-256) │ │
│  │     - Encryption in transit (TLS)  │ │
│  │     - Tokenization of PII          │ │
│  └────────────────────────────────────┘ │
│                                          │
│  ┌────────────────────────────────────┐ │
│  │  4. Application Security           │ │
│  │     - Input validation             │ │
│  │     - SQL injection protection     │ │
│  │     - XSS protection               │ │
│  │     - Rate limiting                │ │
│  └────────────────────────────────────┘ │
│                                          │
│  ┌────────────────────────────────────┐ │
│  │  5. Audit & Monitoring             │ │
│  │     - Transaction logs             │ │
│  │     - Anomaly detection            │ │
│  │     - SIEM integration             │ │
│  └────────────────────────────────────┘ │
└──────────────────────────────────────────┘
```

### 7.2 Data Privacy

**PII Handling:**
- Aadhaar number: Hashed (SHA-256) + salted
- Phone number: Encrypted (AES-256)
- Payment data: PCI-DSS compliant storage
- Retention: 7 years (as per regulation)
- Deletion: User right to be forgotten

**Consent Management:**
- Explicit consent for Aadhaar usage
- Opt-in for SMS notifications
- Privacy policy displayed at kiosk

---

## 8. Deployment Architecture

### 8.1 Cloud Infrastructure (AWS)

```
┌─────────────────────────────────────────────────┐
│                 AWS Cloud                       │
│                                                 │
│  ┌───────────────────────────────────────────┐ │
│  │       CloudFront (CDN)                    │ │
│  │       - Static assets                     │ │
│  │       - Image caching                     │ │
│  └───────────────┬───────────────────────────┘ │
│                  │                              │
│  ┌───────────────▼───────────────────────────┐ │
│  │    Application Load Balancer (ALB)       │ │
│  │    - SSL termination                     │ │
│  │    - Health checks                       │ │
│  └───────────────┬───────────────────────────┘ │
│                  │                              │
│         ┌────────┴────────┐                     │
│         │                 │                     │
│  ┌──────▼──────┐   ┌──────▼──────┐            │
│  │   ECS/EKS   │   │   ECS/EKS   │            │
│  │  (Backend)  │   │  (Backend)  │            │
│  │  Container  │   │  Container  │            │
│  │   Zone 1    │   │   Zone 2    │            │
│  └──────┬──────┘   └──────┬──────┘            │
│         │                 │                     │
│         └────────┬────────┘                     │
│                  │                              │
│  ┌───────────────▼───────────────────────────┐ │
│  │       RDS PostgreSQL (Multi-AZ)          │ │
│  │       - Primary in Zone 1                │ │
│  │       - Replica in Zone 2                │ │
│  └───────────────────────────────────────────┘ │
│                                                 │
│  ┌───────────────────────────────────────────┐ │
│  │       ElastiCache Redis                  │ │
│  │       - Session storage                  │ │
│  │       - Bill caching                     │ │
│  └───────────────────────────────────────────┘ │
│                                                 │
│  ┌───────────────────────────────────────────┐ │
│  │       S3 Buckets                         │ │
│  │       - Receipt PDFs                     │ │
│  │       - Backup images                    │ │
│  └───────────────────────────────────────────┘ │
└─────────────────────────────────────────────────┘
```

### 8.2 Kiosk Deployment

**Hardware Specs:**
- **Tablet:** Android 10+, 4GB RAM, 64GB storage
- **Camera:** 8MP, autofocus
- **Microphone:** Noise-canceling
- **Printer:** 80mm thermal, Bluetooth
- **Enclosure:** Steel, vandal-proof
- **Power:** Solar + battery backup

**Software:**
- Android MDM (Mobile Device Management)
- Kiosk mode (app locked to full screen)
- Auto-update over WiFi
- Remote monitoring

### 8.3 CI/CD Pipeline

```
┌──────────────┐
│   GitHub     │
│  (Code Repo) │
└──────┬───────┘
       │
       │ Push/PR
       │
┌──────▼───────┐
│ GitHub       │
│ Actions      │
│ (CI)         │
│              │
│ - Lint       │
│ - Test       │
│ - Build      │
└──────┬───────┘
       │
       │ Build Success
       │
┌──────▼───────┐
│  Docker Hub  │
│  (Container  │
│   Registry)  │
└──────┬───────┘
       │
       │ Deploy
       │
┌──────▼───────┐
│  AWS ECS/EKS │
│  (Production)│
│              │
│ - Rolling    │
│   update     │
│ - Health     │
│   check      │
└──────────────┘
```

### 8.4 Monitoring & Observability

**Tools:**
- **Logs:** CloudWatch Logs, ELK Stack
- **Metrics:** Prometheus + Grafana
- **Tracing:** AWS X-Ray
- **Alerts:** PagerDuty, Slack

**Key Metrics:**
- API response time (p50, p95, p99)
- Error rate (%)
- Throughput (requests/sec)
- Database query time
- Kiosk uptime (%)
- Voice recognition accuracy (%)
- OCR accuracy (%)

---

## 9. Testing Strategy

### 9.1 Testing Pyramid

```
         ┌─────────────┐
         │     E2E     │  (10%)
         │   Tests     │
         ├─────────────┤
         │ Integration │  (20%)
         │    Tests    │
         ├─────────────┤
         │    Unit     │  (70%)
         │   Tests     │
         └─────────────┘
```

### 9.2 Test Coverage

**Backend:**
- Unit tests: 80% coverage
- Integration tests: API endpoints
- Load tests: 1000 concurrent users

**Frontend:**
- Widget tests: All screens
- Integration tests: User flows
- UI tests: Accessibility

**AI Models:**
- Voice: 1000 test utterances
- OCR: 500 bill images
- Accuracy: >85% threshold

---

## Document Control

**Version:** 1.0  
**Last Updated:** February 15, 2026  
**Authors:** [Your Team Name]  
**Approved By:** [Faculty Mentor]

---

**End of Design Document**
