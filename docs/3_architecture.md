# Lead Collection App for Bangkok Multi-Tenant ICP - Architecture Document

## Introduction

This document outlines the overall project architecture for the Lead Collection App for Bangkok Multi-Tenant ICP, including backend systems, shared services, and non-UI specific concerns. Its primary goal is to serve as the guiding architectural blueprint for AI-driven development, ensuring consistency and adherence to chosen patterns and technologies.

**Relationship to Frontend Architecture:**
This is a data collection script without user interface requirements, so no separate Frontend Architecture Document is needed. The system operates as a command-line tool with CSV output.

### Starter Template or Existing Project

**Decision: N/A** - This is a greenfield Python project built from scratch. The spike test (`spikes/google_map_places_api/property_management_spike.py`) provides the foundational implementation pattern, but we're creating a production-ready architecture from the ground up.

### Change Log

| Date | Version | Description | Author |
|------|---------|-------------|---------|
| 8 Sep 2025 | 1.0 | Initial architecture document | Architect Agent |
| 9 Sep 2025 | 1.1 | Updated for Story 1.9: Added target-aware collection steps, incremental CSV writing, and target synchronization | Architect Agent |
| 9 Sep 2025 | 1.2 | Updated for Story 1.10: Added deduplication during collection architecture, unique contact tracking, and duplicate prevention logic | Architect Agent |
| 9 Sep 2025 | 1.3 | Updated for Story 1.11: Added pagination architecture with unified rate limiting, removed pagination_pause_seconds, integrated target-aware pagination | Architect Agent |

## High Level Architecture

### Technical Summary

The Lead Collection App implements a **monolithic Python architecture** with modular components designed for systematic Google Places API integration. The system uses a **hybrid search strategy** combining English place types with Thai keywords to maximize Bangkok metro area coverage while maintaining precision. Core components include a search grid engine, API client with intelligent rate limiting, data processing pipeline with deduplication, and dual CSV output generation. The architecture prioritizes **single-operator execution**, **local-only operation**, and **resume capability** to handle interruptions gracefully while ensuring data integrity.

### High Level Overview

**Architectural Style:** Monolithic Python Application
- **Repository Structure:** Monorepo (single repository containing all components)
- **Service Architecture:** Single cohesive script with modular components
- **Primary Data Flow:** Configuration → Search Grid → Places API → Data Processing → Deduplication → Dual CSV Output
- **Key Architectural Decisions:**
  - Hybrid search approach validated by spike test (90%+ contact coverage)
  - JSON configuration for user-friendly area management
  - Job management system with timestamped directories and resume capability
  - Comprehensive error handling with exponential backoff

### High Level Project Diagram

```mermaid
graph TD
    A[Config JSON] --> B[Search Grid Engine]
    B --> C[Google Places API Client]
    C --> D[Data Processing Pipeline]
    D --> E[Deduplication Engine]
    E --> F[Dual CSV Output]
    
    G[Job Management] --> H[Timestamped Directory]
    H --> I[Progress Tracking JSON]
    H --> J[Error Logs]
    H --> K[Master CSV]
    H --> L[Lookalike CSV]
    
    C --> M[Rate Limiting]
    C --> N[Error Handling]
    C --> O[Resume Capability]
    
    B --> P[Geographic Coverage]
    B --> Q[Category Quotas]
    B --> R[Hybrid Search]
    
    style A fill:#e1f5fe
    style F fill:#c8e6c9
    style G fill:#fff3e0
    style C fill:#f3e5f5
```

### Architectural and Design Patterns

- **Monolithic Architecture:** Single Python script with modular components - _Rationale:_ Aligns with PRD requirement for single-operator execution, minimal infrastructure, and local-only operation
- **Repository Pattern:** Abstract data access and processing logic - _Rationale:_ Enables testing, modularity, and future enhancement flexibility
- **Two-Tier Configuration Pattern:** JSON-based public configuration + environment variables for secrets - _Rationale:_ Separates public settings from sensitive data, allows secure parameter overrides without code changes
- **Job Management Pattern:** Timestamped directories with progress tracking - _Rationale:_ Enables resume capability and organized output management
- **Hybrid Search Pattern:** English place types + Thai keywords - _Rationale:_ Validated by spike test for optimal Thai market coverage (90%+ contact coverage)

## Tech Stack

### Cloud Infrastructure

- **Provider:** Local execution only (no cloud infrastructure required)
- **Key Services:** N/A - Local Python environment
- **Deployment Regions:** Single machine execution

### Technology Stack Table

| Category | Technology | Version | Purpose | Rationale |
|----------|------------|---------|---------|-----------|
| **Language** | Python | 3.11+ | Primary development language | Robust API integration, data processing capabilities, extensive library ecosystem |
| **Runtime** | Python | 3.11+ | Script execution environment | LTS version, stable performance, excellent API integration support |
| **HTTP Client** | requests | 2.31.0 | Google Places API integration | Reliable HTTP client with excellent error handling and retry capabilities |
| **Configuration** | JSON + .env | Native + python-dotenv | Two-tier configuration management | Separates public settings from secrets, secure parameter overrides |
| **Data Processing** | pandas | 2.1.0 | CSV processing and data manipulation | Efficient data processing, CSV handling, deduplication capabilities |
| **Environment** | python-dotenv | 1.0.0 | Environment variable management | Secure API key management, .env file support |
| **Logging** | logging | Native | Structured logging | Built-in Python logging with JSON format support |
| **File I/O** | csv | Native | CSV file operations | Native CSV handling for output generation |
| **Data Validation** | Custom | N/A | Contact data validation | Custom validation logic for phone normalization and data quality |

## System Architecture

### Component Architecture

```mermaid
graph TB
    subgraph "Configuration Layer"
        A[config.json]
        B[.env]
    end
    
    subgraph "Core Engine"
        C[main.py]
        D[search_grid.py]
        E[places_client.py]
        F[details_enricher.py]
        G[dedupe.py]
        H[export.py]
    end
    
    subgraph "External Services"
        I[Google Places API]
    end
    
    subgraph "Output Layer"
        J[Job Directory]
        K[Master CSV]
        L[Lookalike CSV]
        M[Progress JSON]
        N[Error Logs]
    end
    
    A --> C
    B --> C
    C --> D
    C --> E
    C --> F
    C --> G
    C --> H
    E --> I
    H --> J
    J --> K
    J --> L
    J --> M
    J --> N
    
    style A fill:#e3f2fd
    style I fill:#fff3e0
    style J fill:#e8f5e8
```

### Data Flow Architecture

```mermaid
sequenceDiagram
    participant U as User
    participant M as main.py
    participant S as search_grid.py
    participant P as places_client.py
    participant D as details_enricher.py
    participant CSV as CSV Writer
    participant PT as Progress Tracker
    participant API as Google Places API
    
    U->>M: Execute with config
    M->>M: Validate target feasibility
    M->>S: Initialize search grid with target_leads
    S->>S: Load geographic areas
    S->>S: Set category targets based on target_leads
    M->>CSV: Initialize CSV files (append mode)
    M->>PT: Initialize progress tracking with target_leads
    
    loop For each area/category
        S->>S: Check if target reached
        alt Target not reached
            S->>P: Search request
            P->>API: Text Search API
            API-->>P: Places list
            P->>P: Rate limiting & error handling
            
            loop For each place
                S->>S: Check if target reached
                alt Target not reached
                    P->>API: Place Details API
                    API-->>P: Place details
                    P->>D: Process place data
                    D->>D: Extract contacts
                    D->>D: Normalize phone numbers
                    D->>CSV: Write contact immediately to CSV
                    D->>PT: Update progress counters
                    PT->>S: Update category_counts
                    S->>S: Check if target reached
                else Target reached
                    S->>M: Break all loops
                end
            end
        else Target reached
            S->>M: Break all loops
        end
    end
    
    M->>M: Generate final summary
    M-->>U: Job completion with target progress
```

## Detailed Component Design

### 1. Configuration Management

**Purpose:** Two-tier configuration system separating public settings from sensitive data

**Configuration Architecture:**
- **`config.json`**: Public configuration (can be committed to Git)
- **`.env`**: Private secrets and environment-specific settings (never commit to Git)

#### Public Configuration (`config.json`)
```json
{
  "api": {
    "throttle_rps": 3,
    "max_retries": 5,
    "backoff_seconds": [1, 2, 4, 8, 16]
  },
  "coverage": {
    "areas": [
      "Bangkok Sukhumvit",
      "Bangkok Silom",
      "Bangkok Sathorn",
      "Bangkok Thonglor",
      "Bangkok Chatuchak",
      "Bangkok Lad Phrao",
      "Bangkok Ratchada",
      "Bangkok On Nut",
      "Bangkok Phrom Phong",
      "Bangkok Asoke"
    ],
    "target_leads": 1000
  },
  "categories": {
    "quota_each": 0.25,
    "office_tower": {
      "keywords": ["office building", "office tower", "อาคารสำนักงาน"],
      "types": ["corporate_office"]
    },
    "community_mall": {
      "keywords": ["community mall", "lifestyle mall", "ศูนย์การค้า"],
      "types": ["shopping_mall"]
    },
    "large_condo": {
      "keywords": ["condominium", "นิติบุคคลอาคารชุด", "juristic office"],
      "types": ["condominium_complex"]
    },
    "housing_estate": {
      "keywords": ["หมู่บ้านจัดสรร", "นิติบุคคลหมู่บ้าน", "housing estate"],
      "types": ["apartment_building"]
    }
  },
  "output": {
    "base_directory": "outputs",
    "master_csv": "search_result.csv",
    "lookalike_csv": "lookalike.csv",
    "progress_file": "progress.json"
  }
}
```

#### Environment Variables (`.env`)
```bash
# Required: Google Places API Key
GOOGLE_MAPS_API_KEY=your_actual_api_key_here

# Optional: Override default settings
THROTTLE_RPS=3
MAX_RETRIES=5
```

**Security Features:**
- API keys stored in environment variables (never committed to Git)
- Environment variables override `config.json` values
- Clear separation between public and private configuration
- Automatic validation of required environment variables

### 2. Search Grid Engine (`search_grid.py`)

**Purpose:** Systematic geographic coverage with category-specific targeting

**Key Classes:**
- `SearchGrid`: Manages geographic area coverage and category quotas
- `AreaManager`: Handles user-friendly area name processing
- `CategoryManager`: Enforces 25% distribution across target categories

**Core Methods:**
```python
class SearchGrid:
    def __init__(self, config: dict)
    def get_search_areas(self) -> List[str]
    def get_category_quota(self, category: str) -> int
    def track_progress(self, area: str, category: str, count: int)
    def is_quota_satisfied(self, category: str) -> bool
```

### 3. Google Places API Client (`places_client.py`)

**Purpose:** Robust API integration with intelligent rate limiting and error handling

**Key Classes:**
- `PlacesClient`: Main API client with rate limiting
- `RateLimiter`: Handles throttling and exponential backoff
- `ErrorHandler`: Classifies and handles different error types

**Core Methods:**
```python
class PlacesClient:
    def __init__(self, api_key: str, config: dict)
    def text_search(self, query: str, area: str) -> List[Dict]
    def text_search_with_pagination(self, query: str, area: str, max_pages: int = 5) -> List[Dict]
    def get_place_details(self, place_id: str) -> Optional[Dict]
    def _handle_rate_limit(self, error: Exception)
    def _exponential_backoff(self, attempt: int)
```

**Pagination Implementation:**
- **Rate Limiting Integration**: Uses existing `RateLimiter.wait_if_needed()` for consistent timing
- **Target-Aware Pagination**: Stops pagination when target is reached
- **Memory Efficiency**: Processes results page by page instead of accumulating
- **Resume Capability**: Preserves pagination state in progress.json
- **Error Handling**: Handles pagination-specific errors (invalid page token, quota exceeded)

**Error Classification:**
- **Retryable (429, 500):** Exponential backoff with retry
- **Permanent (400, 404):** Log error and continue
- **Quota Exceeded (403):** Stop execution with clear message

### 4. Data Processing Pipeline (`details_enricher.py`)

**Purpose:** Contact data extraction, normalization, and validation

**Key Classes:**
- `ContactExtractor`: Extracts contact information from place details
- `PhoneNormalizer`: Converts phone numbers to E.164 format
- `DataValidator`: Ensures data quality and completeness

**Core Methods:**
```python
class ContactExtractor:
    def extract_contacts(self, place_details: Dict) -> Dict
    def normalize_phone(self, phone: str) -> str
    def validate_contact_data(self, data: Dict) -> bool
    def classify_property_type(self, types: List[str]) -> str
```

**Data Structure:**
```python
{
    "name": str,
    "category": str,
    "address": str,
    "phone": str,
    "international_phone": str,
    "email": str,
    "website": str,
    "maps_url": str,
    "place_id": str,
    "latitude": float,
    "longitude": float,
    "search_method": str,
    "collected_at": str
}
```

### 5. Deduplication Engine (`dedupe.py`)

**Purpose:** Eliminate duplicate entries while maintaining data integrity

**Key Classes:**
- `Deduplicator`: Main deduplication logic
- `PhoneMatcher`: Matches records by phone numbers
- `AddressMatcher`: Matches records by name+address combinations

**Core Methods:**
```python
class Deduplicator:
    def __init__(self)
    def deduplicate(self, records: List[Dict]) -> List[Dict]
    def _match_by_phone(self, records: List[Dict]) -> List[Dict]
    def _match_by_name_address(self, records: List[Dict]) -> List[Dict]
    def _merge_duplicates(self, duplicates: List[Dict]) -> Dict
```

**Deduplication Strategy:**
1. **Primary:** Match by phone number (exact match)
2. **Secondary:** Match by name+address similarity
3. **Merge:** Combine data from duplicate records
4. **Preserve:** Keep highest quality contact information

### 6. Export Engine (`export.py`)

**Purpose:** Dual CSV generation and job management

**Key Classes:**
- `CSVExporter`: Generates Master and Lookalike CSV files
- `JobManager`: Creates timestamped directories and manages job state
- `ProgressTracker`: Tracks processing progress for resume capability

**Core Methods:**
```python
class CSVExporter:
    def export_master_csv(self, data: List[Dict], job_dir: str)
    def export_lookalike_csv(self, data: List[Dict], job_dir: str)
    def _format_lookalike_data(self, data: List[Dict]) -> List[Dict]

class JobManager:
    def create_job_directory(self) -> str
    def save_progress(self, job_dir: str, progress: Dict)
    def load_progress(self, job_dir: str) -> Optional[Dict]
    def list_jobs(self) -> List[Dict]
    def clean_old_jobs(self, retention_days: int = 30)
```

### 7. Main Application (`main.py`)

**Purpose:** Main entry point and CLI interface for the lead collection system

**Key Classes:**
- `LeadCollectionApp`: Main application orchestrator
- `CLIInterface`: Command-line interface for job management
- `ConfigValidator`: Configuration validation and error reporting

**Core Methods:**
```python
class LeadCollectionApp:
    def __init__(self, config_path: str)
    def run(self) -> None
    def resume_job(self, job_id: str) -> None
    def list_jobs(self) -> None
    def clean_old_jobs(self, retention_days: int) -> None

class CLIInterface:
    def parse_arguments(self) -> argparse.Namespace
    def validate_config(self, config: Dict) -> bool
    def show_help(self) -> None
    def show_job_status(self, job_id: str) -> None

class ConfigValidator:
    def validate_config(self, config: Dict) -> List[str]
    def validate_api_config(self, api_config: Dict) -> List[str]
    def validate_coverage_config(self, coverage_config: Dict) -> List[str]
    def validate_categories_config(self, categories_config: Dict) -> List[str]
```

**CLI Commands:**
```bash
# Run new collection job
python main.py --config config.json

# Resume existing job
python main.py --resume 20250908_143022

# List all jobs
python main.py --list-jobs

# Clean old jobs (older than 30 days)
python main.py --clean-jobs --retention-days 30

# Show job status
python main.py --status 20250908_143022

# Validate configuration
python main.py --validate-config config.json
```

**Output Structure:**
```
outputs/
└── 20250908_143022/
    ├── search_result.csv      # Master CSV with complete details
    ├── lookalike.csv         # Facebook Lookalike-ready format
    ├── progress.json         # Progress tracking for resume
    └── error_logs/
        ├── api_errors.log    # Google Places API errors
        ├── data_errors.log   # Data processing errors
        └── system_errors.log # System-level errors
```

## Data Architecture

### Master CSV Schema
```csv
name,category,address,phone,international_phone,email,website,maps_url,place_id,latitude,longitude,search_method,collected_at
```

### Lookalike CSV Schema
```csv
email,phone,name,city,province,country
```

### Progress Tracking Schema
```json
{
  "job_id": "20250908_143022",
  "target_leads": 1000,
  "collected_leads": 740,
  "started_at": "2025-09-08T14:30:22Z",
  "last_updated": "2025-09-08T14:45:15Z",
  "processed_place_ids": ["ChIJ...", "ChIJ..."],
  "deduplication_state": {
    "total_contacts_processed": 1000,
    "unique_contacts_collected": 500,
    "duplicates_skipped": 500,
    "duplicate_rate": 0.5,
    "phone_duplicates": 189,
    "name_address_duplicates": 230
  },
  "category_progress": {
    "office_tower": {"target": 400, "collected": 180, "areas": {"Bangkok Sukhumvit": 80, "Bangkok Silom": 100}},
    "community_mall": {"target": 300, "collected": 195, "areas": {"Bangkok Sukhumvit": 95, "Bangkok Silom": 100}},
    "large_condo": {"target": 200, "collected": 165, "areas": {"Bangkok Sukhumvit": 85, "Bangkok Silom": 80}},
    "housing_estate": {"target": 100, "collected": 200, "areas": {"Bangkok Sukhumvit": 100, "Bangkok Silom": 100}}
  },
  "area_progress": {
    "Bangkok Sukhumvit": {"completed": true},
    "Bangkok Silom": {"completed": true},
    "Bangkok Sathorn": {"in_progress": true}
  },
  "error_counts": {
    "api_errors": 5,
    "data_errors": 2,
    "system_errors": 0,
    "duplicate_skipped": 500
  },
  "target_progress": {
    "collected": 740,
    "target": 1000,
    "remaining": 260,
    "percentage": 74.0,
    "is_complete": false
  }
}
```

## Lead Collection Process Architecture

### Target-Aware Collection Steps

The lead collection process follows a systematic approach with target checking and incremental data persistence to ensure cost efficiency and data integrity:

#### Step 1: Pre-Collection Setup
1. **Configuration Loading**: Load `config.json` and `.env` files
2. **Target Feasibility Validation**: Validate if `target_leads` is achievable based on current keywords/areas
3. **Job Initialization**: Create timestamped job directory or detect existing job for resume
4. **CSV File Setup**: Initialize CSV files in append mode for incremental writing
5. **Progress Tracking Setup**: Initialize progress tracking with `target_leads` and category targets

#### Step 2: Target-Aware Collection Loop with Deduplication
```
For each area in areas:
    For each category in categories:
        For each query in queries:
            # Check target BEFORE expensive API call
            if is_target_reached():
                break
            
            # Make API call
            places = search_places(query, area)
            
            For each place in places:
                # Check target BEFORE each place details call
                if is_target_reached():
                    break
                
                # Get place details (expensive API call)
                details = get_place_details(place)
                
                if details:
                    # Extract contact data
                    contact = extract_contact(details)
                    
                    # CRITICAL: Check for duplicates BEFORE writing
                    if not is_duplicate(contact):
                        # IMMEDIATELY write to CSV (incremental)
                        write_contact_to_csv(contact)
                        
                        # Update progress counters (only for unique contacts)
                        update_progress_counters()
                        
                        # Check target AFTER each unique contact
                        if is_target_reached():
                            break
                    else:
                        # Skip duplicate contact (don't count toward target)
                        log_skipped_duplicate(contact)
```

#### Step 3: Deduplication During Collection
- **Pre-Write Deduplication**: Check for duplicates before writing each contact to CSV
- **Unique Contact Tracking**: Only count unique contacts toward target progress
- **Duplicate Logging**: Log skipped duplicates for monitoring and analysis
- **Resume State Preservation**: Maintain deduplication state across resume operations
- **Target Accuracy**: Ensure target counts reflect only unique contacts

#### Step 4: Resume Capability
- **Automatic Detection**: System detects existing job directory on startup
- **Target Preservation**: Original `target_leads` setting preserved across resume operations
- **Position Continuation**: Resume from last successful checkpoint position
- **Target Validation**: Validate target compatibility before resuming

#### Step 5: Early Termination Strategy
- **Multi-Level Checking**: Target checked at area, category, query, and place levels
- **Immediate Breaking**: All loops break immediately when target reached
- **Cost Efficiency**: No API calls made after target reached
- **Progress Reporting**: Real-time progress display with target completion status

### Key Architectural Principles

#### 1. Cost Efficiency
- Target checking before expensive API calls
- Early termination when target reached
- No wasted API calls after target completion

#### 2. Data Integrity
- Incremental CSV writing prevents data loss
- Progress tracking ensures resume capability
- Checkpoint creation enables precise resume positioning

#### 3. Target Synchronization
- ProgressTracker and SearchGrid counters updated simultaneously
- Category targets calculated based on `target_leads` and `quota_percent`
- Real-time target progress tracking and display

#### 4. Deduplication Integration
- **During-collection deduplication**: Check duplicates before writing to CSV
- **Unique contact tracking**: Only count unique contacts toward target
- **Duplicate prevention**: Skip duplicate contacts to avoid unnecessary API calls
- **Resume capability**: Preserve deduplication state across resume operations

#### 5. Cost Optimization
- **Smart deduplication**: Skip duplicate contacts during collection
- **Early termination**: Stop when target reached with unique contacts
- **API efficiency**: Avoid processing duplicate places
- **Target accuracy**: Ensure targets reflect only unique contacts

## Pagination Architecture

### Pagination Integration with Existing Systems

The pagination implementation integrates seamlessly with the existing rate limiting and target-aware collection systems:

#### Pagination Rate Limiting Strategy
- **Unified Rate Limiting**: Pagination requests use the same `RateLimiter.wait_if_needed()` method as regular API calls
- **Consistent Timing**: All API calls (regular and pagination) follow the same `throttle_rps` configuration
- **No Double Delays**: Avoids redundant timing logic that would slow down pagination unnecessarily

#### Target-Aware Pagination Flow
```python
def text_search_with_pagination(self, query: str, area: str, max_pages: int = 5) -> List[Dict]:
    """Perform paginated text search with target awareness."""
    all_places = []
    next_page_token = None
    current_page = 0
    
    while current_page < max_pages and next_page_token is not None:
        # Use existing rate limiter for consistent timing
        self.rate_limiter.wait_if_needed()
        
        # Check if target is reached before making API call
        if self._is_target_reached():
            break
            
        # Make pagination request
        places, next_page_token = self._make_pagination_request(query, area, next_page_token)
        
        # Process results page by page (memory efficient)
        for place in places:
            if self._is_target_reached():
                break
            all_places.append(place)
        
        current_page += 1
    
    return all_places
```

#### Pagination State Management
```json
{
  "pagination_state": {
    "current_query": "office building Bangkok Sukhumvit",
    "current_page": 2,
    "total_pages_fetched": 2,
    "next_page_token": "CqQCFQEA...",
    "results_per_page": 20,
    "total_results_collected": 40,
    "pagination_enabled": true,
    "max_pages_per_query": 5,
    "last_page_fetch_time": "2025-09-09T16:30:00Z"
  }
}
```

#### Configuration Schema for Pagination
```json
{
  "api": {
    "throttle_rps": 3,
    "max_retries": 5,
    "backoff_seconds": [1, 2, 4, 8, 16],
    "max_pages_per_query": 5,
    "enable_pagination": true
  }
}
```

#### Pagination Error Handling
- **Invalid Page Token**: Log error and continue with available results
- **Quota Exceeded During Pagination**: Stop pagination gracefully
- **Rate Limit During Pagination**: Use existing exponential backoff
- **Network Errors**: Retry with existing retry logic

#### Memory Efficiency Strategy
- **Page-by-Page Processing**: Process each page immediately instead of accumulating all pages
- **Streaming Results**: Yield results as they're processed to minimize memory usage
- **Garbage Collection**: Clean up processed page data after each iteration
- **Duplicate Prevention**: Ensure no duplicates across pagination pages

## Error Handling Strategy

### Error Classification
- **API Errors (429, 500):** Retryable with exponential backoff
- **Data Errors:** Validation failures, normalization issues
- **System Errors:** File I/O, configuration problems

### Error Recovery
- **Graceful Degradation:** Continue processing when individual places fail
- **Data Integrity:** Never lose successfully collected data
- **Resume Capability:** Restart from last successful place ID
- **Comprehensive Logging:** Separate error files for different types

### Retry Strategy
```python
backoff_seconds = [1, 2, 4, 8, 16]  # Exponential backoff
max_retries = 5
```

### Structured Error Logging

**Error Log Format (JSON):**
```json
{
  "timestamp": "2025-09-08T14:30:22.123Z",
  "error_type": "api_error|data_error|system_error",
  "error_code": "429|400|500|VALIDATION_FAILED|NORMALIZATION_ERROR",
  "error_message": "Rate limit exceeded",
  "context": {
    "place_id": "ChIJ...",
    "area": "Bangkok Sukhumvit",
    "category": "office_tower",
    "retry_attempt": 3,
    "backoff_seconds": 8
  },
  "stack_trace": "Traceback (most recent call last)...",
  "recovery_action": "exponential_backoff|skip_place|stop_execution"
}
```

**Error Log Files:**
- `api_errors.log`: Google Places API errors (rate limits, quota exceeded, authentication failures)
- `data_errors.log`: Data processing errors (validation failures, normalization issues, data quality problems)
- `system_errors.log`: System-level errors (file I/O issues, configuration problems, system-level failures)

**Error Logging Implementation:**
```python
class ErrorLogger:
    def __init__(self, job_dir: str)
    def log_api_error(self, error: Exception, context: Dict)
    def log_data_error(self, error: Exception, context: Dict)
    def log_system_error(self, error: Exception, context: Dict)
    def _write_error_log(self, error_type: str, error_data: Dict)
```

## Performance Architecture

### Rate Limiting Strategy
- **Default RPS:** 3 requests per second
- **Burst Handling:** Exponential backoff on rate limit errors
- **Quota Management:** Daily limit monitoring and early termination

### Processing Capacity
- **Daily Capacity:** 20,000-30,000 contacts per day
- **Completion Time:** <1 hour for 1,000 contacts
- **Contact Coverage:** ≥80% (validated: 90%+)

### Memory Management
- **Streaming Processing:** Process places individually to minimize memory usage
- **Progress Persistence:** Save progress incrementally to avoid data loss
- **Garbage Collection:** Clean up processed data regularly

## Security Architecture

### API Key Management
- **Environment Variables:** Store API key in `.env` file (never committed to Git)
- **Two-Tier Configuration:** Separate public (`config.json`) from private (`.env`) settings
- **No Hardcoding:** Never commit API keys to version control
- **Access Control:** Use Google Cloud Console restrictions
- **Environment Overrides:** Secure way to override configuration without code changes

### Data Privacy
- **Public Data Only:** Collect only publicly available contact information
- **No Storage:** Process data in memory, output to CSV only
- **Local Processing:** No data transmission to external services

## Monitoring and Observability

### Logging Strategy
- **Structured Logging:** JSON format for easy parsing
- **Separate Files:** Different error types in separate log files
- **Progress Tracking:** Real-time progress updates in JSON format

### Metrics Collection
- **API Usage:** Track requests, costs, and quota consumption
- **Data Quality:** Monitor contact coverage and deduplication rates
- **Performance:** Track processing speed and error rates

## Deployment Architecture

### Local Execution
- **Single Machine:** No distributed architecture required
- **Python Environment:** Virtual environment with pinned dependencies
- **File System:** Local CSV output with organized directory structure

### Dependencies
```txt
requests==2.31.0
pandas==2.1.0
python-dotenv==1.0.0
```

### Execution Model
```bash
# Setup
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Configuration
cp .env.example .env
# Edit .env with Google Places API key
GOOGLE_MAPS_API_KEY=your_actual_api_key_here

# Optional: Override settings in .env
THROTTLE_RPS=5
MAX_RETRIES=8

# Execution
python main.py --config config.json
```

## Configuration Validation

**Minimal Validation Approach**: Basic validation ensuring required parameters are present and valid, with helpful error messages for common configuration issues.

**Validation Rules:**
```python
class ConfigValidator:
    def validate_config(self, config: Dict) -> List[str]:
        """Validate entire configuration and return list of error messages"""
        errors = []
        
        # Required top-level sections
        required_sections = ['api', 'coverage', 'categories', 'output']
        for section in required_sections:
            if section not in config:
                errors.append(f"Missing required section: {section}")
        
        # Validate each section
        if 'api' in config:
            errors.extend(self.validate_api_config(config['api']))
        if 'coverage' in config:
            errors.extend(self.validate_coverage_config(config['coverage']))
        if 'categories' in config:
            errors.extend(self.validate_categories_config(config['categories']))
        if 'output' in config:
            errors.extend(self.validate_output_config(config['output']))
        
        return errors
    
    def validate_api_config(self, api_config: Dict) -> List[str]:
        """Validate API configuration section"""
        errors = []
        
        # Required fields (key_env removed - now handled by environment variables)
        required_fields = ['throttle_rps', 'max_retries', 'backoff_seconds']
        for field in required_fields:
            if field not in api_config:
                errors.append(f"Missing required API field: {field}")
        
        # Validate throttle_rps
        if 'throttle_rps' in api_config:
            if not isinstance(api_config['throttle_rps'], (int, float)) or api_config['throttle_rps'] <= 0:
                errors.append("throttle_rps must be a positive number")
        
        # Validate max_retries
        if 'max_retries' in api_config:
            if not isinstance(api_config['max_retries'], int) or api_config['max_retries'] < 0:
                errors.append("max_retries must be a non-negative integer")
        
        # Validate backoff_seconds
        if 'backoff_seconds' in api_config:
            if not isinstance(api_config['backoff_seconds'], list) or not all(isinstance(x, (int, float)) for x in api_config['backoff_seconds']):
                errors.append("backoff_seconds must be a list of numbers")
        
        return errors
    
    def validate_coverage_config(self, coverage_config: Dict) -> List[str]:
        """Validate coverage configuration section"""
        errors = []
        
        # Required areas field
        if 'areas' not in coverage_config:
            errors.append("Missing required coverage field: areas")
        elif not isinstance(coverage_config['areas'], list) or len(coverage_config['areas']) == 0:
            errors.append("areas must be a non-empty list of area names")
        
        return errors
    
    def validate_categories_config(self, categories_config: Dict) -> List[str]:
        """Validate categories configuration section"""
        errors = []
        
        # Required quota_each field
        if 'quota_each' not in categories_config:
            errors.append("Missing required categories field: quota_each")
        elif not isinstance(categories_config['quota_each'], (int, float)) or not (0 < categories_config['quota_each'] <= 1):
            errors.append("quota_each must be a number between 0 and 1")
        
        # Required category types
        required_categories = ['office_tower', 'community_mall', 'large_condo', 'housing_estate']
        for category in required_categories:
            if category not in categories_config:
                errors.append(f"Missing required category: {category}")
            else:
                cat_config = categories_config[category]
                if 'keywords' not in cat_config or not isinstance(cat_config['keywords'], list):
                    errors.append(f"Category {category} must have keywords list")
                if 'types' not in cat_config or not isinstance(cat_config['types'], list):
                    errors.append(f"Category {category} must have types list")
        
        return errors
    
    def validate_output_config(self, output_config: Dict) -> List[str]:
        """Validate output configuration section"""
        errors = []
        
        # Required fields
        required_fields = ['base_directory', 'master_csv', 'lookalike_csv', 'progress_file']
        for field in required_fields:
            if field not in output_config:
                errors.append(f"Missing required output field: {field}")
        
        return errors
```

**Common Error Messages:**
- "Missing required section: api" - When API configuration is missing
- "throttle_rps must be a positive number" - When rate limiting is invalid
- "areas must be a non-empty list of area names" - When geographic coverage is invalid
- "quota_each must be a number between 0 and 1" - When category quotas are invalid
- "Missing required category: office_tower" - When target categories are missing

## Testing Architecture

### Test Strategy
- **Unit Tests:** Core data processing functions (deduplication, phone normalization)
- **Integration Tests:** Google Places API with sample responses
- **Manual Testing:** Configuration validation and output verification

### Test Coverage
- **Data Processing:** 90%+ coverage for deduplication and normalization
- **API Integration:** Mock API responses for testing
- **Error Handling:** Test all error scenarios and recovery paths

## Future Architecture Considerations

### Scalability Options
- **Batch Processing:** Process multiple areas in parallel
- **Database Integration:** Store results in database for larger datasets
- **Cloud Deployment:** Move to cloud for higher capacity

### Enhancement Opportunities
- **Email Backfill:** Scrape websites for missing email addresses
- **Data Enrichment:** Add additional contact information sources
- **Dashboard Interface:** Web-based monitoring and control interface

---

This architecture provides a robust, production-ready foundation for the Lead Collection App, implementing all PRD requirements while leveraging the validated hybrid search approach from the spike test. The modular design ensures maintainability and future enhancement capabilities.
