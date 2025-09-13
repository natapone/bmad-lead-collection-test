# Lead Collection App for Bangkok Multi-Tenant ICP - Product Requirements Document (PRD)

## Goals and Background Context

### Goals
- Compile ≥1,000 contacts for confirmed ICPs in Bangkok metro area
- Enforce category mix = 25% each (office towers, community malls, large condos, housing estates)
- Create Lookalike-ready file for future campaigns
- Achieve ≥80% rows with phone or email contact information
- Maintain ≤20% bounce rate on first pass validation

### Background Context
We lack real, contactable leads among building-level operators in Bangkok. Without a verified contact list, we cannot run user tests or validate interest efficiently. This lead collection app addresses this gap by creating a minimal, repeatable process that uses Google Places API to systematically gather contact information from property managers, juristic offices, and operations leaders across Bangkok's office towers, community malls, large condos, and housing estates. The solution focuses on extracting public contact details, deduplicating records, and formatting data for both immediate use and future Facebook Lookalike audience creation.

### Change Log
| Date | Version | Description | Author |
|------|---------|-------------|---------|
| 7 Sep 2025 | 1.0 | Initial PRD creation | PM Agent |
| 8 Sep 2025 | 1.1 | Updated based on spike test validation - simplified to text-based search, removed Google Sheets, focused on CSV output | PM Agent |
| 8 Sep 2025 | 1.2 | Added specific output directory structure, progress tracking, and error logging requirements | Architect Agent |

## Requirements

### Functional Requirements

**FR1**: The system shall query Google Places API using Text Search with keyword/type + location combinations to find office towers, community malls, large condos, and housing estates in Bangkok metro area.

**FR2**: The system shall extract place details including name, phone number, email (if available), address, website, and Google Maps link for each identified location.

**FR3**: The system shall normalize phone numbers to E.164 format for consistency and international compatibility.

**FR4**: The system shall deduplicate records by matching phone numbers and name+address combinations to eliminate duplicate entries.

**FR5**: The system shall enforce category quotas ensuring 25% distribution across each of the four target categories (office towers, community malls, large condos, housing estates).

**FR6**: The system shall generate two CSV output files: Master CSV with complete contact details and Lookalike-ready CSV formatted for Facebook audience creation.

**FR7**: The system shall persist processed place IDs to avoid reprocessing on subsequent runs.

**FR8**: The system shall provide a single configuration file (JSON) to easily modify target keywords, location parameters, API settings, and output paths without code changes.

**FR9**: The system shall support configurable geographic coverage using user-friendly text-based area names (e.g., "Bangkok Sukhumvit", "Bangkok Silom") for systematic Bangkok metro area coverage.

**FR10**: The system shall allow configuration of category-specific keywords and Google Places types for each target category (office towers, community malls, large condos, housing estates).

**FR11**: The system shall support configurable API throttling rates, retry attempts, backoff strategies, and pagination pauses through the configuration file.

**FR12**: The system shall implement comprehensive error handling with exponential backoff retry strategy (1, 2, 4, 8, 16 seconds) for transient API failures.

**FR13**: The system shall classify errors distinguishing between retryable errors (429, 500) and permanent failures (400, 404) to optimize retry behavior.

**FR14**: The system shall provide graceful degradation continuing to process other places when individual place details fail.

**FR15**: The system shall track progress logging successful/failed place processing with timestamps for manual intervention.

**FR16**: The system shall ensure data integrity never losing successfully collected data due to individual place failures.

**FR17**: The system shall support local CSV file output with configurable file naming and output directory management.

**FR18**: The system shall create timestamped output directories (job_id format: YYYYMMDD_HHMMSS) containing search_result.csv and lookalike.csv files for each execution run.

**FR19**: The system shall maintain progress tracking in JSON format within the same timestamped directory, enabling resume capability by referencing the job_id.

**FR20**: The system shall generate separate error log files for different error types (API errors, data processing errors, system errors) within the timestamped output directory.

**FR21**: The system shall implement minimal configuration validation providing basic error messages for missing or invalid required parameters.

**FR22**: The system shall support configurable lead collection targets allowing operators to specify the exact number of leads to collect through both CLI parameters and configuration file settings.

### Non-Functional Requirements

**NFR1**: The system shall process contacts at a rate of 20,000-30,000 per day leveraging Google Places API free tier limits (100,000 requests/day, requiring 2 calls per place: Text Search + Place Details).

**NFR2**: The system shall maintain ≥80% contact information coverage (phone or email) across all collected records.

**NFR3**: The system shall achieve ≤20% bounce rate on first-pass validation of contact information.

**NFR4**: The system shall respect Google Places API rate limits with configurable throttling (default 3 RPS) and exponential backoff on quota exceeded errors.

**NFR5**: The system shall complete the full 1,000 contact collection process within 1 hour under normal operating conditions.

**NFR6**: The system shall maintain ≤10% deduplication rate after final processing pass.

**NFR7**: The system shall support single operator execution with minimal technical support requirements.

**NFR8**: The system shall operate within API usage budget constraints with minimal tooling costs.

**NFR9**: The system shall support local execution only with minimal infrastructure requirements (single machine, no database, no cloud deployment).

## Technical Assumptions

### Repository Structure: Monorepo
Single repository containing all components of the lead collection system including configuration files, source code, documentation, and output directories. This approach simplifies deployment, version control, and maintenance for a focused data collection tool.

### Service Architecture
**Monolith Architecture**: Single Python script with modular components (search_grid.py, places_client.py, details_enricher.py, dedupe.py, export.py) operating as a cohesive unit. This approach minimizes complexity, reduces deployment overhead, and provides straightforward execution for a single-operator use case.

### Testing Requirements
**Minimal Testing Approach**: 
- Basic unit tests for core data processing functions (deduplication, phone normalization)
- Simple integration tests with Google Places API using sample responses
- Manual testing for configuration validation and output verification

### Additional Technical Assumptions

**Programming Language**: Python 3.11+ for robust API integration, data processing capabilities, and extensive library ecosystem.

**Configuration Management**: JSON-based configuration file for easy modification of search parameters, API settings, and output paths without code changes.

### Output Directory Structure
**Timestamped Job Directories**: Each execution creates a directory with format `YYYYMMDD_HHMMSS` (job_id) containing:
- `search_result.csv` - Master CSV with complete contact details
- `lookalike.csv` - Facebook Lookalike-ready format
- `progress.json` - Progress tracking for resume capability
- `error_logs/` - Separate error log files for different error types

### Progress Tracking and Resume Capability
**JSON-based Progress Tracking**: System maintains progress in `progress.json` within the timestamped directory, enabling users to resume failed jobs by referencing the job_id. Progress includes:
- Processed place IDs to avoid reprocessing
- Current search area and category progress
- Error counts and status
- Timestamp of last successful operation

### Error Logging Strategy
**Separate Error Files**: Different error types logged in separate files within timestamped directory:
- `api_errors.log` - Google Places API errors (rate limits, quota exceeded, etc.)
- `data_errors.log` - Data processing errors (validation failures, normalization issues)
- `system_errors.log` - System-level errors (file I/O, configuration issues)

### Configuration Validation
**Minimal Validation Approach**: Basic validation ensuring required parameters are present and valid, with helpful error messages for common configuration issues.

## Epic List

Based on the requirements analysis, this lead collection project can be delivered through a single comprehensive epic that establishes the complete data collection pipeline. The epic will deliver end-to-end functionality from configuration through final output generation.

### Epic 1: Lead Collection Pipeline
**Goal**: Establish complete lead collection system that queries Google Places API, processes contact data, and generates formatted output files for immediate use and future marketing campaigns.

This epic delivers a fully functional lead collection tool that can process 20,000-30,000 contacts per day and complete the 1,000 contact target in under 1 hour. The system will be production-ready with comprehensive error handling, resume capabilities, flexible configuration, organized job management, and detailed error logging.

## Epic 1: Lead Collection Pipeline

**Epic Goal**: Deliver a complete lead collection system that systematically queries Google Places API across Bangkok metro area, processes contact information with deduplication and normalization, and generates both master and Lookalike-ready output files for immediate business use.

**Integration Requirements**: The system must integrate seamlessly with Google Places API, handle rate limiting and errors gracefully, and provide flexible configuration for different search parameters and output formats.

### Story 1.1: Project Foundation and Configuration System
As a **system operator**,
I want **a properly structured Python project with JSON configuration management**,
so that **I can easily modify search parameters, API settings, and output paths without code changes**.

#### Acceptance Criteria
1. Python 3.11+ project structure with modular components (search_grid.py, places_client.py, details_enricher.py, dedupe.py, export.py)
2. JSON configuration file supporting all search parameters, API settings, geographic coverage, and output paths
3. Minimal configuration validation providing basic error messages for missing or invalid required parameters
4. Basic project documentation including setup instructions and configuration examples
5. Local testability through command-line interface with configuration file parameter

### Story 1.2: Google Places API Integration and Rate Limiting
As a **system operator**,
I want **robust Google Places API integration with intelligent rate limiting**,
so that **I can efficiently query the API without hitting quota limits while maximizing data collection speed**.

#### Acceptance Criteria
1. Google Places API integration supporting Text Search and Place Details endpoints using keyword/type + location text queries
2. Configurable rate limiting (default 3 RPS) with exponential backoff on quota exceeded errors
3. Comprehensive error handling distinguishing retryable (429, 500) from permanent (400, 404) failures
4. Automatic retry logic with exponential backoff (1, 2, 4, 8, 16 seconds) for transient failures
5. API response validation and error logging for debugging and monitoring

### Story 1.3: Geographic Search Grid and Category Targeting
As a **system operator**,
I want **systematic geographic coverage with category-specific targeting**,
so that **I can comprehensively search Bangkok metro area across all four target categories with proper distribution**.

#### Acceptance Criteria
1. Configurable geographic coverage using user-friendly text-based area names (e.g., "Bangkok Sukhumvit", "Bangkok Silom") for systematic Bangkok metro area coverage
2. Category-specific keyword and Google Places type configuration for each target category
3. Hybrid search implementation combining English place types and Thai keywords for comprehensive coverage
4. Category quota enforcement ensuring 25% distribution across office towers, community malls, large condos, and housing estates
5. Search progress tracking and logging for monitoring coverage and identifying gaps

### Story 1.4: Contact Data Processing and Normalization
As a **system operator**,
I want **comprehensive contact data processing with normalization and deduplication**,
so that **I can ensure data quality and eliminate duplicate entries while maintaining contact information integrity**.

#### Acceptance Criteria
1. Place details extraction including name, phone, email, address, website, and Google Maps link
2. Phone number normalization to E.164 format for international compatibility
3. Deduplication by phone number and name+address combinations
4. Data validation ensuring ≥80% contact information coverage (phone or email)
5. Structured logging (JSON format) per processed record with success/failure status

### Story 1.5: Error Recovery and Resume Capability
As a **system operator**,
I want **robust error recovery and resume capabilities**,
so that **I can handle interruptions gracefully and never lose successfully collected data**.

#### Acceptance Criteria
1. Idempotent processing with place ID persistence to avoid reprocessing on subsequent runs
2. Resume capability using job_id reference to continue from last successfully processed place ID
3. JSON-based progress tracking within timestamped directory (progress.json) containing processed place IDs, current search progress, and error counts
4. Graceful degradation continuing to process other places when individual place details fail
5. Data integrity protection ensuring never losing successfully collected data due to individual failures

### Story 1.6: Output Generation and File Management
As a **system operator**,
I want **dual output file generation with flexible delivery options**,
so that **I can provide both comprehensive master data and Lookalike-ready format for different business needs**.

#### Acceptance Criteria
1. Timestamped output directory creation (job_id format: YYYYMMDD_HHMMSS) for each execution run
2. Master CSV generation (search_result.csv) with complete contact details for business use
3. Lookalike-ready CSV generation (lookalike.csv) formatted for Facebook audience creation (email/phone/name/city/province/country)
4. Output file validation ensuring proper formatting and data completeness
5. Configurable output directory structure through configuration file

### Story 1.7: Error Logging and Monitoring
As a **system operator**,
I want **comprehensive error logging with separate files for different error types**,
so that **I can monitor system health, debug issues, and maintain operational visibility**.

#### Acceptance Criteria
1. Separate error log files within timestamped directory for different error categories
2. API error logging (api_errors.log) for Google Places API issues (rate limits, quota exceeded, authentication failures)
3. Data processing error logging (data_errors.log) for validation failures, normalization issues, and data quality problems
4. System error logging (system_errors.log) for file I/O issues, configuration problems, and system-level failures
5. Structured error logging with timestamps, error codes, and contextual information for debugging

### Story 1.8: Job Management and Directory Structure
As a **system operator**,
I want **organized job management with timestamped directories and job tracking**,
so that **I can manage multiple execution runs, track progress, and maintain data organization**.

#### Acceptance Criteria
1. Automatic job_id generation using timestamp format (YYYYMMDD_HHMMSS) for each execution run
2. Timestamped directory creation containing all job-related files (search_result.csv, lookalike.csv, progress.json, error_logs/)
3. Job status tracking and management capabilities for monitoring active and completed jobs
4. Job history maintenance with configurable retention policies for completed job directories
5. Command-line interface support for job management operations (list jobs, resume job, clean old jobs)

### Story 1.9: Configurable Lead Collection Targets
As a **system operator**,
I want **configurable lead collection targets with proper target checking and incremental data persistence**,
so that **I can specify the exact number of leads to collect and ensure the system stops when target is reached without wasting API calls**.

#### Acceptance Criteria
1. CLI parameter `--target-leads N` to specify total number of leads to collect
2. Configuration option `target_leads` in JSON config file for default collection targets
3. **CRITICAL FIX**: Target checking synchronization - SearchGrid.category_counts must be updated when ProgressTracker updates progress
4. **CRITICAL FIX**: Early termination when target reached - check is_target_reached() before each expensive API call
5. **CRITICAL FIX**: Incremental CSV writing - write each contact immediately to CSV instead of storing in memory array
6. **CRITICAL FIX**: Resume by default - automatically detect existing job and continue from last position
7. **CRITICAL FIX**: Minimal progress display - show current query and contact count without verbose rate limiting messages
8. **ENHANCEMENT**: Resume capability integration - existing resume functionality (Story 1.5) must preserve target_leads setting and validate target compatibility
9. **ENHANCEMENT**: Progress tracking integration - existing progress tracking (Story 1.5) must include target_leads, collected_leads, and target progress percentage
10. **ENHANCEMENT**: Job management integration - existing job management (Story 1.8) must display target vs collected counts in job status and history
11. **ENHANCEMENT**: Configuration validation integration - existing validation (Story 1.1) must validate target_leads parameter and quota_percent calculations
12. **ENHANCEMENT**: Keyword/area expansion support - users must be able to modify keywords and quota_percent to increase collection capacity for larger targets
13. Category quota enforcement maintaining distribution across all categories based on target
14. Target feasibility validation warning users when target exceeds estimated collection capacity
15. Graceful completion when target is reached with proper job status update

### Story 1.10: Deduplication During Collection Fix
As a **system operator**,
I want **deduplication to happen during collection instead of after collection**,
so that **search_result.csv contains only unique contacts and we don't waste API calls on duplicate places**.

#### Acceptance Criteria
1. **CRITICAL FIX**: Move deduplication logic from post-collection to during-collection
2. **CRITICAL FIX**: Check for duplicates before writing each contact to search_result.csv
3. **CRITICAL FIX**: Skip duplicate contacts during collection to avoid unnecessary API calls
4. **CRITICAL FIX**: Update progress tracking to only count unique contacts toward target
5. **CRITICAL FIX**: Ensure search_result.csv contains only unique contacts (no duplicates)
6. **ENHANCEMENT**: Preserve deduplication state across resume operations
7. **ENHANCEMENT**: Update progress display to show unique vs total contacts collected
8. **ENHANCEMENT**: Add deduplication statistics to job status and progress tracking
9. **ENHANCEMENT**: Ensure lookalike.csv generation works with already-deduplicated data
10. **ENHANCEMENT**: Update error logging to track skipped duplicates
11. **ENHANCEMENT**: Add configuration option to enable/disable deduplication during collection
12. **ENHANCEMENT**: Update job management to display unique contact counts
13. **ENHANCEMENT**: Ensure resume capability works with deduplication state
14. **ENHANCEMENT**: Update target feasibility validation to account for expected duplicate rate
15. **ENHANCEMENT**: Add deduplication performance metrics to job completion summary

### Story 1.11: Pagination Support for Google Places API
As a **system operator**,
I want **pagination support for Google Places API to collect more than 20 results per query**,
so that **I can efficiently meet larger lead targets without being limited by the API's 20-result-per-query restriction**.

#### Acceptance Criteria
1. **PAGINATION IMPLEMENTATION**: Modify `places_client.py` to handle `nextPageToken` from Google Places API responses
2. **QUOTA-DRIVEN PAGINATION**: Continue fetching additional pages until category quota is satisfied or no more pages available
3. **TARGET-AWARE PAGINATION**: Stop pagination immediately when overall target is reached to avoid unnecessary API calls
4. **RATE LIMITING INTEGRATION**: Use existing `pagination_pause_seconds` configuration between page requests
5. **ERROR HANDLING**: Handle pagination-specific errors (invalid page token, quota exceeded during pagination)
6. **PROGRESS TRACKING**: Update progress display to show current page number and total results collected per query
7. **RESUME CAPABILITY**: Preserve pagination state in progress.json to resume from correct page if interrupted
8. **COST EFFICIENCY**: Only make additional page requests when quota is not yet satisfied
9. **EARLY TERMINATION**: Break pagination loop immediately when target is reached at any level
10. **CONFIGURATION SUPPORT**: Add `max_pages_per_query` configuration option to limit pagination depth
11. **DUPLICATE PREVENTION**: Ensure pagination doesn't introduce duplicate results across pages
12. **MEMORY EFFICIENCY**: Process results page by page instead of accumulating all pages in memory
13. **API QUOTA MONITORING**: Track API usage across pagination requests and warn when approaching limits
14. **FALLBACK BEHAVIOR**: Gracefully handle cases where pagination fails but initial results are available
15. **TESTING SUPPORT**: Mock pagination responses for testing pagination logic without API calls

## Checklist Results Report

### Executive Summary
- **Overall PRD Completeness**: 95% complete
- **MVP Scope Appropriateness**: Just Right - focused on core lead collection functionality
- **Readiness for Architecture Phase**: Ready - comprehensive requirements and technical guidance provided
- **Most Critical Gaps**: None identified - all essential elements covered

### Category Analysis

| Category                         | Status | Critical Issues |
| -------------------------------- | ------ | --------------- |
| 1. Problem Definition & Context  | PASS   | None            |
| 2. MVP Scope Definition          | PASS   | None            |
| 3. User Experience Requirements  | N/A    | Not applicable - data collection script |
| 4. Functional Requirements       | PASS   | None            |
| 5. Non-Functional Requirements   | PASS   | None            |
| 6. Epic & Story Structure        | PASS   | None            |
| 7. Technical Guidance            | PASS   | None            |
| 8. Cross-Functional Requirements| PASS   | None            |
| 9. Clarity & Communication       | PASS   | None            |

### Critical Deficiencies
None identified. The PRD comprehensively covers all aspects of the lead collection system.

### Recommendations
1. **Ready for Architecture Phase**: The PRD provides clear technical guidance and comprehensive requirements
2. **Story Sequence Validated**: The 6-story sequence is logically structured and appropriately sized
3. **Technical Assumptions Clear**: Architecture decisions are well-defined for implementation guidance

### Final Decision
**READY FOR ARCHITECT**: The PRD and epics are comprehensive, properly structured, and ready for architectural design.

## Next Steps

### UX Expert Prompt
*Not applicable - this is a data collection script without user interface requirements.*

### Architect Prompt
"Please create the technical architecture for the Lead Collection App for Bangkok Multi-Tenant ICP using this PRD as input. Key focus areas:

- Implement the modular Python architecture (search_grid.py, places_client.py, details_enricher.py, dedupe.py, export.py)
- Design robust Google Places API integration using Text Search + Place Details with rate limiting and error handling
- Create comprehensive configuration management system using JSON with user-friendly text-based area names
- Implement hybrid search system combining English place types and Thai keywords for Bangkok metro coverage
- Design data processing pipeline with deduplication and normalization
- Create dual CSV output generation (Master CSV + Lookalike-ready CSV)

The system must process 20,000-30,000 contacts per day and complete 1,000 contact collection in under 1 hour. All stories are sized for AI agent execution and include comprehensive acceptance criteria."

