# Design Document: DRISHYA AI

## Overview

DRISHYA AI is a cloud-native web application that transforms written scripts into visual storyboards using generative AI. The system employs a microservices architecture to handle script analysis, scene breakdown, and AI-powered image generation while providing a responsive user interface for content creators.

The design leverages modern NLP techniques for script understanding, state-of-the-art generative AI models for visual creation, and scalable cloud infrastructure to support multiple concurrent users. The system prioritizes user experience through real-time progress tracking, iterative refinement capabilities, and professional-quality export options.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        UI[Web Interface]
    end
    
    subgraph "API Gateway"
        GW[API Gateway/Load Balancer]
    end
    
    subgraph "Microservices Layer"
        SA[Script Analysis Service]
        SG[Scene Generation Service]
        VG[Visual Generation Service]
        SM[Storyboard Management Service]
        US[User Session Service]
    end
    
    subgraph "AI/ML Layer"
        NLP[NLP Processing Engine]
        IMG[Image Generation Engine]
    end
    
    subgraph "Data Layer"
        DB[(Primary Database)]
        FS[File Storage]
        CACHE[Redis Cache]
    end
    
    UI --> GW
    GW --> SA
    GW --> SG
    GW --> VG
    GW --> SM
    GW --> US
    
    SA --> NLP
    SG --> NLP
    VG --> IMG
    
    SA --> DB
    SG --> DB
    VG --> FS
    SM --> DB
    SM --> FS
    US --> CACHE
```

### Service Architecture Pattern

The system follows a microservices architecture with the following principles:
- **Service Independence**: Each service can be developed, deployed, and scaled independently
- **API-First Design**: All inter-service communication occurs through well-defined REST APIs
- **Event-Driven Communication**: Asynchronous processing for long-running AI operations
- **Stateless Services**: Services maintain no session state, enabling horizontal scaling
- **Circuit Breaker Pattern**: Fault tolerance for external AI service dependencies

### Technology Stack

**Frontend**: React.js with TypeScript for type safety and component reusability
**Backend Services**: Node.js with Express.js for lightweight, fast API development
**Database**: PostgreSQL for structured data with JSONB for flexible schema elements
**File Storage**: AWS S3 or equivalent for generated images and exported storyboards
**Caching**: Redis for session management and frequently accessed data
**Message Queue**: AWS SQS or RabbitMQ for asynchronous processing
**Container Orchestration**: Docker with Kubernetes for scalable deployment

## Components and Interfaces

### Script Analysis Service

**Responsibilities:**
- Parse and validate input script text
- Extract narrative elements (dialogue, action, scene descriptions)
- Identify characters, locations, and emotional context
- Handle multiple script formats (screenplay, prose, outline)

**Key Interfaces:**
```typescript
interface ScriptAnalysisRequest {
  scriptText: string;
  userId: string;
  projectId: string;
  format?: 'screenplay' | 'prose' | 'outline';
}

interface ScriptAnalysisResponse {
  analysisId: string;
  elements: NarrativeElement[];
  characters: Character[];
  locations: Location[];
  metadata: ScriptMetadata;
}

interface NarrativeElement {
  type: 'dialogue' | 'action' | 'scene_header' | 'transition';
  content: string;
  characters?: string[];
  location?: string;
  emotionalTone?: string;
  sequenceNumber: number;
}
```

**NLP Processing Integration:**
- Utilizes transformer-based models for text understanding
- Implements named entity recognition for character and location extraction
- Applies sentiment analysis for emotional context identification
- Supports multiple languages with configurable language detection

### Scene Generation Service

**Responsibilities:**
- Break analyzed scripts into cinematic scenes and shots
- Apply filmmaking conventions for shot selection
- Maintain narrative continuity and pacing
- Generate shot descriptions for visual generation

**Key Interfaces:**
```typescript
interface SceneGenerationRequest {
  analysisId: string;
  narrativeElements: NarrativeElement[];
  stylePreferences?: FilmingStyle;
}

interface SceneGenerationResponse {
  scenes: Scene[];
  totalShots: number;
  estimatedDuration: number;
}

interface Scene {
  sceneId: string;
  location: string;
  timeOfDay: string;
  shots: Shot[];
  narrativeContext: string;
}

interface Shot {
  shotId: string;
  type: 'wide' | 'medium' | 'close-up' | 'extreme-close-up' | 'over-shoulder';
  angle: 'eye-level' | 'high' | 'low' | 'dutch';
  movement: 'static' | 'pan' | 'tilt' | 'zoom' | 'dolly';
  description: string;
  characters: string[];
  duration: number;
}
```

**Cinematic Logic Engine:**
- Implements industry-standard shot progression rules
- Considers emotional beats for appropriate shot selection
- Maintains 180-degree rule and continuity principles
- Adapts to different genres and storytelling styles

### Visual Generation Service

**Responsibilities:**
- Generate storyboard images from shot descriptions
- Maintain visual consistency across panels
- Handle regeneration requests with style preservation
- Manage AI model interactions and fallback strategies

**Key Interfaces:**
```typescript
interface VisualGenerationRequest {
  shotId: string;
  description: string;
  styleGuide: VisualStyle;
  characterReferences?: CharacterReference[];
  previousShots?: string[]; // For consistency
}

interface VisualGenerationResponse {
  imageId: string;
  imageUrl: string;
  generationMetadata: GenerationMetadata;
  alternativeVersions?: string[];
}

interface VisualStyle {
  artStyle: 'realistic' | 'sketch' | 'comic' | 'cinematic';
  colorPalette: 'full-color' | 'monochrome' | 'sepia';
  aspectRatio: '16:9' | '4:3' | '2.35:1';
  quality: 'draft' | 'standard' | 'high';
}
```

**AI Integration Strategy:**
- Primary: Stable Diffusion for open-source flexibility and customization
- Secondary: DALL-E 3 API for high-quality fallback generation
- Tertiary: Midjourney API for artistic style options
- Implements prompt engineering techniques for consistent character appearance
- Uses ControlNet for maintaining composition and layout consistency

### Storyboard Management Service

**Responsibilities:**
- Orchestrate the complete storyboard creation workflow
- Manage project state and user sessions
- Handle export generation in multiple formats
- Provide project versioning and collaboration features

**Key Interfaces:**
```typescript
interface StoryboardProject {
  projectId: string;
  userId: string;
  title: string;
  originalScript: string;
  scenes: Scene[];
  generatedImages: GeneratedImage[];
  exportHistory: Export[];
  createdAt: Date;
  updatedAt: Date;
}

interface ExportRequest {
  projectId: string;
  format: 'pdf' | 'image-sequence' | 'presentation' | 'video-preview';
  options: ExportOptions;
}

interface ExportOptions {
  includeAnnotations: boolean;
  imageQuality: 'web' | 'print' | 'high-res';
  layout: 'grid' | 'sequential' | 'presentation';
  customBranding?: BrandingOptions;
}
```

### User Session Service

**Responsibilities:**
- Manage user authentication and authorization
- Track project access and permissions
- Handle session state and progress tracking
- Implement usage quotas and billing integration

## Data Models

### Core Data Schema

```sql
-- Users and Authentication
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(100) UNIQUE NOT NULL,
    subscription_tier VARCHAR(50) DEFAULT 'free',
    usage_quota JSONB DEFAULT '{"monthly_projects": 3, "images_per_project": 50}',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Projects and Scripts
CREATE TABLE projects (
    project_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(user_id) ON DELETE CASCADE,
    title VARCHAR(255) NOT NULL,
    original_script TEXT NOT NULL,
    script_analysis JSONB,
    scene_breakdown JSONB,
    status VARCHAR(50) DEFAULT 'draft',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Generated Images and Assets
CREATE TABLE generated_images (
    image_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID REFERENCES projects(project_id) ON DELETE CASCADE,
    shot_id VARCHAR(100) NOT NULL,
    image_url VARCHAR(500) NOT NULL,
    generation_prompt TEXT,
    ai_model VARCHAR(100),
    generation_metadata JSONB,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Export History
CREATE TABLE exports (
    export_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID REFERENCES projects(project_id) ON DELETE CASCADE,
    format VARCHAR(50) NOT NULL,
    file_url VARCHAR(500),
    export_options JSONB,
    status VARCHAR(50) DEFAULT 'processing',
    created_at TIMESTAMP DEFAULT NOW()
);
```

### File Storage Structure

```
/storyboards/
├── projects/
│   └── {project_id}/
│       ├── original_script.txt
│       ├── analysis.json
│       └── images/
│           ├── scene_01_shot_01.png
│           ├── scene_01_shot_02.png
│           └── ...
├── exports/
│   └── {project_id}/
│       ├── {export_id}.pdf
│       ├── {export_id}.zip
│       └── ...
└── temp/
    └── processing/
        └── {session_id}/
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining the correctness properties, I need to analyze the acceptance criteria from the requirements to determine which ones are testable as properties.

Based on the prework analysis, the following correctness properties ensure the system behaves correctly across all valid inputs:

### Property 1: Script Parsing Completeness
*For any* valid script input containing narrative elements, the Script_Analyzer should correctly identify and categorize all dialogue, action descriptions, and scene directions while preserving the original sequence and structure.
**Validates: Requirements 1.1, 1.2, 1.5**

### Property 2: Error Handling Graceful Degradation  
*For any* malformed or oversized script input, the DRISHYA_System should handle the error gracefully by providing appropriate feedback and suggested remediation without system failure.
**Validates: Requirements 1.3, 1.4**

### Property 3: Scene Breakdown Consistency
*For any* processed script, the Scene_Generator should identify scene boundaries based on location and time changes, break scenes into appropriate shots, and maintain narrative continuity across all transitions.
**Validates: Requirements 2.1, 2.2, 2.4**

### Property 4: Contextual Shot Selection
*For any* scene with identified emotional context, the Scene_Generator should select shot types that align with cinematic conventions for that emotional tone (e.g., close-ups for intimate moments, wide shots for establishing scenes).
**Validates: Requirements 2.3**

### Property 5: Image Generation Completeness
*For any* defined shot in a scene breakdown, the Visual_Generator should create a corresponding storyboard image that incorporates the character descriptions, setting details, and emotional context from the original script.
**Validates: Requirements 3.1, 3.2**

### Property 6: Visual Consistency Maintenance
*For any* storyboard project, all generated images should maintain visual continuity of characters and settings across panels, and when panels are regenerated, they should remain consistent with adjacent panels.
**Validates: Requirements 3.4, 4.2**

### Property 7: Default Style Consistency
*For any* image generation request without specified visual style, the Visual_Generator should apply the same default storyboard aesthetic consistently across all panels in the project.
**Validates: Requirements 3.3**

### Property 8: Retry and Recovery Behavior
*For any* failed image generation attempt, the DRISHYA_System should retry with adjusted parameters and notify the user appropriately if all retry attempts are unsuccessful.
**Validates: Requirements 3.5**

### Property 9: Panel Modification Workflow
*For any* selected storyboard panel, the Storyboard_Manager should provide regeneration options, preserve original versions for comparison, and immediately update the storyboard sequence when modifications are made.
**Validates: Requirements 4.1, 4.4, 4.5**

### Property 10: User Feedback Integration
*For any* panel regeneration request with additional user description, the Visual_Generator should incorporate the specified details into the new version while maintaining overall project consistency.
**Validates: Requirements 4.3**

### Property 11: Export Completeness
*For any* completed storyboard, the export functionality should provide multiple format options and include all panel images, scene descriptions, shot notes, and custom annotations in the generated output while maintaining professional image quality.
**Validates: Requirements 5.1, 5.2, 5.3, 5.4**

### Property 12: Export Processing Reliability
*For any* export request, the DRISHYA_System should process it within reasonable time limits and notify the user upon completion or failure.
**Validates: Requirements 5.5**

### Property 13: Progress Tracking Accuracy
*For any* processing operation in progress, the User_Interface should display real-time progress indicators that accurately reflect the current processing state and provide reasonable completion time estimates.
**Validates: Requirements 6.2**

### Property 14: Responsive UI Functionality
*For any* device type (desktop or tablet), the User_Interface should provide responsive design that maintains full functionality and proper display of storyboard panels with navigation controls.
**Validates: Requirements 6.3, 6.4**

### Property 15: Error Message Clarity
*For any* system error condition, the User_Interface should display clear, actionable error messages that guide users toward resolution without exposing technical implementation details.
**Validates: Requirements 6.5**

### Property 16: Concurrent Processing Performance
*For any* number of simultaneous user requests up to system capacity, the DRISHYA_System should process them without significant performance degradation and complete storyboard generation within acceptable time limits.
**Validates: Requirements 7.1, 7.2**

### Property 17: Resource Management and Queuing
*For any* system load condition, the DRISHYA_System should implement proper resource management to prevent overload and queue requests with appropriate user notification when capacity is reached.
**Validates: Requirements 7.3, 7.4**

### Property 18: Data Persistence and Recovery
*For any* user session or project data, the DRISHYA_System should maintain persistence across system restarts and provide recovery capabilities, while securely storing all project data in cloud storage.
**Validates: Requirements 7.5, 8.1**

### Property 19: User Data Access and Management
*For any* returning user, the DRISHYA_System should provide access to their previous projects and storyboards, implement appropriate backup and recovery mechanisms, and allow complete data deletion while maintaining system integrity.
**Validates: Requirements 8.2, 8.3, 8.4**

### Property 20: Privacy and Data Control
*For any* user data operation, the DRISHYA_System should comply with data privacy regulations and provide users with appropriate control over their personal data and projects.
**Validates: Requirements 8.5**

## Error Handling

### Error Categories and Strategies

**Input Validation Errors:**
- Invalid script formats: Graceful parsing with user feedback
- Oversized inputs: Clear size limits with segmentation suggestions  
- Empty or malformed content: Helpful error messages with examples

**AI Service Errors:**
- Image generation failures: Automatic retry with parameter adjustment
- NLP processing errors: Fallback to simpler parsing methods
- Service timeouts: Queue management with user notification

**System Resource Errors:**
- Memory limitations: Automatic scaling and request queuing
- Storage failures: Redundant backup systems and recovery procedures
- Network issues: Circuit breaker pattern with graceful degradation

**User Experience Errors:**
- Session timeouts: Automatic save and recovery mechanisms
- Browser compatibility: Progressive enhancement and fallback options
- Network connectivity: Offline capability for viewing existing projects

### Error Recovery Mechanisms

```typescript
interface ErrorRecoveryStrategy {
  errorType: string;
  retryAttempts: number;
  backoffStrategy: 'exponential' | 'linear' | 'fixed';
  fallbackAction: string;
  userNotification: NotificationLevel;
}

enum NotificationLevel {
  SILENT = 'silent',           // Log only, no user notification
  INFO = 'info',              // Informational message
  WARNING = 'warning',        // Warning with suggested action
  ERROR = 'error',            // Error requiring user attention
  CRITICAL = 'critical'       // System-level error
}
```

## Testing Strategy

### Dual Testing Approach

The DRISHYA AI system requires comprehensive testing through both unit tests and property-based tests to ensure correctness and reliability:

**Unit Tests** focus on:
- Specific examples of script parsing with known inputs and expected outputs
- Integration points between microservices
- Edge cases in AI model responses and error conditions
- User interface component behavior with mock data
- Database operations and data integrity checks

**Property-Based Tests** focus on:
- Universal properties that hold across all valid script inputs
- Visual consistency maintenance across different storyboard configurations
- System behavior under various load conditions and concurrent usage
- Data persistence and recovery across different failure scenarios
- Export functionality across different content types and formats

### Property-Based Testing Configuration

**Testing Framework**: Fast-check for JavaScript/TypeScript property-based testing
**Test Execution**: Minimum 100 iterations per property test to ensure comprehensive coverage
**Test Tagging**: Each property test must reference its corresponding design document property

**Tag Format**: `Feature: drishya-ai, Property {number}: {property_text}`

**Example Property Test Structure**:
```typescript
// Feature: drishya-ai, Property 1: Script Parsing Completeness
describe('Script Analysis Properties', () => {
  it('should parse and categorize all narrative elements while preserving sequence', 
    fc.property(
      fc.scriptGenerator(), // Custom generator for valid scripts
      (script) => {
        const result = scriptAnalyzer.parse(script);
        
        // Verify all elements are identified and categorized
        expect(result.elements.length).toBeGreaterThan(0);
        expect(result.elements.every(el => 
          ['dialogue', 'action', 'scene_header', 'transition'].includes(el.type)
        )).toBe(true);
        
        // Verify sequence preservation
        expect(result.elements.map(el => el.sequenceNumber))
          .toEqual([...Array(result.elements.length).keys()]);
      }
    )
  );
});
```

### Integration Testing Strategy

**API Contract Testing**: Verify all microservice interfaces maintain backward compatibility
**End-to-End Workflows**: Test complete script-to-storyboard generation pipelines
**Performance Testing**: Validate system behavior under expected and peak load conditions
**Security Testing**: Ensure proper authentication, authorization, and data protection
**Accessibility Testing**: Verify compliance with WCAG guidelines for inclusive design

### Continuous Testing Pipeline

**Pre-commit Hooks**: Run unit tests and linting before code commits
**CI/CD Integration**: Automated test execution on all pull requests and deployments
**Staging Environment**: Full system testing with production-like data and load
**Production Monitoring**: Real-time error tracking and performance metrics
**A/B Testing**: Gradual rollout of new features with performance comparison