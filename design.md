# Design Document: JanSetu AI

## Overview

JanSetu AI is built on a modern, cloud-native architecture that combines web and mobile interfaces with advanced AI capabilities. The system uses a layered architecture pattern to ensure separation of concerns, scalability, and maintainability. The core innovation lies in the AI Engine, which processes civic issue reports through multiple machine learning models to verify authenticity, classify issues, detect duplicates, predict severity, and validate resolutions.

The platform emphasizes transparency through a public dashboard, accountability through AI-validated resolution tracking, and efficiency through automated routing to municipal authorities. The design prioritizes accessibility, security, and real-world impact.

## System Architecture Overview

The system follows a layered architecture with clear separation between presentation, business logic, AI processing, and data layers:

```
┌─────────────────────────────────────────────────────────────┐
│                    User Layer                                │
│  (Web App, Mobile Apps, Public Dashboard)                   │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                    API Gateway Layer                         │
│  (Authentication, Rate Limiting, Request Routing)            │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                  Application Services Layer                  │
│  (Issue Management, User Management, Notification Service)   │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                      AI Engine Layer                         │
│  (Image Verification, Classification, Duplicate Detection,   │
│   Severity Prediction, Resolution Validation)                │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                      Data Layer                              │
│  (PostgreSQL, MongoDB, Redis, S3)                           │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                  External Integrations                       │
│  (Government APIs, SMS Gateway, Email Service, Social Media) │
└─────────────────────────────────────────────────────────────┘
```


## Component Breakdown

### 1. User Layer

**Web Application**
- React-based responsive web interface
- Progressive Web App (PWA) capabilities for offline support
- Accessible UI following WCAG 2.1 Level AA standards
- Multi-language support (i18n) for Hindi, English, and regional languages
- Real-time map visualization using Leaflet.js or Mapbox

**Mobile Applications**
- Native Android app (Kotlin) and iOS app (Swift)
- Camera integration with automatic GPS tagging
- Offline report drafting with background sync
- Push notification support
- Low-bandwidth mode with image compression

**Public Dashboard**
- Real-time issue map with color-coded status markers
- Filtering by issue type, status, date range, and severity
- Issue detail view with photo gallery and timeline
- Social sharing capabilities
- Community engagement features (upvoting, commenting)

### 2. API Gateway Layer

**Technology:** Kong or AWS API Gateway

**Responsibilities:**
- Request authentication and authorization
- Rate limiting (100 requests/minute per user)
- Request/response transformation
- API versioning
- CORS handling
- Request logging and monitoring

### 3. Application Services Layer

**Issue Management Service**
- Issue report creation and validation
- Status tracking and updates
- Duplicate linking and cluster management
- Resolution workflow orchestration
- Search and filtering capabilities

**User Management Service**
- User registration with OTP verification
- Authentication (JWT-based)
- Role-based access control (RBAC)
- Profile management
- Reputation scoring

**Notification Service**
- Multi-channel notification delivery (Email, SMS, Push, In-app)
- Template management
- Delivery tracking and retry logic
- Notification preferences management

**Analytics Service**
- Real-time metrics calculation
- Trend analysis and hotspot detection
- Report generation (daily, weekly, monthly)
- Dashboard data aggregation

**Government Integration Service**
- Authority identification based on geo-location
- Parallel notification dispatch (Email, SMS, API webhook)
- Status update reception from government systems
- API key management for external systems


## AI Engine Layer

The AI Engine is the core differentiator of JanSetu AI, providing intelligent automation that goes beyond simple rule-based systems. Each AI module uses deep learning models trained on relevant datasets.

### Why AI is Necessary

**Problem:** Manual processing of civic complaints is slow, error-prone, and resource-intensive. Without AI:
- Fake/manipulated images waste municipal resources
- Misclassified issues reach wrong departments, causing delays
- Duplicate reports create redundant work
- Severity assessment is subjective and inconsistent
- Resolution verification relies on trust without evidence

**Solution:** AI provides:
- Automated authenticity verification using forensic analysis
- Consistent, accurate classification across thousands of reports
- Intelligent duplicate detection using visual and spatial similarity
- Data-driven severity prediction based on historical patterns
- Objective resolution validation through image comparison

### AI Module 1: Image Authenticity Verification

**Purpose:** Detect digitally manipulated or fake images to prevent misuse

**Technology:** 
- Convolutional Neural Network (CNN) trained on forensic datasets
- Error Level Analysis (ELA) for compression artifact detection
- Metadata validation for EXIF consistency

**Model Architecture:**
- Base: EfficientNet-B3 or ResNet-50
- Input: RGB image (224x224)
- Output: Authenticity score (0-1) and manipulation probability

**Training Data:**
- Authentic civic issue images (collected dataset)
- Manipulated images from forensic datasets (CASIA, Columbia)
- Augmented data with common manipulation techniques

**Inference Process:**
1. Extract EXIF metadata and validate GPS coordinates
2. Analyze image for compression inconsistencies
3. Run CNN model to detect manipulation artifacts
4. Calculate confidence score
5. Flag if confidence < 0.7

**Performance Metrics:**
- Target Accuracy: >90%
- False Positive Rate: <5%
- Inference Time: <2 seconds per image

### AI Module 2: Issue Classification

**Purpose:** Automatically categorize issues into predefined types

**Technology:**
- Multi-label image classification using CNN
- Transfer learning from ImageNet pre-trained models
- Text classification for user descriptions (optional)

**Model Architecture:**
- Base: MobileNetV3 (optimized for mobile deployment)
- Input: RGB image (224x224)
- Output: Probability distribution over 6 categories
  - Waste accumulation
  - Water logging
  - Blocked drainage
  - Broken roads
  - Street lighting
  - Other

**Training Data:**
- Labeled civic issue images (minimum 5,000 per category)
- Data augmentation (rotation, brightness, crop)
- Balanced dataset with oversampling of minority classes

**Inference Process:**
1. Preprocess image (resize, normalize)
2. Run classification model
3. Get probability distribution
4. If max probability > 0.85: auto-assign category
5. If 0.6 < max probability < 0.85: suggest to user
6. If max probability < 0.6: request manual selection

**Performance Metrics:**
- Target Accuracy: >85%
- Per-category F1 Score: >0.80
- Inference Time: <1 second per image


### AI Module 3: Duplicate Detection and Clustering

**Purpose:** Identify similar reports referring to the same issue to avoid redundant processing

**Technology:**
- Perceptual hashing for fast image similarity
- Siamese Neural Network for deep similarity learning
- Geospatial clustering using DBSCAN algorithm

**Model Architecture:**
- Siamese Network with shared CNN encoder (ResNet-18)
- Contrastive loss function
- Embedding dimension: 128
- Distance metric: Cosine similarity

**Algorithm:**
1. **Image Similarity:**
   - Generate perceptual hash (pHash) for quick filtering
   - For candidates with similar hash, compute deep embeddings
   - Calculate cosine similarity between embeddings
   - Threshold: similarity > 0.80

2. **Geospatial Proximity:**
   - Calculate Haversine distance between GPS coordinates
   - Threshold: distance < 50 meters

3. **Clustering:**
   - If both conditions met: link to existing cluster
   - Use DBSCAN to group nearby similar reports
   - Update cluster metadata (count, severity)

**Training Data:**
- Pairs of duplicate civic issue images (positive pairs)
- Pairs of different issues (negative pairs)
- Augmented data with varying angles and lighting

**Performance Metrics:**
- Precision: >90% (minimize false duplicates)
- Recall: >80% (catch most duplicates)
- Inference Time: <3 seconds per comparison

### AI Module 4: Severity Prediction

**Purpose:** Predict issue priority to help authorities allocate resources effectively

**Technology:**
- Gradient Boosting Machine (XGBoost or LightGBM)
- Multi-modal input (image features + metadata)
- Regression model with 5-class output (severity 1-5)

**Features:**
- Visual features from CNN (extracted from classification model)
- Issue type (categorical)
- Geospatial features (location, neighborhood demographics)
- Temporal features (time of day, day of week, season)
- Historical features (past issues in area, average resolution time)
- Cluster size (number of duplicate reports)

**Model Architecture:**
- Input: 256-dimensional feature vector
- Algorithm: LightGBM with 100 trees
- Output: Severity score (1-5)

**Training Data:**
- Historical civic issues with ground-truth severity labels
- Labels derived from resolution time and authority priority
- Minimum 10,000 labeled examples

**Inference Process:**
1. Extract visual features from classification model
2. Gather metadata and historical features
3. Run severity prediction model
4. Assign priority level (1-2: Low, 3: Medium, 4-5: High)
5. Recalculate if cluster size increases

**Performance Metrics:**
- Mean Absolute Error: <0.5
- Accuracy (±1 severity level): >85%
- Inference Time: <500ms

### AI Module 5: Resolution Validation

**Purpose:** Verify that reported issues are actually resolved by comparing before/after images

**Technology:**
- Siamese Network for image comparison
- Object detection to focus on problem areas
- Change detection algorithms

**Model Architecture:**
- Siamese CNN with shared weights
- Base: ResNet-34
- Output: Similarity score (0-1)

**Algorithm:**
1. **Image Alignment:**
   - Use GPS coordinates to verify same location
   - Apply homography transformation if needed
   - Crop to region of interest

2. **Change Detection:**
   - Extract features from both images
   - Calculate similarity score
   - Detect specific changes in problem area

3. **Decision Logic:**
   - Similarity < 0.30: Resolved (significant change)
   - Similarity > 0.70: Not resolved (minimal change)
   - 0.30 ≤ Similarity ≤ 0.70: Ambiguous (request community vote)

**Training Data:**
- Paired before/after images of resolved issues
- Paired images of unresolved issues
- Augmented data with lighting and weather variations

**Performance Metrics:**
- Accuracy: >85%
- False Acceptance Rate: <10%
- Inference Time: <2 seconds per comparison


## Data Layer

### Database Schema Overview

**PostgreSQL (Relational Data)**

**Users Table**
```
users
- id (UUID, PK)
- mobile_number (VARCHAR, UNIQUE)
- email (VARCHAR)
- password_hash (VARCHAR)
- role (ENUM: citizen, authority, admin)
- language_preference (VARCHAR)
- reputation_score (INTEGER)
- created_at (TIMESTAMP)
- updated_at (TIMESTAMP)
```

**Issue Reports Table**
```
issue_reports
- id (UUID, PK)
- tracking_id (VARCHAR, UNIQUE)
- user_id (UUID, FK -> users.id)
- issue_type (ENUM)
- description (TEXT)
- latitude (DECIMAL)
- longitude (DECIMAL)
- address (TEXT)
- severity_score (INTEGER)
- status (ENUM: pending, in_progress, resolved, verified_resolved)
- cluster_id (UUID, FK -> clusters.id, NULLABLE)
- authenticity_score (DECIMAL)
- classification_confidence (DECIMAL)
- created_at (TIMESTAMP)
- updated_at (TIMESTAMP)
- resolved_at (TIMESTAMP, NULLABLE)
```

**Images Table**
```
images
- id (UUID, PK)
- issue_report_id (UUID, FK -> issue_reports.id)
- image_type (ENUM: before, after, supporting)
- storage_url (VARCHAR)
- thumbnail_url (VARCHAR)
- exif_data (JSONB)
- ai_features (VECTOR)
- perceptual_hash (VARCHAR)
- uploaded_at (TIMESTAMP)
```

**Clusters Table**
```
clusters
- id (UUID, PK)
- primary_report_id (UUID, FK -> issue_reports.id)
- report_count (INTEGER)
- centroid_latitude (DECIMAL)
- centroid_longitude (DECIMAL)
- created_at (TIMESTAMP)
- updated_at (TIMESTAMP)
```

**Authorities Table**
```
authorities
- id (UUID, PK)
- name (VARCHAR)
- department (VARCHAR)
- jurisdiction_polygon (GEOGRAPHY)
- contact_email (VARCHAR)
- contact_phone (VARCHAR)
- api_key (VARCHAR)
- webhook_url (VARCHAR)
- created_at (TIMESTAMP)
```

**Notifications Table**
```
notifications
- id (UUID, PK)
- user_id (UUID, FK -> users.id)
- issue_report_id (UUID, FK -> issue_reports.id)
- type (ENUM: email, sms, push, in_app)
- status (ENUM: pending, sent, failed)
- content (TEXT)
- sent_at (TIMESTAMP)
- retry_count (INTEGER)
```

**MongoDB (Unstructured Data)**

**AI Model Metadata Collection**
```
{
  model_name: String,
  version: String,
  accuracy_metrics: Object,
  training_date: Date,
  deployment_date: Date,
  hyperparameters: Object
}
```

**Audit Logs Collection**
```
{
  user_id: String,
  action: String,
  resource_type: String,
  resource_id: String,
  ip_address: String,
  timestamp: Date,
  metadata: Object
}
```

**Redis (Caching and Real-time Data)**
- Session storage
- API rate limiting counters
- Real-time dashboard metrics
- Job queue for async processing

**S3 (Object Storage)**
- Original images
- Processed images
- Thumbnails
- AI model artifacts
- Backup data


## API Design Overview

### Core Endpoints

**Authentication**
```
POST /api/v1/auth/register
POST /api/v1/auth/login
POST /api/v1/auth/verify-otp
POST /api/v1/auth/refresh-token
POST /api/v1/auth/logout
```

**Issue Management**
```
POST   /api/v1/issues                    # Create new issue report
GET    /api/v1/issues                    # List issues (with filters)
GET    /api/v1/issues/{id}               # Get issue details
PATCH  /api/v1/issues/{id}/status        # Update issue status
POST   /api/v1/issues/{id}/upvote        # Upvote an issue
POST   /api/v1/issues/{id}/validate      # Submit after-photo for validation
GET    /api/v1/issues/{id}/timeline      # Get issue history
```

**Image Upload**
```
POST   /api/v1/images/upload             # Upload image with metadata
GET    /api/v1/images/{id}               # Get image details
```

**Public Dashboard**
```
GET    /api/v1/public/issues             # Get public issues for map
GET    /api/v1/public/statistics         # Get aggregate statistics
GET    /api/v1/public/heatmap            # Get issue density heatmap data
```

**Government Integration**
```
GET    /api/v1/government/issues         # Get issues for authority (authenticated)
PATCH  /api/v1/government/issues/{id}    # Update issue status (authenticated)
POST   /api/v1/government/webhook        # Receive status updates
```

**Analytics**
```
GET    /api/v1/analytics/trends          # Get trend data
GET    /api/v1/analytics/hotspots        # Get hotspot locations
GET    /api/v1/analytics/performance     # Get resolution performance metrics
```

**User Management**
```
GET    /api/v1/users/profile             # Get user profile
PATCH  /api/v1/users/profile             # Update user profile
GET    /api/v1/users/reports             # Get user's reports
GET    /api/v1/users/notifications       # Get user notifications
```

### API Request/Response Examples

**Create Issue Report**
```json
POST /api/v1/issues
Content-Type: multipart/form-data

{
  "description": "Large pothole on main road",
  "latitude": 28.6139,
  "longitude": 77.2090,
  "images": [<file1>, <file2>]
}

Response (202 Accepted):
{
  "tracking_id": "JS-2024-001234",
  "status": "processing",
  "message": "Report submitted successfully. AI processing in progress."
}
```

**Get Issue Details**
```json
GET /api/v1/issues/550e8400-e29b-41d4-a716-446655440000

Response (200 OK):
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "tracking_id": "JS-2024-001234",
  "issue_type": "broken_roads",
  "description": "Large pothole on main road",
  "location": {
    "latitude": 28.6139,
    "longitude": 77.2090,
    "address": "Connaught Place, New Delhi"
  },
  "severity": 4,
  "status": "in_progress",
  "cluster_count": 3,
  "upvotes": 47,
  "images": [...],
  "created_at": "2024-02-15T10:30:00Z",
  "updated_at": "2024-02-16T14:20:00Z"
}
```


## Workflow Sequence

### Complete Issue Lifecycle

```mermaid
sequenceDiagram
    participant C as Citizen
    participant M as Mobile App
    participant API as API Gateway
    participant IS as Issue Service
    participant AI as AI Engine
    participant DB as Database
    participant GI as Gov Integration
    participant GA as Gov Authority
    participant PD as Public Dashboard
    participant NS as Notification Service

    C->>M: Capture photo with GPS
    M->>API: POST /api/v1/issues (image + metadata)
    API->>IS: Create issue report
    IS->>DB: Store initial report
    IS->>AI: Process image
    
    Note over AI: AI Processing Pipeline
    AI->>AI: 1. Verify authenticity
    AI->>AI: 2. Classify issue type
    AI->>AI: 3. Check for duplicates
    AI->>AI: 4. Predict severity
    
    AI->>IS: Return AI results
    IS->>DB: Update report with AI data
    
    alt Report is duplicate
        IS->>DB: Link to existing cluster
        IS->>NS: Notify citizen (duplicate)
    else Report is new
        IS->>GI: Identify authority
        GI->>GA: Send notification (Email + SMS + Webhook)
        GI->>DB: Log notification
    end
    
    IS->>PD: Update real-time map
    IS->>NS: Notify citizen (confirmation)
    NS->>C: Send tracking ID
    
    Note over GA: Authority processes issue
    GA->>API: PATCH /api/v1/government/issues/{id}
    API->>IS: Update status to "in_progress"
    IS->>DB: Update status
    IS->>PD: Update map marker (yellow)
    IS->>NS: Notify citizen (status update)
    
    Note over GA: Authority completes work
    GA->>API: PATCH status to "resolved"
    API->>IS: Update status
    IS->>NS: Request validation from citizen
    NS->>C: Request after-photo
    
    C->>M: Submit after-photo
    M->>API: POST /api/v1/issues/{id}/validate
    API->>IS: Receive after-photo
    IS->>AI: Compare before/after images
    
    alt AI confirms resolution
        AI->>IS: Similarity < 0.30 (resolved)
        IS->>DB: Update to "verified_resolved"
        IS->>PD: Update map marker (green)
        IS->>NS: Notify citizen (verified)
    else AI rejects resolution
        AI->>IS: Similarity > 0.70 (not resolved)
        IS->>DB: Revert to "in_progress"
        IS->>GI: Notify authority (rejected)
        IS->>NS: Notify citizen (not resolved)
    else AI uncertain
        AI->>IS: 0.30 ≤ Similarity ≤ 0.70
        IS->>PD: Request community vote
        IS->>NS: Notify nearby citizens
    end
```

### Parallel Government Notification Flow

**How it Works:**

When an issue passes AI processing, the Government Integration Service executes three notification channels simultaneously:

1. **Email Notification**
   - Sends detailed report with attachments to authority's registered email
   - Includes tracking ID, location map, photos, severity, and citizen contact
   - Uses transactional email service (SendGrid/AWS SES)

2. **SMS Notification**
   - Sends concise alert with tracking ID and location to authority's mobile
   - Format: "New civic issue JS-2024-001234: Broken road at [location]. Severity: High. View: [short_link]"
   - Uses SMS gateway (Twilio/AWS SNS)

3. **API Webhook**
   - POSTs JSON payload to authority's registered webhook URL
   - Enables direct integration with authority's existing systems
   - Includes full issue data for automated workflow integration

**Retry Logic:**
- Each channel retries independently up to 3 times
- Exponential backoff: 1s, 5s, 15s
- If all channels fail, alert system administrators
- Mark issue for manual review

**Why Parallel Notification:**
- **Redundancy:** Ensures delivery even if one channel fails
- **Speed:** Authorities receive alerts through their preferred channel immediately
- **Integration:** API webhook enables seamless workflow integration
- **Accountability:** Multiple channels create audit trail


## Security Design

### Authentication and Authorization

**Authentication Mechanisms:**
1. **Mobile Number + OTP**
   - Primary authentication for citizens
   - OTP valid for 10 minutes
   - Rate limited to 3 attempts per hour

2. **OAuth 2.0**
   - Support for Google, Facebook login
   - Reduces friction for user onboarding

3. **JWT Tokens**
   - Access token (15 minutes expiry)
   - Refresh token (7 days expiry)
   - Stored securely in httpOnly cookies

4. **API Keys**
   - For government system integration
   - Rotated every 90 days
   - Scoped to specific authorities

**Role-Based Access Control (RBAC):**

```
Citizen Role:
- Create issue reports
- View own reports
- View public dashboard
- Upvote issues
- Submit validation photos

Municipal Authority Role:
- View issues in jurisdiction
- Update issue status
- Access analytics for jurisdiction
- Download reports

System Administrator Role:
- Full system access
- User management
- AI model management
- System configuration
- Audit log access
```

### Data Protection

**Encryption:**
- **At Rest:** AES-256 encryption for all PII in database
- **In Transit:** TLS 1.3 for all API communications
- **Backups:** Encrypted backups with separate key management

**Data Anonymization:**
- Citizen names and contact info hidden on public dashboard
- Only tracking ID and location visible publicly
- Authorities see full details for assigned issues

**Privacy Compliance:**
- GDPR-compliant data handling
- Right to deletion (30-day processing)
- Data retention policy (5 years for resolved issues)
- Consent management for data sharing

### Misuse Prevention

**How Fake Reporting is Prevented:**

1. **AI Image Verification**
   - Detects digitally manipulated images
   - Validates EXIF metadata consistency
   - Flags suspicious patterns

2. **Rate Limiting**
   - Maximum 10 reports per citizen per 24 hours
   - Stricter limits for new accounts (3 reports/day for first week)

3. **Reputation System**
   - Citizens earn reputation through validated reports
   - Low reputation accounts face additional verification
   - Repeated fake reports lead to suspension

4. **CAPTCHA Verification**
   - Required for web submissions
   - Prevents automated bot submissions

5. **Geolocation Validation**
   - GPS coordinates must match image EXIF data
   - Distance from citizen's location validated
   - Unusual patterns flagged for review

6. **Community Moderation**
   - Citizens can flag suspicious reports
   - Multiple flags trigger manual review
   - Authorities can mark reports as invalid

7. **Pattern Detection**
   - ML model detects coordinated fake reporting
   - Identifies accounts with similar behavior patterns
   - Alerts administrators for investigation

**Transparency Maintenance:**

1. **Public Audit Trail**
   - All status changes visible on public dashboard
   - Timestamp for each action
   - Authority responsible for update shown

2. **Open Data**
   - Anonymized issue data available for download
   - API access for researchers and journalists
   - Monthly transparency reports

3. **Citizen Feedback**
   - Citizens can dispute status updates
   - Resolution validation prevents false closures
   - Community voting for ambiguous cases

4. **Performance Metrics**
   - Average resolution time by department
   - Issue resolution rate published
   - Authority performance rankings


## Deployment Architecture

### Cloud Infrastructure

**Platform:** AWS (Amazon Web Services)

**Architecture Pattern:** Microservices with containerization

```
┌─────────────────────────────────────────────────────────────┐
│                    CloudFront (CDN)                          │
│              (Static assets, image delivery)                 │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                  Application Load Balancer                   │
│              (SSL termination, routing)                      │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                    ECS Fargate Cluster                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ API Service  │  │ AI Service   │  │ Notification │     │
│  │  Container   │  │  Container   │  │   Service    │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ Issue Mgmt   │  │ Analytics    │  │ Gov Integ    │     │
│  │  Container   │  │  Container   │  │  Container   │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                      Data Layer                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ RDS          │  │ DocumentDB   │  │ ElastiCache  │     │
│  │ (PostgreSQL) │  │ (MongoDB)    │  │ (Redis)      │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│  ┌──────────────┐  ┌──────────────┐                        │
│  │ S3           │  │ SageMaker    │                        │
│  │ (Images)     │  │ (AI Models)  │                        │
│  └──────────────┘  └──────────────┘                        │
└─────────────────────────────────────────────────────────────┘
```

### Container Configuration

**API Service Container**
- Base Image: Node.js 18 Alpine
- CPU: 1 vCPU
- Memory: 2 GB
- Auto-scaling: 2-10 instances based on CPU/memory

**AI Service Container**
- Base Image: Python 3.10 with CUDA support
- CPU: 2 vCPU
- Memory: 8 GB
- GPU: Optional (for faster inference)
- Auto-scaling: 2-5 instances based on queue depth

**Other Service Containers**
- Base Images: Node.js or Python as needed
- CPU: 0.5-1 vCPU
- Memory: 1-2 GB
- Auto-scaling: 2-5 instances

### CI/CD Pipeline

**Tools:** GitHub Actions + AWS CodePipeline

**Pipeline Stages:**

1. **Source**
   - Trigger on push to main branch
   - Pull code from GitHub repository

2. **Build**
   - Run unit tests
   - Run integration tests
   - Build Docker images
   - Push images to ECR (Elastic Container Registry)

3. **Deploy to Staging**
   - Deploy containers to staging ECS cluster
   - Run smoke tests
   - Run AI model validation tests

4. **Manual Approval**
   - Notify team for review
   - Require approval for production deployment

5. **Deploy to Production**
   - Blue-green deployment strategy
   - Deploy to production ECS cluster
   - Monitor metrics for 15 minutes
   - Automatic rollback on errors

6. **Post-Deployment**
   - Run health checks
   - Update monitoring dashboards
   - Send deployment notification

### Monitoring and Observability

**Tools:**
- CloudWatch for logs and metrics
- X-Ray for distributed tracing
- Prometheus + Grafana for custom metrics
- Sentry for error tracking

**Key Metrics:**
- API response time (p50, p95, p99)
- AI inference latency
- Error rates by endpoint
- Database query performance
- Queue depth for async jobs
- User activity metrics

**Alerts:**
- API error rate > 5%
- AI inference time > 10 seconds
- Database connection pool exhaustion
- Disk space > 80%
- Failed government notifications


## Scalability and Performance

### Horizontal Scaling Strategy

**Application Layer:**
- Stateless microservices enable easy horizontal scaling
- Auto-scaling based on CPU, memory, and request queue depth
- Load balancer distributes traffic across instances

**AI Processing:**
- Asynchronous processing using SQS queues
- Multiple AI worker instances process jobs in parallel
- GPU instances for compute-intensive models (optional)

**Database Layer:**
- Read replicas for PostgreSQL (up to 5 replicas)
- Sharding strategy for high-volume tables
- Connection pooling to optimize database connections

**Caching Strategy:**
- Redis for frequently accessed data (user sessions, dashboard metrics)
- CloudFront CDN for static assets and images
- API response caching for public endpoints (5-minute TTL)

### Performance Optimization

**Image Processing:**
- Compress images on upload (JPEG quality 85%)
- Generate thumbnails asynchronously
- Lazy loading for image galleries
- Progressive image loading

**Database Optimization:**
- Indexes on frequently queried columns (location, status, created_at)
- Materialized views for analytics queries
- Partitioning for large tables (by date)
- Query optimization and EXPLAIN analysis

**API Optimization:**
- Pagination for list endpoints (default 20 items)
- Field filtering to reduce payload size
- GraphQL for flexible data fetching (future enhancement)
- Response compression (gzip)

**Frontend Optimization:**
- Code splitting and lazy loading
- Service worker for offline support
- Optimistic UI updates
- Debouncing for search and filters

### Load Testing Targets

- 10,000 concurrent users
- 1,000 issue reports per hour
- 5,000 API requests per minute
- 95th percentile response time < 500ms
- 99th percentile response time < 2 seconds


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Image Authenticity Verification Consistency

*For any* uploaded image, if the AI_Engine assigns an authenticity score, then re-processing the same image should produce a score within ±5% of the original score.

**Validates: Requirements 2.1, 2.5**

### Property 2: Issue Classification Determinism

*For any* authentic image, if the AI_Engine classifies it with confidence > 85%, then re-classifying the same image should produce the same category.

**Validates: Requirements 3.1, 3.2**

### Property 3: Duplicate Detection Symmetry

*For any* two issue reports A and B, if the AI_Engine identifies A as a duplicate of B, then processing B against A should also identify them as duplicates.

**Validates: Requirements 4.1, 4.2**

### Property 4: Geospatial Clustering Consistency

*For any* set of issue reports within 50 meters of each other with >80% image similarity, they should all be assigned to the same cluster.

**Validates: Requirements 4.3, 4.4**

### Property 5: Severity Score Monotonicity

*For any* issue cluster, when the cluster count increases (more duplicate reports added), the severity score should either increase or remain the same, never decrease.

**Validates: Requirements 5.5**

### Property 6: Parallel Notification Delivery

*For any* verified issue report, the Government Integration Service should attempt delivery through all three channels (email, SMS, webhook) within 30 seconds of AI processing completion.

**Validates: Requirements 6.1, 6.2, 6.3**

### Property 7: Public Dashboard Real-time Consistency

*For any* issue status update, the Public_Dashboard should reflect the new status within 5 seconds of the database update.

**Validates: Requirements 7.5**

### Property 8: Resolution Validation Rejection Correctness

*For any* before-after image pair with similarity > 70%, the AI_Engine should reject the resolution and the issue status should revert to "in_progress".

**Validates: Requirements 8.4**

### Property 9: Authentication Token Expiry

*For any* JWT access token, attempting to use it after 15 minutes from issuance should result in authentication failure.

**Validates: Requirements 9.2**

### Property 10: Role-Based Access Enforcement

*For any* Municipal_Authority user, attempting to access issues outside their jurisdiction should result in authorization failure.

**Validates: Requirements 9.4**

### Property 11: Multi-language Content Preservation

*For any* issue report created in a specific language, retrieving that report should return content in the same language without translation or corruption.

**Validates: Requirements 10.2**

### Property 12: Data Encryption Round-trip

*For any* personally identifiable information stored in the database, encrypting and then decrypting should produce the original value.

**Validates: Requirements 11.1**

### Property 13: Rate Limiting Enforcement

*For any* citizen account, attempting to submit more than 10 reports within 24 hours should result in the 11th request being rejected with a rate limit error.

**Validates: Requirements 17.1**

### Property 14: Notification Delivery Idempotency

*For any* issue status change, if the notification service is triggered multiple times for the same change, only one notification should be delivered to the citizen.

**Validates: Requirements 18.1, 18.2**

### Property 15: Upvote Severity Escalation

*For any* issue report, when the upvote count exceeds 50, the severity score should be recalculated and should be greater than or equal to the original severity score.

**Validates: Requirements 19.2**

### Property 16: AI Model Accuracy Tracking

*For any* AI classification correction made by authorities, the correction should be stored and the model accuracy metric should be updated to reflect the new data point.

**Validates: Requirements 20.2, 20.4**

### Property 17: Duplicate Report Notification

*For any* issue report identified as a duplicate, the submitting citizen should receive a notification containing the tracking ID of the original report.

**Validates: Requirements 4.5**

### Property 18: GPS Coordinate Validation

*For any* uploaded image, if GPS coordinates are missing from EXIF metadata, the report submission should fail with a clear error message prompting location services enablement.

**Validates: Requirements 1.4**

### Property 19: Tracking ID Uniqueness

*For any* two distinct issue reports, they should have different tracking IDs.

**Validates: Requirements 1.5**

### Property 20: Resolution Validation Community Vote Trigger

*For any* before-after image comparison with similarity between 30% and 70%, the system should initiate a community voting process rather than making an automatic decision.

**Validates: Requirements 8.5**


## Error Handling

### Error Categories and Handling Strategies

**1. User Input Errors (4xx)**
- Invalid image format → Return 400 with supported formats
- Missing GPS coordinates → Return 400 with instructions
- Rate limit exceeded → Return 429 with retry-after header
- Unauthorized access → Return 401 with authentication instructions
- Forbidden resource → Return 403 with permission details

**2. AI Processing Errors**
- Model inference timeout → Retry with fallback model
- Low confidence classification → Request manual input
- Image authenticity check failure → Flag for manual review
- Duplicate detection failure → Process as new report

**3. External Service Errors**
- Government API unavailable → Queue for retry, notify admin
- SMS gateway failure → Retry with exponential backoff
- Email service failure → Retry with exponential backoff
- Social media API error → Log and continue (non-critical)

**4. Database Errors**
- Connection timeout → Retry with circuit breaker pattern
- Deadlock → Retry transaction up to 3 times
- Constraint violation → Return 409 with conflict details
- Query timeout → Optimize query or return partial results

**5. System Errors (5xx)**
- Unhandled exceptions → Log, alert, return 500
- Out of memory → Scale up, restart container
- Disk full → Alert admin, cleanup old data
- Network partition → Activate failover

### Circuit Breaker Pattern

Implemented for external service calls:
- Open circuit after 5 consecutive failures
- Half-open after 30 seconds
- Close circuit after 3 successful calls
- Fallback: Queue requests for later processing

### Graceful Degradation

**When AI services are unavailable:**
- Accept reports without AI processing
- Queue for processing when service recovers
- Allow manual classification by authorities
- Display notice on dashboard

**When database is slow:**
- Serve cached data for public dashboard
- Queue write operations
- Return partial results with warning

**When notification services fail:**
- Store notifications in dead letter queue
- Retry during off-peak hours
- Provide manual notification option for admins


## Testing Strategy

### Dual Testing Approach

The system will be validated through both unit testing and property-based testing. These approaches are complementary:

- **Unit tests** verify specific examples, edge cases, and error conditions
- **Property tests** verify universal properties across all inputs
- Together they provide comprehensive coverage: unit tests catch concrete bugs, property tests verify general correctness

### Unit Testing

**Framework:** Jest (JavaScript/TypeScript), Pytest (Python)

**Coverage Targets:**
- Code coverage: >80%
- Critical paths: 100%

**Test Categories:**

1. **API Endpoint Tests**
   - Valid request handling
   - Invalid input rejection
   - Authentication/authorization
   - Error responses

2. **Business Logic Tests**
   - Issue creation workflow
   - Status transitions
   - Notification triggering
   - Analytics calculations

3. **Integration Tests**
   - Database operations
   - External API calls (mocked)
   - Message queue processing
   - Cache operations

4. **AI Model Tests**
   - Model loading and initialization
   - Inference on sample images
   - Error handling for invalid inputs
   - Performance benchmarks

5. **Security Tests**
   - SQL injection prevention
   - XSS prevention
   - CSRF protection
   - Rate limiting

### Property-Based Testing

**Framework:** fast-check (JavaScript/TypeScript), Hypothesis (Python)

**Configuration:**
- Minimum 100 iterations per property test
- Each test references its design document property
- Tag format: **Feature: jansetu-ai, Property {number}: {property_text}**

**Property Test Implementation:**

Each correctness property from the design document will be implemented as a property-based test:

1. **Property 1: Image Authenticity Verification Consistency**
   - Generate random valid images
   - Process twice and compare scores
   - Assert difference ≤ 5%

2. **Property 2: Issue Classification Determinism**
   - Generate images with high-confidence classifications
   - Classify multiple times
   - Assert same category returned

3. **Property 3: Duplicate Detection Symmetry**
   - Generate pairs of similar reports
   - Test A→B and B→A duplicate detection
   - Assert symmetry holds

4. **Property 6: Parallel Notification Delivery**
   - Generate random verified reports
   - Trigger notification service
   - Assert all three channels attempted within 30s

5. **Property 9: Authentication Token Expiry**
   - Generate tokens with various timestamps
   - Test authentication after 15+ minutes
   - Assert all expired tokens rejected

6. **Property 13: Rate Limiting Enforcement**
   - Generate sequences of >10 reports in 24h
   - Submit all reports
   - Assert 11th request rejected

7. **Property 19: Tracking ID Uniqueness**
   - Generate large number of reports
   - Collect all tracking IDs
   - Assert no duplicates exist

### End-to-End Testing

**Framework:** Playwright or Cypress

**Test Scenarios:**
1. Complete issue reporting flow (citizen perspective)
2. Issue resolution workflow (authority perspective)
3. Public dashboard browsing
4. Mobile app functionality
5. Accessibility compliance (WCAG 2.1 AA)

### Performance Testing

**Tools:** Apache JMeter, k6

**Test Scenarios:**
1. Load test: 10,000 concurrent users
2. Stress test: Gradual increase until failure
3. Spike test: Sudden traffic surge
4. Endurance test: Sustained load for 24 hours

### AI Model Testing

**Validation Approach:**

1. **Offline Evaluation**
   - Test set: 20% of labeled data
   - Metrics: Accuracy, Precision, Recall, F1
   - Confusion matrix analysis

2. **A/B Testing**
   - Deploy new models to 10% of traffic
   - Compare performance with production model
   - Gradual rollout if successful

3. **Continuous Monitoring**
   - Track prediction confidence distribution
   - Monitor classification corrections
   - Alert on accuracy degradation

### Security Testing

**Approaches:**
1. **Automated Scanning**
   - OWASP ZAP for vulnerability scanning
   - Dependency scanning (Snyk, Dependabot)
   - Container image scanning

2. **Penetration Testing**
   - Annual third-party security audit
   - Simulated attacks on authentication
   - API security testing

3. **Compliance Testing**
   - GDPR compliance verification
   - Data encryption validation
   - Access control testing


## Future Improvements and Scalability

### Phase 2 Enhancements

**1. Advanced AI Capabilities**
- Natural Language Processing for description analysis
- Sentiment analysis for urgency detection
- Predictive maintenance (identify issues before they worsen)
- Automated issue categorization refinement through active learning

**2. Enhanced Community Features**
- Citizen reputation badges and gamification
- Community forums for neighborhood discussions
- Volunteer coordination for local cleanup drives
- Crowdsourced funding for urgent issues

**3. Government Dashboard**
- Dedicated portal for municipal authorities
- Resource allocation optimization
- Predictive analytics for issue trends
- Performance benchmarking across departments

**4. Mobile App Enhancements**
- Offline-first architecture with sync
- AR visualization of reported issues
- Voice-based reporting in regional languages
- Integration with wearable devices

**5. Integration Expansions**
- Integration with 311 systems (where available)
- Smart city sensor integration (IoT)
- Traffic management system integration
- Weather data correlation for predictive alerts

### Scalability Roadmap

**Short-term (0-6 months):**
- Support 100,000 registered users
- Handle 10,000 reports per day
- Cover 10 major cities
- 5 regional languages

**Medium-term (6-18 months):**
- Support 1 million registered users
- Handle 100,000 reports per day
- Cover 50 cities across India
- 10 regional languages
- Multi-tenancy for different states

**Long-term (18+ months):**
- Support 10 million registered users
- Handle 1 million reports per day
- Pan-India coverage
- All major Indian languages
- International expansion potential

### Technology Evolution

**AI Model Improvements:**
- Transition to transformer-based models for better accuracy
- Federated learning for privacy-preserving model training
- Edge AI deployment for faster mobile inference
- Multi-modal models combining image, text, and location

**Infrastructure Scaling:**
- Multi-region deployment for low latency
- Edge computing for image processing
- Serverless architecture for cost optimization
- Kubernetes for advanced orchestration

**Data Analytics:**
- Real-time streaming analytics with Apache Kafka
- Data lake for historical analysis
- Machine learning for predictive insights
- Public API for third-party integrations

### Sustainability and Maintenance

**AI Model Maintenance:**
- Quarterly model retraining with new data
- Continuous monitoring of model drift
- A/B testing for model improvements
- Version control for model artifacts

**System Maintenance:**
- Weekly security patches
- Monthly dependency updates
- Quarterly performance optimization
- Annual architecture review

**Community Engagement:**
- Monthly user feedback sessions
- Quarterly feature prioritization surveys
- Annual impact assessment reports
- Open-source components for transparency

### Success Metrics

**User Adoption:**
- Monthly active users
- Report submission rate
- User retention rate
- Mobile app downloads

**System Performance:**
- Average issue resolution time
- AI classification accuracy
- System uptime
- API response time

**Social Impact:**
- Number of issues resolved
- Citizen satisfaction score
- Government response rate
- Community engagement level

**Technical Excellence:**
- Code quality metrics
- Test coverage
- Security vulnerability count
- Deployment frequency

---

## Conclusion

JanSetu AI represents a comprehensive solution to civic engagement challenges in India. By combining modern web and mobile technologies with advanced AI capabilities, the platform enables transparent, efficient, and accountable civic issue management.

The design emphasizes:
- **AI-driven automation** for authenticity, classification, and validation
- **Transparency** through public dashboards and audit trails
- **Accountability** through parallel government notifications and resolution validation
- **Accessibility** through multi-language support and inclusive design
- **Security** through robust authentication, encryption, and misuse prevention
- **Scalability** through cloud-native architecture and microservices

This platform has the potential to transform how citizens interact with municipal authorities, creating a more responsive and accountable governance system while demonstrating meaningful real-world impact through technology.
