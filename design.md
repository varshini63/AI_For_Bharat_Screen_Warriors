# Design Document: Healthcare Blockchain Platform

## Overview

The Healthcare Blockchain Platform is a decentralized system that combines blockchain technology, Self-Sovereign Identity (SSI), IPFS storage, and AI-powered fraud detection to create a secure, patient-controlled medical record management system. The architecture follows a multi-tier design with clear separation between the frontend (ReactJS), backend (Flask), blockchain layer (Ethereum), storage layer (IPFS), and AI/ML components.

The system enables patients to maintain sovereignty over their medical data while allowing authorized healthcare providers to access records through smart contract-based access control. Federated learning ensures that fraud detection models improve collaboratively across hospitals without compromising patient privacy.

## Architecture

### High-Level Architecture

The system consists of six primary layers:

1. **Presentation Layer**: ReactJS web application providing user interfaces for patients and doctors
2. **Application Layer**: Flask-based REST API handling business logic and orchestration
3. **Blockchain Layer**: Ethereum smart contracts managing access control, record metadata, and audit logs
4. **Storage Layer**: IPFS providing decentralized, content-addressed file storage
5. **Identity Layer**: SSI module integrated with MetaMask for blockchain-based authentication
6. **AI/ML Layer**: Fraud detection models with federated learning capabilities

### Component Interaction Flow

```
[ReactJS Frontend] <--> [Flask Backend API]
                            |
                            +---> [SSI Authentication Module]
                            |
                            +---> [Ethereum Blockchain]
                            |       |
                            |       +---> [Access Control Smart Contract]
                            |       +---> [Medical Record Registry Contract]
                            |       +---> [Prescription Contract]
                            |
                            +---> [IPFS Storage]
                            |
                            +---> [AI Fraud Detector]
                                    |
                                    +---> [Federated Learning Aggregator]
```

### Network Architecture

- **Frontend**: Deployed on AWS S3 + CloudFront for static hosting
- **Backend**: Deployed on AWS ECS (containerized Flask services)
- **Blockchain**: Ethereum network (Ganache for development, private consortium or mainnet for production)
- **IPFS**: IPFS nodes running on AWS EC2 instances
- **Database**: PostgreSQL on AWS RDS for off-chain metadata and caching
- **AI Services**: AWS SageMaker for model training and inference

## Components and Interfaces

### 1. Frontend (ReactJS)

**Responsibilities:**
- Render user interfaces for patients and doctors
- Integrate with MetaMask for wallet connection
- Submit transactions to backend API
- Display blockchain transaction status
- Provide real-time updates on access grants and record uploads

**Key Components:**
- `AuthenticationService`: Handles MetaMask connection and signature verification
- `PatientDashboard`: Displays medical records, access grants, and prescriptions
- `DoctorDashboard`: Shows accessible patients and their records
- `RecordUploader`: Manages file uploads with progress tracking
- `AccessControlManager`: UI for granting/revoking doctor access
- `PrescriptionViewer`: Displays prescription history

**API Interface:**
```javascript
// Authentication
POST /api/auth/register
POST /api/auth/login
POST /api/auth/verify

// Patient operations
POST /api/patient/upload-record
GET /api/patient/records
POST /api/patient/grant-access
POST /api/patient/revoke-access
GET /api/patient/access-log

// Doctor operations
GET /api/doctor/patients
GET /api/doctor/record/:recordId
POST /api/doctor/prescription
GET /api/doctor/prescriptions/:patientId
```

### 2. Backend API (Flask)

**Responsibilities:**
- Authenticate users via SSI and wallet signatures
- Orchestrate interactions between blockchain, IPFS, and database
- Validate input data and enforce business rules
- Manage session state and caching
- Trigger AI fraud detection analysis
- Provide REST API endpoints for frontend

**Key Modules:**

**AuthenticationModule:**
```python
class AuthenticationModule:
    def register_user(wallet_address, role, profile_data) -> user_id
    def verify_signature(wallet_address, signature, message) -> bool
    def create_session(user_id) -> session_token
    def validate_session(session_token) -> user_id
```

**RecordManagementModule:**
```python
class RecordManagementModule:
    def upload_record(patient_id, file_data, metadata) -> record_id
    def get_patient_records(patient_id) -> List[Record]
    def get_record_by_id(record_id, requester_id) -> Record
    def verify_access(patient_id, doctor_id, record_id) -> bool
```

**AccessControlModule:**
```python
class AccessControlModule:
    def grant_access(patient_id, doctor_id, record_ids) -> transaction_hash
    def revoke_access(patient_id, doctor_id) -> transaction_hash
    def check_access(patient_id, doctor_id, record_id) -> bool
    def get_access_log(patient_id) -> List[AccessEvent]
```

**PrescriptionModule:**
```python
class PrescriptionModule:
    def create_prescription(doctor_id, patient_id, prescription_data) -> transaction_hash
    def get_prescriptions(patient_id) -> List[Prescription]
    def verify_prescription(prescription_id) -> Prescription
```

### 3. Blockchain Layer (Ethereum + Solidity)

**Smart Contracts:**

**AccessControlContract:**
```solidity
contract AccessControlContract {
    struct AccessGrant {
        address patient;
        address doctor;
        uint256[] recordIds;
        uint256 grantedAt;
        bool isActive;
    }
    
    mapping(bytes32 => AccessGrant) public accessGrants;
    
    function grantAccess(address doctor, uint256[] memory recordIds) external;
    function revokeAccess(address doctor) external;
    function hasAccess(address patient, address doctor, uint256 recordId) external view returns (bool);
    
    event AccessGranted(address indexed patient, address indexed doctor, uint256[] recordIds);
    event AccessRevoked(address indexed patient, address indexed doctor);
}
```

**MedicalRecordRegistry:**
```solidity
contract MedicalRecordRegistry {
    struct MedicalRecord {
        address patient;
        string ipfsHash;
        uint256 timestamp;
        string metadata;
        bool exists;
    }
    
    mapping(uint256 => MedicalRecord) public records;
    uint256 public recordCount;
    
    function registerRecord(string memory ipfsHash, string memory metadata) external returns (uint256);
    function getRecord(uint256 recordId) external view returns (MedicalRecord memory);
    function getPatientRecords(address patient) external view returns (uint256[] memory);
    
    event RecordRegistered(uint256 indexed recordId, address indexed patient, string ipfsHash);
}
```

**PrescriptionContract:**
```solidity
contract PrescriptionContract {
    struct Prescription {
        address doctor;
        address patient;
        string medication;
        string dosage;
        uint256 timestamp;
        string diagnosis;
    }
    
    mapping(uint256 => Prescription) public prescriptions;
    uint256 public prescriptionCount;
    
    function issuePrescription(
        address patient,
        string memory medication,
        string memory dosage,
        string memory diagnosis
    ) external returns (uint256);
    
    function getPrescription(uint256 prescriptionId) external view returns (Prescription memory);
    function getPatientPrescriptions(address patient) external view returns (uint256[] memory);
    
    event PrescriptionIssued(uint256 indexed prescriptionId, address indexed doctor, address indexed patient);
}
```

### 4. Storage Layer (IPFS)

**Responsibilities:**
- Store encrypted medical record files
- Provide content-addressed retrieval
- Ensure data availability through replication
- Support pinning for critical records

**IPFS Integration Module:**
```python
class IPFSStorageModule:
    def upload_file(file_data, encryption_key) -> ipfs_hash
    def retrieve_file(ipfs_hash, decryption_key) -> file_data
    def pin_file(ipfs_hash) -> bool
    def check_availability(ipfs_hash) -> bool
```

**Encryption Strategy:**
- Files encrypted using AES-256 before IPFS upload
- Encryption keys derived from patient's wallet private key
- Symmetric key encrypted with doctor's public key when access granted
- Key management handled by backend with secure key storage (AWS KMS)

### 5. Identity Layer (SSI + MetaMask)

**Responsibilities:**
- Generate decentralized identifiers (DIDs)
- Manage wallet-based authentication
- Verify cryptographic signatures
- Link blockchain addresses to user profiles

**SSI Module:**
```python
class SSIModule:
    def generate_did(wallet_address) -> did
    def create_verifiable_credential(did, claims) -> credential
    def verify_credential(credential) -> bool
    def sign_message(private_key, message) -> signature
    def verify_signature(public_key, message, signature) -> bool
```

**Authentication Flow:**
1. User connects MetaMask wallet to frontend
2. Frontend requests signature of challenge message
3. User signs message with private key via MetaMask
4. Backend verifies signature using wallet's public address
5. Backend creates session token and returns to frontend
6. Subsequent requests include session token for authentication

### 6. AI/ML Layer

**Fraud Detection Model:**

**Architecture:**
- Anomaly detection using Isolation Forest and Autoencoder
- Classification model for known fraud patterns (Random Forest)
- Ensemble approach combining multiple detection methods

**Features Extracted:**
- Prescription frequency per patient
- Dosage amounts compared to standard ranges
- Doctor prescription patterns
- Temporal patterns (time between prescriptions)
- Diagnosis-medication consistency
- Patient visit frequency

**FraudDetectionModule:**
```python
class FraudDetectionModule:
    def analyze_record(record_data) -> fraud_score, anomaly_details
    def analyze_prescription(prescription_data) -> fraud_score, anomaly_details
    def train_model(training_data) -> model
    def update_model(model_updates) -> updated_model
    def get_fraud_threshold() -> float
```

**Federated Learning Architecture:**

**Components:**
- **Local Trainer**: Runs at each hospital, trains on local data
- **Central Aggregator**: Aggregates model updates using Federated Averaging (FedAvg)
- **Model Repository**: Stores global model versions
- **Secure Communication**: TLS-encrypted channels for model update transmission

**Federated Learning Flow:**
1. Central aggregator distributes initial global model to hospitals
2. Each hospital trains model on local patient data
3. Hospitals compute model parameter updates (gradients)
4. Hospitals send encrypted updates to central aggregator
5. Aggregator performs weighted averaging of updates
6. Aggregator distributes new global model to all hospitals
7. Process repeats iteratively

**FederatedLearningModule:**
```python
class FederatedLearningModule:
    def train_local_model(local_data, global_model) -> model_update
    def encrypt_model_update(model_update, public_key) -> encrypted_update
    def aggregate_updates(encrypted_updates) -> global_model
    def distribute_global_model(global_model, hospitals) -> bool
```

**Privacy Guarantees:**
- Differential privacy applied to model updates
- Secure multi-party computation for aggregation
- No raw patient data leaves hospital premises
- Model updates contain only aggregated gradients

## Data Models

### User Profile
```python
{
    "user_id": "uuid",
    "wallet_address": "0x...",
    "did": "did:ethr:0x...",
    "role": "patient | doctor",
    "profile": {
        "name": "string",
        "email": "string",
        "phone": "string",
        "hospital_affiliation": "string (for doctors)",
        "license_number": "string (for doctors)"
    },
    "created_at": "timestamp",
    "updated_at": "timestamp"
}
```

### Medical Record
```python
{
    "record_id": "uint256",
    "patient_id": "uuid",
    "patient_address": "0x...",
    "ipfs_hash": "Qm...",
    "encrypted_key": "base64_string",
    "metadata": {
        "file_name": "string",
        "file_type": "string",
        "file_size": "integer",
        "upload_date": "timestamp",
        "description": "string",
        "record_type": "lab_result | imaging | prescription | diagnosis"
    },
    "blockchain_tx": "0x...",
    "fraud_score": "float",
    "flagged": "boolean"
}
```

### Access Grant
```python
{
    "grant_id": "bytes32",
    "patient_address": "0x...",
    "doctor_address": "0x...",
    "record_ids": ["uint256[]"],
    "granted_at": "timestamp",
    "revoked_at": "timestamp | null",
    "is_active": "boolean",
    "blockchain_tx": "0x..."
}
```

### Prescription
```python
{
    "prescription_id": "uint256",
    "doctor_address": "0x...",
    "patient_address": "0x...",
    "medication": "string",
    "dosage": "string",
    "frequency": "string",
    "duration": "string",
    "diagnosis": "string",
    "issued_at": "timestamp",
    "blockchain_tx": "0x...",
    "fraud_score": "float",
    "flagged": "boolean"
}
```

### Fraud Alert
```python
{
    "alert_id": "uuid",
    "record_id": "uint256 | null",
    "prescription_id": "uint256 | null",
    "fraud_score": "float",
    "anomaly_type": "duplicate | excessive_dosage | inconsistent_diagnosis | unusual_pattern",
    "details": "string",
    "flagged_at": "timestamp",
    "reviewed": "boolean",
    "reviewer_notes": "string"
}
```

### Federated Learning Session
```python
{
    "session_id": "uuid",
    "round_number": "integer",
    "participating_hospitals": ["hospital_ids"],
    "global_model_version": "string",
    "model_updates": [
        {
            "hospital_id": "uuid",
            "update_hash": "string",
            "submitted_at": "timestamp"
        }
    ],
    "aggregation_completed": "boolean",
    "completed_at": "timestamp"
}
```

## Database Schema (PostgreSQL)

### Users Table
```sql
CREATE TABLE users (
    user_id UUID PRIMARY KEY,
    wallet_address VARCHAR(42) UNIQUE NOT NULL,
    did VARCHAR(255) UNIQUE NOT NULL,
    role VARCHAR(20) NOT NULL CHECK (role IN ('patient', 'doctor')),
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255),
    phone VARCHAR(20),
    hospital_affiliation VARCHAR(255),
    license_number VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_wallet_address ON users(wallet_address);
CREATE INDEX idx_role ON users(role);
```

### Medical Records Cache Table
```sql
CREATE TABLE medical_records (
    record_id BIGINT PRIMARY KEY,
    patient_id UUID REFERENCES users(user_id),
    ipfs_hash VARCHAR(255) NOT NULL,
    encrypted_key TEXT NOT NULL,
    file_name VARCHAR(255),
    file_type VARCHAR(50),
    file_size BIGINT,
    description TEXT,
    record_type VARCHAR(50),
    blockchain_tx VARCHAR(66),
    fraud_score DECIMAL(5,4),
    flagged BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_patient_id ON medical_records(patient_id);
CREATE INDEX idx_flagged ON medical_records(flagged);
```

### Access Grants Cache Table
```sql
CREATE TABLE access_grants (
    grant_id VARCHAR(66) PRIMARY KEY,
    patient_address VARCHAR(42) NOT NULL,
    doctor_address VARCHAR(42) NOT NULL,
    record_ids BIGINT[],
    granted_at TIMESTAMP NOT NULL,
    revoked_at TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    blockchain_tx VARCHAR(66)
);

CREATE INDEX idx_patient_doctor ON access_grants(patient_address, doctor_address);
CREATE INDEX idx_is_active ON access_grants(is_active);
```

### Prescriptions Cache Table
```sql
CREATE TABLE prescriptions (
    prescription_id BIGINT PRIMARY KEY,
    doctor_address VARCHAR(42) NOT NULL,
    patient_address VARCHAR(42) NOT NULL,
    medication VARCHAR(255) NOT NULL,
    dosage VARCHAR(100) NOT NULL,
    frequency VARCHAR(100),
    duration VARCHAR(100),
    diagnosis TEXT,
    issued_at TIMESTAMP NOT NULL,
    blockchain_tx VARCHAR(66),
    fraud_score DECIMAL(5,4),
    flagged BOOLEAN DEFAULT FALSE
);

CREATE INDEX idx_patient_prescriptions ON prescriptions(patient_address);
CREATE INDEX idx_doctor_prescriptions ON prescriptions(doctor_address);
CREATE INDEX idx_flagged_prescriptions ON prescriptions(flagged);
```

### Fraud Alerts Table
```sql
CREATE TABLE fraud_alerts (
    alert_id UUID PRIMARY KEY,
    record_id BIGINT REFERENCES medical_records(record_id),
    prescription_id BIGINT REFERENCES prescriptions(prescription_id),
    fraud_score DECIMAL(5,4) NOT NULL,
    anomaly_type VARCHAR(100) NOT NULL,
    details TEXT,
    flagged_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    reviewed BOOLEAN DEFAULT FALSE,
    reviewer_notes TEXT
);

CREATE INDEX idx_reviewed ON fraud_alerts(reviewed);
CREATE INDEX idx_flagged_at ON fraud_alerts(flagged_at);
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Authentication and Identity Properties

**Property 1: Unique Identity Generation**
*For any* set of user registrations, all generated DIDs and wallet addresses must be unique across the system.
**Validates: Requirements 1.1**

**Property 2: Signature Verification Correctness**
*For any* wallet address and signed message, signature verification must succeed if and only if the signature was created with the corresponding private key.
**Validates: Requirements 1.2**

**Property 3: Session Creation After Authentication**
*For any* successful authentication, a valid session token must be created and subsequent requests with that token must be authorized.
**Validates: Requirements 1.3**

**Property 4: Profile Storage and Retrieval**
*For any* registered user, querying the blockchain by wallet address must return the stored profile information.
**Validates: Requirements 1.4**

**Property 5: Single Role Assignment**
*For any* registered user, they must have exactly one role (either Patient or Doctor), never zero or multiple roles.
**Validates: Requirements 1.5**

### Medical Record Management Properties

**Property 6: Upload and Blockchain Recording Round Trip**
*For any* medical file uploaded by a patient, the file must be stored in IPFS with a returned hash, and that hash must be recorded on the blockchain linked to the patient's wallet address.
**Validates: Requirements 2.1, 2.2**

**Property 7: Complete Record Retrieval**
*For any* patient, querying their medical records must return all IPFS hashes of files they have uploaded, with no omissions.
**Validates: Requirements 2.3**

**Property 8: File Format Support**
*For any* file in a supported format (PDF, DICOM, JPEG, PNG), the upload and retrieval process must succeed and return the original file content.
**Validates: Requirements 2.4**

**Property 9: Metadata Completeness**
*For any* stored medical record, the blockchain entry must include a timestamp and all specified metadata fields.
**Validates: Requirements 2.5**

**Property 10: Record Immutability**
*For any* medical record stored on the blockchain, attempts to modify or delete the record must fail, and the original record must remain unchanged.
**Validates: Requirements 2.6, 7.1, 7.5**

### Access Control Properties

**Property 11: Access Grant and Verification**
*For any* patient-doctor pair, when a patient grants access to specific records, subsequent access verification for those records must return true, and verification for non-granted records must return false.
**Validates: Requirements 3.1, 3.3, 3.5**

**Property 12: Access Revocation**
*For any* active access grant, when the patient revokes access, subsequent access verification must return false.
**Validates: Requirements 3.2**

**Property 13: Access Event Logging**
*For any* access grant or revocation action, a corresponding event must be emitted and stored in the blockchain event log.
**Validates: Requirements 3.4**

**Property 14: Complete Audit Trail**
*For any* patient, the audit trail must contain all access grants, revocations, and record retrieval operations performed on their records.
**Validates: Requirements 3.6, 7.3**

**Property 15: Unauthorized Access Rejection**
*For any* doctor attempting to access a patient's medical record without a valid access token, the request must be rejected and the attempt must be logged.
**Validates: Requirements 4.6**

### Doctor Operations Properties

**Property 16: Verified Record Retrieval**
*For any* doctor with a valid access token for a patient's record, the retrieval process must verify the token, fetch the IPFS hash from the blockchain, retrieve the file from IPFS, and return the correct decrypted file.
**Validates: Requirements 4.1, 4.2**

**Property 17: Prescription Immutability**
*For any* prescription issued by a doctor, the prescription must be stored immutably on the blockchain and attempts to modify it must fail.
**Validates: Requirements 4.3**

**Property 18: Prescription Data Completeness**
*For any* stored prescription, it must include the doctor's wallet address, patient's wallet address, medication details, dosage, and timestamp.
**Validates: Requirements 4.4**

**Property 19: Prescription-Record Linkage**
*For any* prescription created for a medical record, the blockchain must maintain a verifiable link between the prescription and the associated record.
**Validates: Requirements 4.5**

### Fraud Detection Properties

**Property 20: Fraud Analysis Execution**
*For any* new medical record or prescription submission, the AI fraud detector must analyze it and generate a fraud score.
**Validates: Requirements 5.1**

**Property 21: Anomaly Flagging**
*For any* record or prescription with a fraud score above the configured threshold, the platform must flag the item and create a notification.
**Validates: Requirements 5.2**

**Property 22: Fraud Alert Storage**
*For any* flagged record, a fraud alert must be stored on the blockchain containing the anomaly score and reasoning details.
**Validates: Requirements 5.4**

### Federated Learning Properties

**Property 23: Local Data Isolation**
*For any* hospital training session, the training process must access only that hospital's local patient data and must not access data from other hospitals.
**Validates: Requirements 6.1**

**Property 24: Privacy-Preserving Model Updates**
*For any* model update extracted after local training, the update must not contain raw patient records or identifiable patient information.
**Validates: Requirements 6.2, 6.6**

**Property 25: Encrypted Model Transmission**
*For any* model update transmitted to the federated aggregator, the transmission must use encryption (TLS).
**Validates: Requirements 6.3**

**Property 26: Model Aggregation**
*For any* set of model updates from multiple hospitals, the aggregator must combine them into a single global model.
**Validates: Requirements 6.4**

**Property 27: Global Model Distribution**
*For any* completed aggregation, the updated global model must be distributed to all participating hospitals.
**Validates: Requirements 6.5**

**Property 28: Local Model Update**
*For any* hospital receiving a global model, the local AI fraud detector must be updated to use the new model version.
**Validates: Requirements 6.7**

### Blockchain Integrity Properties

**Property 29: Transaction Chain Integrity**
*For any* transaction recorded on the blockchain, it must include a cryptographic hash that correctly links to the previous transaction, forming a valid chain.
**Validates: Requirements 7.2**

**Property 30: Complete Transaction History**
*For any* patient or auditor requesting transaction history, the platform must retrieve and return all historical transactions from the blockchain without omissions.
**Validates: Requirements 7.4**

### Security and Privacy Properties

**Property 31: File Encryption Round Trip**
*For any* medical record file, encrypting with the patient's public key and then decrypting with the patient's private key must produce the original file content.
**Validates: Requirements 8.1, 8.2**

**Property 32: TLS Encryption for Communications**
*For any* network communication between platform components, the connection must use TLS encryption.
**Validates: Requirements 8.3**

**Property 33: Private Key Protection**
*For any* network transmission, the payload must not contain private keys in plaintext.
**Validates: Requirements 8.4**

**Property 34: Decryption After Verification**
*For any* doctor accessing a medical record, file decryption must occur only after successful access token verification.
**Validates: Requirements 8.5**

**Property 35: Rate Limiting Enforcement**
*For any* authentication endpoint, when the number of requests from a single source exceeds the configured limit within the time window, subsequent requests must be blocked.
**Validates: Requirements 8.6**

**Property 36: Suspicious Activity Response**
*For any* detected suspicious activity, the platform must temporarily lock the affected account and send a notification to the user.
**Validates: Requirements 8.7**

### Interoperability Properties

**Property 37: FHIR Data Processing**
*For any* medical data in valid HL7 FHIR format, the platform must successfully import and process it.
**Validates: Requirements 9.1**

**Property 38: FHIR Validation**
*For any* medical data that does not conform to FHIR resource schemas, the platform must reject it with a validation error.
**Validates: Requirements 9.2**

**Property 39: API Authentication**
*For any* external system request without valid API credentials or access token permissions, the platform must reject the request.
**Validates: Requirements 9.4**

**Property 40: Multi-Format Export**
*For any* medical record, the platform must be able to export it in JSON, XML, and PDF formats, and each export must be valid according to the format specification.
**Validates: Requirements 9.5**

### Performance Properties

**Property 41: Cache Effectiveness**
*For any* repeated query for the same IPFS hash or blockchain record within the cache validity period, the second query must use cached data and not access the underlying storage.
**Validates: Requirements 10.3**

**Property 42: Asynchronous Fraud Detection**
*For any* medical record or prescription submission, the fraud detection analysis must execute asynchronously and not block the main request from completing.
**Validates: Requirements 10.6**

### User Interface Properties

**Property 43: Error Message Display**
*For any* failed user operation, the platform must display a clear error message describing the failure reason.
**Validates: Requirements 11.5**

## Error Handling

### Authentication Errors

**Invalid Signature:**
- Error Code: AUTH_001
- Trigger: Signature verification fails during login
- Response: Return 401 Unauthorized with message "Invalid signature"
- Logging: Log wallet address and timestamp of failed attempt

**Expired Session:**
- Error Code: AUTH_002
- Trigger: Session token has expired
- Response: Return 401 Unauthorized with message "Session expired, please login again"
- Action: Clear session from cache

**Rate Limit Exceeded:**
- Error Code: AUTH_003
- Trigger: Too many authentication attempts from same source
- Response: Return 429 Too Many Requests with retry-after header
- Action: Temporarily block source IP for configured duration

### Record Management Errors

**IPFS Upload Failure:**
- Error Code: RECORD_001
- Trigger: IPFS storage service unavailable or upload fails
- Response: Return 503 Service Unavailable with message "File storage temporarily unavailable"
- Recovery: Retry upload with exponential backoff (3 attempts)
- Fallback: Queue for later processing if all retries fail

**Unsupported File Format:**
- Error Code: RECORD_002
- Trigger: User uploads file with unsupported format
- Response: Return 400 Bad Request with message "File format not supported. Supported formats: PDF, DICOM, JPEG, PNG"
- Action: Reject upload without storing

**File Size Exceeded:**
- Error Code: RECORD_003
- Trigger: Uploaded file exceeds maximum size limit (100MB)
- Response: Return 413 Payload Too Large with message "File size exceeds maximum limit of 100MB"
- Action: Reject upload without storing

**Blockchain Transaction Failure:**
- Error Code: RECORD_004
- Trigger: Smart contract transaction fails or reverts
- Response: Return 500 Internal Server Error with message "Failed to record on blockchain"
- Recovery: Retry transaction with higher gas price
- Cleanup: Remove file from IPFS if blockchain recording fails after retries

### Access Control Errors

**Access Denied:**
- Error Code: ACCESS_001
- Trigger: Doctor attempts to access record without valid token
- Response: Return 403 Forbidden with message "Access denied. Patient authorization required"
- Logging: Log unauthorized access attempt with doctor and patient addresses

**Invalid Access Grant:**
- Error Code: ACCESS_002
- Trigger: Patient attempts to grant access to non-existent doctor or record
- Response: Return 404 Not Found with message "Doctor or record not found"
- Action: Reject grant request

**Revocation of Non-Existent Grant:**
- Error Code: ACCESS_003
- Trigger: Patient attempts to revoke access that was never granted
- Response: Return 404 Not Found with message "No active access grant found"
- Action: Return success (idempotent operation)

### Prescription Errors

**Unauthorized Prescription:**
- Error Code: PRESCRIPTION_001
- Trigger: Doctor attempts to issue prescription without access to patient records
- Response: Return 403 Forbidden with message "Cannot issue prescription without patient record access"
- Action: Reject prescription creation

**Invalid Prescription Data:**
- Error Code: PRESCRIPTION_002
- Trigger: Prescription missing required fields (medication, dosage, diagnosis)
- Response: Return 400 Bad Request with message "Missing required prescription fields"
- Action: Reject prescription creation

**Fraud Alert Threshold Exceeded:**
- Error Code: PRESCRIPTION_003
- Trigger: Prescription fraud score exceeds critical threshold
- Response: Return 202 Accepted with message "Prescription flagged for review"
- Action: Store prescription but mark as pending review, notify administrators

### Federated Learning Errors

**Model Training Failure:**
- Error Code: FL_001
- Trigger: Local model training fails due to insufficient data or computation error
- Response: Log error and skip this training round
- Recovery: Retry in next training round
- Notification: Alert hospital administrator

**Aggregation Failure:**
- Error Code: FL_002
- Trigger: Insufficient model updates received or aggregation computation fails
- Response: Abort current round and retain previous global model
- Recovery: Retry aggregation in next round
- Notification: Alert system administrator

**Model Distribution Failure:**
- Error Code: FL_003
- Trigger: Cannot distribute global model to one or more hospitals
- Response: Retry distribution with exponential backoff
- Fallback: Hospital continues using previous model version
- Notification: Alert affected hospitals

### Encryption Errors

**Decryption Failure:**
- Error Code: CRYPTO_001
- Trigger: Cannot decrypt file with provided key
- Response: Return 500 Internal Server Error with message "Failed to decrypt file"
- Logging: Log error without exposing key material
- Action: Check key management system integrity

**Key Not Found:**
- Error Code: CRYPTO_002
- Trigger: Encryption key not found in key management system
- Response: Return 500 Internal Server Error with message "Encryption key unavailable"
- Recovery: Attempt key recovery from backup
- Escalation: Alert security team if recovery fails

### Blockchain Errors

**Insufficient Gas:**
- Error Code: BLOCKCHAIN_001
- Trigger: Transaction fails due to insufficient gas
- Response: Return 500 Internal Server Error with message "Transaction failed. Please try again"
- Recovery: Retry with increased gas limit (1.5x previous)

**Network Congestion:**
- Error Code: BLOCKCHAIN_002
- Trigger: Transaction pending for extended period
- Response: Return 202 Accepted with message "Transaction pending. This may take a few minutes"
- Action: Provide transaction hash for user to track
- Monitoring: Alert if pending exceeds 10 minutes

**Smart Contract Revert:**
- Error Code: BLOCKCHAIN_003
- Trigger: Smart contract execution reverts with error
- Response: Return 400 Bad Request with revert reason from contract
- Action: Parse revert reason and provide user-friendly message

## Testing Strategy

### Dual Testing Approach

The platform requires both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of correct behavior
- Edge cases (empty inputs, boundary values, special characters)
- Error conditions and exception handling
- Integration points between components
- Specific fraud detection patterns (duplicate prescriptions, excessive dosages)

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Invariants that must be maintained across operations
- Round-trip properties (encryption/decryption, serialization)
- Access control enforcement across all scenarios

Both testing approaches are complementary and necessary. Unit tests catch concrete bugs and validate specific scenarios, while property tests verify general correctness across a wide input space.

### Property-Based Testing Configuration

**Framework Selection:**
- **Python (Backend)**: Use Hypothesis for property-based testing
- **JavaScript (Frontend)**: Use fast-check for property-based testing
- **Solidity (Smart Contracts)**: Use Foundry's property testing or Echidna

**Test Configuration:**
- Each property test must run minimum 100 iterations
- Use deterministic random seed for reproducibility
- Configure timeout of 60 seconds per property test
- Enable shrinking to find minimal failing examples

**Test Tagging:**
Each property-based test must include a comment tag referencing the design document:
```python
# Feature: healthcare-blockchain-platform, Property 1: Unique Identity Generation
@given(st.lists(st.text(), min_size=10, max_size=100))
def test_unique_identity_generation(user_data):
    # Test implementation
```

### Testing by Component

**Smart Contract Testing:**
- Unit tests for each contract function
- Property tests for access control invariants
- Property tests for immutability guarantees
- Gas optimization tests
- Reentrancy and security vulnerability tests

**Backend API Testing:**
- Unit tests for each API endpoint
- Property tests for authentication and authorization
- Property tests for data validation
- Integration tests for blockchain interactions
- Integration tests for IPFS operations
- Mock external dependencies (blockchain, IPFS) for isolated testing

**Frontend Testing:**
- Unit tests for React components
- Integration tests for user workflows
- Property tests for form validation
- E2E tests for critical paths (registration, record upload, access grant)
- MetaMask integration tests using test wallets

**AI/ML Testing:**
- Unit tests for fraud detection patterns
- Property tests for model input/output consistency
- Integration tests for federated learning workflow
- Validation tests for model performance metrics
- Privacy tests to ensure no data leakage in model updates

**IPFS Testing:**
- Unit tests for upload/download operations
- Property tests for content addressing (same content = same hash)
- Integration tests for encryption/decryption
- Availability tests for pinned content

### Test Data Generation

**For Property-Based Tests:**
- Generate random wallet addresses (valid Ethereum format)
- Generate random medical records with various formats
- Generate random prescription data with valid and invalid patterns
- Generate random access control scenarios
- Generate random model updates for federated learning

**For Unit Tests:**
- Use fixed test wallets with known private keys
- Use sample medical files (anonymized)
- Use predefined fraud patterns
- Use mock blockchain responses

### Continuous Integration

**CI Pipeline:**
1. Run linting and code formatting checks
2. Run unit tests for all components
3. Run property-based tests (with reduced iterations for speed)
4. Run integration tests against Ganache local blockchain
5. Run security vulnerability scans
6. Generate code coverage reports (target: >80%)
7. Build Docker containers
8. Deploy to staging environment for E2E tests

**Pre-Production Testing:**
- Full property-based test suite with 1000+ iterations
- Load testing with simulated concurrent users
- Security penetration testing
- Blockchain stress testing
- IPFS availability testing
- Federated learning simulation with multiple hospital nodes

### Test Environment Setup

**Local Development:**
- Ganache for local Ethereum blockchain
- Local IPFS node
- PostgreSQL in Docker
- Mock federated learning aggregator

**CI/CD Environment:**
- Ganache in Docker
- IPFS in Docker
- PostgreSQL in Docker
- Automated test data seeding

**Staging Environment:**
- Private Ethereum testnet (Goerli or Sepolia)
- IPFS cluster on AWS
- AWS RDS PostgreSQL
- Full federated learning setup with 3+ hospital nodes

### Security Testing

**Smart Contract Auditing:**
- Static analysis with Slither
- Formal verification of critical properties
- Manual security review
- Third-party audit before mainnet deployment

**Backend Security:**
- OWASP Top 10 vulnerability testing
- SQL injection testing
- Authentication bypass testing
- Rate limiting validation
- Encryption strength validation

**Privacy Testing:**
- Verify no PII in logs
- Verify no PII in model updates
- Verify proper key management
- Verify data isolation between hospitals

## Deployment Architecture

### AWS Infrastructure

**Frontend:**
- S3 bucket for static hosting
- CloudFront CDN for global distribution
- Route53 for DNS management
- SSL/TLS certificates via ACM

**Backend:**
- ECS Fargate for containerized Flask services
- Application Load Balancer for traffic distribution
- Auto Scaling Group (2-10 instances based on load)
- ElastiCache Redis for session management and caching

**Blockchain:**
- EC2 instances running Ethereum nodes (for private network)
- Or connection to Ethereum mainnet via Infura/Alchemy

**IPFS:**
- EC2 instances running IPFS nodes
- EBS volumes for storage
- S3 backup for pinned content

**Database:**
- RDS PostgreSQL (Multi-AZ for high availability)
- Automated backups with 7-day retention
- Read replicas for query performance

**AI/ML:**
- SageMaker for model training and inference
- S3 for model storage
- Lambda functions for federated learning orchestration

**Monitoring:**
- CloudWatch for logs and metrics
- CloudWatch Alarms for critical issues
- X-Ray for distributed tracing
- Custom dashboard for system health

### Security Considerations

**Network Security:**
- VPC with public and private subnets
- Security groups restricting access to necessary ports only
- NAT Gateway for outbound traffic from private subnets
- WAF for API protection against common attacks

**Data Security:**
- Encryption at rest for all storage (S3, EBS, RDS)
- Encryption in transit (TLS 1.3)
- KMS for key management
- Secrets Manager for API keys and credentials

**Access Control:**
- IAM roles with least privilege principle
- MFA for administrative access
- Audit logging with CloudTrail
- Regular security assessments

**Compliance:**
- HIPAA compliance for healthcare data
- GDPR compliance for EU users
- Regular compliance audits
- Data retention policies

### Disaster Recovery

**Backup Strategy:**
- Blockchain: Full node backup daily, incremental every 6 hours
- IPFS: Pinned content backed up to S3 daily
- Database: Automated RDS backups, point-in-time recovery
- Configuration: Infrastructure as Code in Git repository

**Recovery Procedures:**
- RTO (Recovery Time Objective): 4 hours
- RPO (Recovery Point Objective): 1 hour
- Documented runbooks for common failure scenarios
- Regular disaster recovery drills (quarterly)

### Monitoring and Alerting

**Key Metrics:**
- API response times (p50, p95, p99)
- Blockchain transaction success rate
- IPFS upload/download success rate
- Fraud detection processing time
- Active user sessions
- Error rates by endpoint

**Alerts:**
- Critical: Service down, database unavailable, blockchain node offline
- High: Error rate >5%, response time >3s, disk usage >80%
- Medium: Unusual traffic patterns, failed federated learning round
- Low: Cache hit rate degradation, minor configuration issues

**Dashboards:**
- System health overview
- User activity metrics
- Fraud detection statistics
- Federated learning progress
- Cost monitoring
