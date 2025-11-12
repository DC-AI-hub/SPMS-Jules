# Implementation Plan

[Overview]
Update the backend/ProjectBrief.md document to accurately reflect the current system state after removal of timecard, holiday, and calendar view functionality.

The SPMS backend has undergone significant simplification with the removal of timecard tracking, holiday management, and calendar view features. This implementation plan outlines the comprehensive updates needed to the ProjectBrief.md documentation to accurately represent the current system architecture, focusing on the remaining core modules: identity management, process management, project/task management, and system operations. The documentation must be updated to remove all references to the removed functionality while preserving the accurate description of the current system capabilities.

[Types]  
No new type definitions required, only removal of obsolete type references.

The current system maintains the following entity types that remain valid:
- ProjectEntity: Basic project information with custom fields support
- TaskEntity: Basic task information linked to projects
- User, Role, Company, Department, Division: Identity management entities
- ProcessDefinition, ProcessInstance, FormDefinition, FormInstance: Process management entities
- SystemStatistics, SystemConfig, MenuEntity: System management entities

Types to be removed from documentation:
- TimecardEntry, TimecardMonthlyData, TimecardMonthlyStaging, HolidayEntity

[Files]
Single file modification to update the ProjectBrief.md documentation.

Detailed breakdown:
- backend/ProjectBrief.md: Complete rewrite to remove all timecard, holiday, and calendar view references while accurately describing current functionality

[Functions]
Documentation updates only, no functional code changes required.

Detailed breakdown:
- Remove all timecard-related API endpoint descriptions (GET/POST /timecards, /timecard-monthlies/*)
- Remove all holiday-related API endpoint descriptions (POST/DELETE/GET /holidays)
- Remove AI timecard parsing function descriptions
- Update project management API descriptions to reflect current endpoints only
- Remove timecard submission workflow sequence diagram
- Update process management API descriptions to current state

[Classes]
Documentation updates for class descriptions only.

Detailed breakdown:
- Remove TimecardEntry, TimecardMonthlyData, TimecardMonthlyStaging, HolidayEntity class descriptions
- Update ProjectEntity and TaskEntity descriptions to reflect current fields only
- Maintain all identity management, process management, and system management class descriptions

[Dependencies]
No dependency changes required.

The current dependency stack remains unchanged:
- Spring Boot 3.4.5 with Spring Security OAuth2
- Flowable 7.1.0 for BPMN processes
- PostgreSQL with JPA/Hibernate
- Quartz for scheduling
- Springdoc OpenAPI for documentation

[Testing]
Documentation validation only.

Test file requirements:
- Manual verification that all removed functionality references are eliminated
- Validation that remaining functionality descriptions are accurate
- Cross-reference with actual codebase to ensure documentation accuracy

[Implementation Order]
Sequential documentation update process to ensure comprehensive coverage.

Numbered steps showing the logical order of changes to minimize conflicts and ensure successful integration:
1. Remove all timecard-related content from API Endpoint Summary section
2. Remove all holiday-related content from API Endpoint Summary section  
3. Remove timecard and holiday entities from Database Schema Overview
4. Remove Timecard Submission Flow sequence diagram
5. Update Project Management Entities section to current state
6. Remove all references to calendar view functionality
7. Update System Overview to reflect simplified architecture
8. Validate documentation against actual codebase
9. Final review and cleanup of any remaining obsolete references
