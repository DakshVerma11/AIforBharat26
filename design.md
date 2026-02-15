# Design Document: Ad-Apt India

## Overview

Ad-Apt India is built on a modern serverless architecture leveraging AWS services and AI capabilities to deliver hyper-local marketing content generation at scale. The system uses Amazon Bedrock for multimodal AI generation, AWS Step Functions for orchestration, and integrates with Bhashini APIs for authentic Indic language support. The architecture is designed for 2026 standards with emphasis on scalability, cost-efficiency, and cultural intelligence.

### Architecture Philosophy

- **Serverless-First**: Zero infrastructure management, pay-per-use pricing, automatic scaling
- **AI-Native**: Leverage foundation models (Claude 3.5 Sonnet, Nova Canvas) for intelligent content generation
- **Cultural Intelligence**: Deep integration with regional data sources and language APIs
- **Security by Design**: Guardrails and content filtering at every generation step
- **Event-Driven**: Asynchronous processing with state management for complex workflows

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        Web[Web Application]
        Mobile[Mobile App]
    end
    
    subgraph "API Layer"
        APIGW[API Gateway]
        Auth[Amazon Cognito]
    end
    
    subgraph "Orchestration Layer"
        SF[Step Functions State Machine]
        Lambda1[Upload Handler]
        Lambda2[Analysis Lambda]
        Lambda3[Generation Lambda]
        Lambda4[Export Lambda]
    end
    
    subgraph "AI/ML Layer"
        Rekognition[Amazon Rekognition]
        Bedrock[Amazon Bedrock]
        Claude[Claude 3.5 Sonnet]
        Nova[Nova Canvas]
        Guardrails[Bedrock Guardrails]
    end
    
    subgraph "Data Layer"
        S3[Amazon S3]
        DynamoDB[DynamoDB]
        Cultural[Cultural Mapping DB]
    end
    
    subgraph "External Services"
        Bhashini[Bhashini API]
    end
    
    Web --> APIGW
    Mobile --> APIGW
    APIGW --> Auth
    APIGW --> Lambda1
    Lambda1 --> SF
    SF --> Lambda2
    SF --> Lambda3
    SF --> Lambda4
    Lambda2 --> Rekognition
    Lambda2 --> Bedrock
    Lambda3 --> Claude
    Lambda3 --> Nova
    Lambda3 --> Guardrails
    Lambda3 --> Bhashini
    Bedrock --> Claude
    Bedrock --> Nova
    Lambda1 --> S3
    Lambda2 --> DynamoDB
    Lambda3 --> S3
    Lambda4 --> S3
    Lambda2 --> Cultural
    Lambda3 --> Cultural
```

### Component Interaction Flow

```mermaid
sequenceDiagram
    participant User
    participant API Gateway
    participant Upload Lambda
    participant Step Functions
    participant Analysis Lambda
    participant Rekognition
    participant Generation Lambda
    participant Bedrock
    participant Bhashini
    participant S3
    participant DynamoDB
    
    User->>API Gateway: Upload product image + context
    API Gateway->>Upload Lambda: Process request
    Upload Lambda->>S3: Store original image
    Upload Lambda->>Step Functions: Start workflow
    
    Step Functions->>Analysis Lambda: Analyze image
    Analysis Lambda->>Rekognition: Detect objects/labels
    Analysis Lambda->>Bedrock: Extract visual attributes
    Analysis Lambda->>DynamoDB: Store analysis results
    Analysis Lambda->>Step Functions: Return analysis
    
    Step Functions->>Generation Lambda: Generate content (parallel)
    
    par Reel Script Generation
        Generation Lambda->>Bedrock: Claude 3.5 Sonnet prompt
        Bedrock->>Generation Lambda: Script in English
        Generation Lambda->>Bhashini: Translate to regional language
        Bhashini->>Generation Lambda: Localized script
    and WhatsApp Poster Generation
        Generation Lambda->>Bedrock: Nova Canvas prompt
        Bedrock->>Generation Lambda: Generated posters (3x)
    and SEO Caption Generation
        Generation Lambda->>Bedrock: Claude 3.5 Sonnet prompt
        Bedrock->>Generation Lambda: Captions (5x)
    end
    
    Generation Lambda->>S3: Store all generated assets
    Generation Lambda->>DynamoDB: Update marketing kit record
    Generation Lambda->>Step Functions: Complete
    
    Step Functions->>API Gateway: Workflow complete
    API Gateway->>User: Return marketing kit URLs
```

## Components and Interfaces

### 1. API Gateway Layer

**Amazon API Gateway (REST API)**

The API Gateway serves as the single entry point for all client requests, providing:

- RESTful endpoints for image upload, workflow status, and content retrieval
- Request validation and throttling (1000 requests/second per user)
- CORS configuration for web and mobile clients
- Integration with Amazon Cognito for authentication
- CloudWatch logging for monitoring and debugging

**Key Endpoints:**
- `POST /api/v1/upload` - Upload product image and initiate workflow
- `POST /api/v1/context` - Submit region and festival selection
- `GET /api/v1/status/{workflowId}` - Check workflow execution status
- `GET /api/v1/kit/{kitId}` - Retrieve generated marketing kit
- `POST /api/v1/regenerate` - Regenerate specific kit components
- `GET /api/v1/export/{kitId}` - Export marketing kit as ZIP

**Authentication:**
- Amazon Cognito User Pools for user management
- JWT tokens for API authorization
- OAuth 2.0 support for social login integration

### 2. Orchestration Layer

**AWS Step Functions State Machine**

The core orchestration engine manages the multi-step workflow with error handling, retries, and parallel execution.

**State Machine Definition:**

```json
{
  "Comment": "Ad-Apt India Marketing Kit Generation Workflow",
  "StartAt": "ValidateInput",
  "States": {
    "ValidateInput": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGION:ACCOUNT:function:ValidateInput",
      "Next": "AnalyzeImage",
      "Catch": [{
        "ErrorEquals": ["ValidationError"],
        "Next": "HandleError"
      }]
    },
    "AnalyzeImage": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGION:ACCOUNT:function:AnalyzeImage",
      "TimeoutSeconds": 30,
      "Retry": [{
        "ErrorEquals": ["ServiceException"],
        "MaxAttempts": 2
      }],
      "Next": "MapCulturalContext"
    },
    "MapCulturalContext": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGION:ACCOUNT:function:MapCulturalContext",
      "Next": "GenerateContent"
    },
    "GenerateContent": {
      "Type": "Parallel",
      "Branches": [
        {
          "StartAt": "GenerateReelScript",
          "States": {
            "GenerateReelScript": {
              "Type": "Task",
              "Resource": "arn:aws:lambda:REGION:ACCOUNT:function:GenerateReel",
              "End": true
            }
          }
        },
        {
          "StartAt": "GeneratePosters",
          "States": {
            "GeneratePosters": {
              "Type": "Task",
              "Resource": "arn:aws:lambda:REGION:ACCOUNT:function:GeneratePosters",
              "End": true
            }
          }
        },
        {
          "StartAt": "GenerateCaptions",
          "States": {
            "GenerateCaptions": {
              "Type": "Task",
              "Resource": "arn:aws:lambda:REGION:ACCOUNT:function:GenerateCaptions",
              "End": true
            }
          }
        }
      ],
      "Next": "AssembleKit"
    },
    "AssembleKit": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGION:ACCOUNT:function:AssembleKit",
      "End": true
    },
    "HandleError": {
      "Type": "Fail",
      "Error": "WorkflowFailed",
      "Cause": "Content generation workflow failed"
    }
  }
}
```

**Lambda Functions:**

1. **Upload Handler Lambda**
   - Runtime: Python 3.12
   - Memory: 512 MB
   - Timeout: 30 seconds
   - Responsibilities: Validate image, upload to S3, initiate Step Functions

2. **Analysis Lambda**
   - Runtime: Python 3.12
   - Memory: 1024 MB
   - Timeout: 30 seconds
   - Responsibilities: Call Rekognition, invoke Bedrock for visual analysis, store results

3. **Cultural Mapping Lambda**
   - Runtime: Python 3.12
   - Memory: 512 MB
   - Timeout: 10 seconds
   - Responsibilities: Query cultural database, map themes to visual attributes

4. **Generation Lambda (Reel/Posters/Captions)**
   - Runtime: Python 3.12
   - Memory: 2048 MB
   - Timeout: 90 seconds
   - Responsibilities: Invoke Bedrock models, apply guardrails, call Bhashini API

5. **Assembly Lambda**
   - Runtime: Python 3.12
   - Memory: 512 MB
   - Timeout: 20 seconds
   - Responsibilities: Combine all assets, create metadata, update DynamoDB

### 3. AI/ML Layer

**Amazon Bedrock Integration**

Amazon Bedrock provides access to foundation models through a unified API with built-in security and compliance.

**Model Selection:**

1. **Claude 3.5 Sonnet** (anthropic.claude-3-5-sonnet-20241022-v2:0)
   - Use Case: Cultural reasoning, script generation, caption writing
   - Strengths: Superior language understanding, cultural context awareness, creative writing
   - Configuration: Temperature 0.7, Max tokens 2048

2. **Nova Canvas** (amazon.nova-canvas-v1:0)
   - Use Case: Image-to-image generation for WhatsApp posters
   - Strengths: High-fidelity visual generation, style transfer, composition control
   - Configuration: Image strength 0.7, CFG scale 7.0

**Amazon Rekognition**

Used for initial image analysis to extract:
- Object detection (product category identification)
- Label detection (visual attributes, context)
- Image properties (dominant colors, quality assessment)
- Text detection (if product has text/branding)

**Bedrock Guardrails Configuration**

Guardrails ensure generated content is culturally appropriate and brand-safe:

```python
guardrail_config = {
    "guardrailIdentifier": "ad-apt-india-guardrail",
    "guardrailVersion": "1",
    "contentFilters": [
        {
            "type": "HATE",
            "inputStrength": "HIGH",
            "outputStrength": "HIGH"
        },
        {
            "type": "VIOLENCE",
            "inputStrength": "HIGH",
            "outputStrength": "HIGH"
        },
        {
            "type": "SEXUAL",
            "inputStrength": "HIGH",
            "outputStrength": "HIGH"
        }
    ],
    "deniedTopics": [
        {
            "name": "Political Content",
            "definition": "Content related to political parties, elections, or political figures"
        },
        {
            "name": "Religious Controversy",
            "definition": "Content that could be seen as disrespectful to any religion"
        }
    ],
    "wordFilters": [
        {
            "type": "PROFANITY",
            "action": "BLOCK"
        }
    ],
    "sensitiveInformationFilters": [
        {
            "type": "EMAIL",
            "action": "ANONYMIZE"
        },
        {
            "type": "PHONE",
            "action": "ANONYMIZE"
        }
    ]
}
```

### 4. External Integration Layer

**Bhashini API Integration**

Bhashini (India's National Language Translation Mission) provides authentic Indic language translation:

- **Endpoint**: https://bhashini.gov.in/ulca/apis
- **Supported Languages**: 22 scheduled Indian languages
- **Use Cases**: 
  - Translate Reel scripts from English to regional languages
  - Localize captions and marketing copy
  - Ensure cultural idioms and phrases are authentic

**Integration Pattern:**

```python
async def translate_with_bhashini(text, source_lang, target_lang):
    """
    Translate text using Bhashini API with fallback to Bedrock
    """
    try:
        response = await bhashini_client.translate(
            text=text,
            source_language=source_lang,
            target_language=target_lang,
            domain="marketing"
        )
        return response.translated_text
    except BhashiniAPIError:
        # Fallback to Bedrock for translation
        return await bedrock_translate(text, target_lang)
```

**API Authentication:**
- API Key stored in AWS Secrets Manager
- Automatic key rotation every 90 days
- Rate limiting: 1000 requests/minute

### 5. Data Layer

**Amazon S3 Storage Architecture**

```
ad-apt-india-assets/
├── uploads/
│   └── {userId}/
│       └── {timestamp}-{imageId}.jpg
├── analyzed/
│   └── {userId}/
│       └── {imageId}/
│           ├── metadata.json
│           └── analysis.json
├── generated/
│   └── {kitId}/
│       ├── reel-script.txt
│       ├── poster-1.png
│       ├── poster-2.png
│       ├── poster-3.png
│       └── captions.json
└── exports/
    └── {kitId}/
        └── marketing-kit.zip
```

**S3 Configuration:**
- Lifecycle policies: Move to S3 Intelligent-Tiering after 30 days
- Versioning enabled for generated assets
- Server-side encryption (SSE-S3)
- CloudFront CDN for fast content delivery
- Presigned URLs for secure temporary access (15-minute expiry)

**Amazon DynamoDB Tables**

1. **Users Table**
```
Table: ad-apt-india-users
Partition Key: userId (String)
Attributes:
  - email (String)
  - createdAt (Number)
  - subscription (String)
  - preferences (Map)
  - totalKitsGenerated (Number)
```

2. **Marketing Kits Table**
```
Table: ad-apt-india-kits
Partition Key: kitId (String)
Sort Key: createdAt (Number)
GSI: userId-createdAt-index
Attributes:
  - userId (String)
  - productImageUrl (String)
  - region (String)
  - festival (String)
  - status (String) // pending, processing, completed, failed
  - analysisResults (Map)
  - generatedAssets (Map)
  - culturalTheme (Map)
  - workflowExecutionArn (String)
```

3. **Cultural Mapping Table**
```
Table: ad-apt-india-cultural-data
Partition Key: region (String)
Sort Key: festival (String)
Attributes:
  - visualThemes (List)
  - colorPalette (List)
  - culturalSymbols (List)
  - language (String)
  - designPatterns (List)
  - keywords (List)
  - samplePrompts (Map)
```

4. **Workflow Executions Table**
```
Table: ad-apt-india-workflows
Partition Key: workflowId (String)
Attributes:
  - kitId (String)
  - status (String)
  - startTime (Number)
  - endTime (Number)
  - steps (List)
  - errors (List)
```

**DynamoDB Configuration:**
- On-demand billing mode for variable workloads
- Point-in-time recovery enabled
- DynamoDB Streams for audit logging
- TTL on workflow executions (90 days)

## Data Models

### Product Analysis Model

```python
class ProductAnalysis:
    """
    Represents the analyzed attributes of a product image
    """
    image_id: str
    user_id: str
    timestamp: int
    
    # Rekognition results
    detected_labels: List[Label]
    dominant_colors: List[Color]
    image_quality: ImageQuality
    detected_text: Optional[List[TextDetection]]
    
    # Bedrock analysis
    product_category: str  # e.g., "jewelry", "clothing", "food"
    visual_aesthetic: str  # e.g., "traditional", "modern", "luxury"
    style_attributes: List[str]  # e.g., ["handcrafted", "minimalist"]
    color_mood: str  # e.g., "warm", "cool", "vibrant"
    
    # Confidence scores
    category_confidence: float
    aesthetic_confidence: float

class Label:
    name: str
    confidence: float
    instances: List[BoundingBox]

class Color:
    hex_code: str
    rgb: Tuple[int, int, int]
    percentage: float
    name: str  # e.g., "crimson", "gold"
```

### Cultural Context Model

```python
class CulturalContext:
    """
    Represents the cultural mapping for a region and festival
    """
    region: str  # e.g., "Kerala", "Maharashtra"
    festival: str  # e.g., "Onam", "Diwali"
    language: str  # e.g., "Malayalam", "Marathi"
    language_code: str  # ISO 639-1 code
    
    # Visual theme attributes
    color_palette: List[Color]
    primary_colors: List[str]
    accent_colors: List[str]
    
    # Cultural symbols and motifs
    symbols: List[Symbol]
    design_patterns: List[DesignPattern]
    traditional_elements: List[str]
    
    # Content guidelines
    tone: str  # e.g., "festive", "respectful", "celebratory"
    keywords: List[str]
    hashtags: List[str]
    cultural_references: List[str]
    
    # Timing and context
    festival_date: str
    festival_duration: int  # days
    peak_shopping_days: List[int]

class Symbol:
    name: str
    description: str
    image_url: str
    usage_context: str

class DesignPattern:
    name: str  # e.g., "Madhubani", "Warli", "Pookalam"
    origin: str
    characteristics: List[str]
    reference_images: List[str]
```

### Marketing Kit Model

```python
class MarketingKit:
    """
    Complete marketing kit with all generated assets
    """
    kit_id: str
    user_id: str
    created_at: int
    updated_at: int
    status: KitStatus  # pending, processing, completed, failed
    
    # Input context
    product_analysis: ProductAnalysis
    cultural_context: CulturalContext
    
    # Generated content
    reel_script: ReelScript
    whatsapp_posters: List[WhatsAppPoster]  # exactly 3
    seo_captions: List[SEOCaption]  # exactly 5
    
    # Metadata
    generation_time_ms: int
    workflow_execution_arn: str
    s3_export_url: Optional[str]

class ReelScript:
    script_id: str
    language: str
    duration_seconds: int  # 15-30
    scenes: List[Scene]
    full_text: str
    translation_source: str  # "bhashini" or "bedrock"
    
class Scene:
    scene_number: int
    duration_seconds: int
    dialogue: str
    visual_description: str
    camera_angle: Optional[str]
    transition: Optional[str]

class WhatsAppPoster:
    poster_id: str
    image_url: str
    s3_key: str
    dimensions: Tuple[int, int]  # (width, height)
    format: str  # "status" (1080x1920) or "chat" (1200x1200)
    
    # Generation parameters
    prompt: str
    cultural_elements: List[str]
    color_scheme: List[str]
    text_overlays: List[TextOverlay]
    
    # Bedrock metadata
    model_id: str
    generation_config: Dict
    seed: int

class TextOverlay:
    text: str
    language: str
    position: str  # "top", "center", "bottom"
    font_style: str
    color: str

class SEOCaption:
    caption_id: str
    text: str
    language: str  # "en" or regional language code
    character_count: int
    
    # SEO elements
    hashtags: List[str]
    keywords: List[str]
    call_to_action: str
    emoji_usage: List[str]
    
    # Platform optimization
    platform: str  # "instagram", "facebook", "twitter"
    optimal_posting_time: Optional[str]
```

### Prompt Engineering Models

```python
class PromptTemplate:
    """
    Templates for generating prompts for Bedrock models
    """
    template_id: str
    model_type: str  # "claude" or "nova"
    use_case: str  # "reel_script", "poster", "caption"
    
    system_prompt: str
    user_prompt_template: str
    variables: List[str]
    
    # Generation parameters
    temperature: float
    max_tokens: int
    top_p: float
    
class ReelScriptPrompt:
    """
    Prompt for generating Reel scripts with Claude
    """
    @staticmethod
    def build(product: ProductAnalysis, culture: CulturalContext) -> str:
        return f"""You are a creative marketing copywriter specializing in Indian regional marketing.

Product Context:
- Category: {product.product_category}
- Visual Style: {product.visual_aesthetic}
- Colors: {', '.join([c.name for c in product.dominant_colors])}

Cultural Context:
- Region: {culture.region}
- Festival: {culture.festival}
- Language: {culture.language}
- Cultural Symbols: {', '.join([s.name for s in culture.symbols])}
- Tone: {culture.tone}

Task: Create a 20-second Instagram Reel script that:
1. Opens with a hook related to {culture.festival}
2. Showcases the product naturally within the cultural context
3. Uses {culture.language} cultural references and idioms
4. Ends with a clear call-to-action
5. Includes scene descriptions and timing

Format the output as:
Scene 1 (0-5s): [Visual] [Dialogue]
Scene 2 (5-15s): [Visual] [Dialogue]
Scene 3 (15-20s): [Visual] [Dialogue]

Write in English first (will be translated to {culture.language})."""

class PosterPrompt:
    """
    Prompt for generating WhatsApp posters with Nova Canvas
    """
    @staticmethod
    def build(product: ProductAnalysis, culture: CulturalContext, 
              poster_number: int) -> Dict:
        base_prompt = f"""Transform this product image into a festive {culture.festival} marketing poster for {culture.region}.

Style: {culture.design_patterns[0].name if culture.design_patterns else 'traditional'}
Colors: {', '.join(culture.primary_colors)}
Cultural Elements: {', '.join([s.name for s in culture.symbols[:3]])}
Mood: {culture.tone}

The product should remain clearly visible and central.
Add festive decorative elements around the product.
Include subtle {culture.festival} motifs in the background.
Maintain high visual quality and professional composition."""

        variations = {
            1: "Emphasis on traditional patterns and gold accents",
            2: "Modern minimalist approach with cultural colors",
            3: "Rich, detailed festive background with product highlighted"
        }
        
        return {
            "prompt": f"{base_prompt}\n\nVariation: {variations[poster_number]}",
            "negative_prompt": "low quality, blurry, distorted, watermark, text, logo",
            "image_strength": 0.7,
            "cfg_scale": 7.0
        }
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection

After analyzing all acceptance criteria, I identified the following redundancies to eliminate:

- **Marketing Kit Structure Properties (3.2, 3.3, 3.4)**: These three properties all test the structure of a Marketing Kit (1 reel, 3 posters, 5 captions). These can be combined into a single comprehensive property that validates the complete kit structure.

- **Export Format Properties (7.2, 7.3, 7.5)**: These properties all test export formats and dimensions. They can be combined into a single property that validates all export outputs meet their respective format requirements.

- **Cultural Data Structure Properties (2.3, 2.6, 5.4)**: These properties all test that cultural data contains required fields. They can be combined into a single property about cultural data completeness.

- **Component Regeneration Properties (6.3, 6.5)**: Both test selective regeneration without affecting other components. These are logically the same property applied to different components and can be combined.

### Core Properties

**Property 1: Image Analysis Output Completeness**

*For any* valid product image (JPEG, PNG, or WebP up to 10MB), the Vision_Analyzer should return analysis results containing at least 3 dominant colors, a valid aesthetic classification, and all required attribute fields for user confirmation.

**Validates: Requirements 1.2, 1.3, 1.4, 1.6**

**Property 2: Invalid Image Rejection**

*For any* file that is not a valid image format (not JPEG, PNG, or WebP), the System should reject the upload and return an error message indicating the supported formats.

**Validates: Requirements 1.5**

**Property 3: Festival Data Ordering**

*For any* selected region, the returned festivals should be ordered chronologically by upcoming date, with earlier festivals appearing before later ones.

**Validates: Requirements 2.2**

**Property 4: Cultural Data Completeness**

*For any* valid region and festival combination, the Cultural_Mapper should return complete cultural context including visual themes, color preferences, cultural symbols, design patterns, and preview data.

**Validates: Requirements 2.3, 2.6, 5.4**

**Property 5: Regional Festival Variation**

*For any* festival celebrated in multiple regions (e.g., Diwali), the cultural themes returned for different regions should differ in at least one aspect (colors, symbols, or design patterns), reflecting regional variations.

**Validates: Requirements 2.5**

**Property 6: Marketing Kit Structure Invariant**

*For any* generated Marketing_Kit, it should contain exactly 1 Reel script, exactly 3 WhatsApp_Poster designs, and exactly 5 SEO_Caption variations, regardless of the input product or cultural context.

**Validates: Requirements 3.2, 3.3, 3.4**

**Property 7: Reel Script Structure**

*For any* generated Reel script, it should include dialogue text, scene descriptions, timing information, and the total duration should be between 15 and 30 seconds.

**Validates: Requirements 3.5**

**Property 8: SEO Caption Structure**

*For any* generated SEO caption, it should contain at least one hashtag, at least one keyword, a call-to-action phrase, and text in both English and the regional language.

**Validates: Requirements 3.7**

**Property 9: Region-Language Mapping**

*For any* selected region, the System should automatically determine and return a valid primary language code from the supported set of 10+ Indian languages.

**Validates: Requirements 4.2**

**Property 10: Bilingual Caption Content**

*For any* caption generated with bilingual mode enabled, the caption text should contain identifiable content in both English and the target regional language.

**Validates: Requirements 4.5**

**Property 11: Edit Preservation Invariant**

*For any* Reel script that undergoes text editing, the edited version should preserve the original structure (scene count, timing format, and required fields) while allowing text content changes.

**Validates: Requirements 6.2**

**Property 12: Selective Regeneration Isolation**

*For any* Marketing_Kit component (reel, poster, or caption) that is regenerated individually, all other components in the kit should remain unchanged (same content, same IDs, same timestamps).

**Validates: Requirements 6.3, 6.5**

**Property 13: Edit Persistence Round-Trip**

*For any* Marketing_Kit that is edited and saved, retrieving the kit from storage should return the edited version with all modifications preserved.

**Validates: Requirements 6.6**

**Property 14: Preview Completeness**

*For any* generated Marketing_Kit, the preview response should include all components (reel script, all 3 posters, all 5 captions) with complete metadata before export.

**Validates: Requirements 6.1, 7.1**

**Property 15: Export Format Compliance**

*For any* exported Marketing_Kit, the Reel script should be a valid text or PDF file, WhatsApp_Posters should be PNG or JPEG images with dimensions of either 1080x1920 (status) or 1200x1200 (chat), and the ZIP bundle should contain all components and be a valid archive.

**Validates: Requirements 7.2, 7.3, 7.5, 7.7**

**Property 16: Retry Logic on Failure**

*For any* content generation request that fails, the System should automatically retry up to 2 times before returning an error to the user, with each retry attempt logged.

**Validates: Requirements 8.5**

**Property 17: Poster Readability Standards**

*For any* generated WhatsApp_Poster, the text overlays should meet minimum contrast ratio standards (WCAG AA: 4.5:1 for normal text, 3:1 for large text) to ensure readability.

**Validates: Requirements 9.4**

**Property 18: Cultural Preview Availability**

*For any* region or festival option in the selection interface, hovering or selecting it should return preview data containing example themes, colors, and sample images.

**Validates: Requirements 10.3**

### Edge Cases and Examples

The following acceptance criteria are best validated through specific example tests rather than universal properties:

**Example Test 1: Region List Completeness**
- Verify the region selection interface returns at least 28 Indian states and union territories
- **Validates: Requirements 2.1**

**Example Test 2: Language Support Coverage**
- Verify the System supports at least 10 major Indian languages: Hindi, Bengali, Telugu, Marathi, Tamil, Gujarati, Kannada, Malayalam, Punjabi, Odia
- **Validates: Requirements 4.1**

**Example Test 3: Pan-Indian and Regional Festival Support**
- Verify the System includes pan-Indian festivals (Diwali, Holi, Eid) and region-specific festivals (Onam, Pongal, Bihu, Sankranti)
- **Validates: Requirements 2.4**

**Example Test 4: Sankranti Cultural Mapping**
- Verify that selecting Sankranti festival returns themes including kites, yellow/orange hues, and harvest imagery
- **Validates: Requirements 5.1**

**Example Test 5: Onam Cultural Mapping**
- Verify that selecting Onam festival returns themes including floral patterns (Pookalam), Kerala aesthetics, and gold accents
- **Validates: Requirements 5.2**

**Example Test 6: Diwali Cultural Mapping**
- Verify that selecting Diwali festival returns themes including diyas, rangoli patterns, gold/red colors, and festive lighting
- **Validates: Requirements 5.3**

**Example Test 7: Feedback Mechanism Availability**
- Verify the System provides a feedback mechanism for reporting inappropriate content
- **Validates: Requirements 9.6**

**Example Test 8: First-Time User Tutorial**
- Verify that a first-time user sees a tutorial explaining the workflow
- **Validates: Requirements 10.1**

**Example Test 9: Contextual Help Presence**
- Verify that contextual help tooltips are available at each workflow step
- **Validates: Requirements 10.2**

**Example Test 10: Sample Marketing Kits**
- Verify the System provides sample Marketing_Kits for common use cases
- **Validates: Requirements 10.4**

**Example Test 11: First Completion Tips**
- Verify that completing the first Marketing_Kit triggers tips for social media optimization
- **Validates: Requirements 10.5**

## Error Handling

### Error Categories

**1. Input Validation Errors**

- **Invalid Image Format**: Return HTTP 400 with message listing supported formats (JPEG, PNG, WebP)
- **Image Size Exceeded**: Return HTTP 413 with message indicating 10MB limit
- **Corrupted Image**: Return HTTP 400 with message requesting valid image file
- **Missing Required Fields**: Return HTTP 400 with specific field names that are missing

**2. AI Service Errors**

- **Rekognition Failure**: Retry up to 2 times with exponential backoff (1s, 2s), then return HTTP 503
- **Bedrock Throttling**: Implement exponential backoff with jitter, queue request for retry
- **Bedrock Guardrail Violation**: Return HTTP 400 with sanitized message about content policy
- **Model Timeout**: Cancel request after 90 seconds, retry once, then fail with HTTP 504

**3. External Service Errors**

- **Bhashini API Unavailable**: Fallback to Bedrock translation, log warning
- **Bhashini Rate Limit**: Queue translation request, retry after rate limit window
- **Translation Failure**: Return content in English with warning message to user

**4. Data Layer Errors**

- **S3 Upload Failure**: Retry up to 3 times, then return HTTP 500
- **DynamoDB Write Failure**: Retry with exponential backoff, ensure idempotency with request tokens
- **Cultural Data Not Found**: Return HTTP 404 with message about unsupported region/festival combination
- **Concurrent Modification**: Use optimistic locking with version numbers, retry on conflict

**5. Workflow Orchestration Errors**

- **Step Functions Execution Failure**: Capture error in DynamoDB, send notification, return HTTP 500
- **Lambda Timeout**: Configure dead letter queue (DLQ) for failed invocations, alert on DLQ depth
- **Parallel Branch Failure**: If any branch fails, cancel other branches and fail entire workflow
- **State Machine Quota Exceeded**: Queue workflow for later execution, notify user of delay

### Error Response Format

```json
{
  "error": {
    "code": "INVALID_IMAGE_FORMAT",
    "message": "The uploaded file must be in JPEG, PNG, or WebP format",
    "details": {
      "uploadedFormat": "gif",
      "supportedFormats": ["jpeg", "png", "webp"]
    },
    "requestId": "req_abc123",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

### Retry Strategy

```python
class RetryConfig:
    """
    Exponential backoff retry configuration
    """
    max_attempts: int = 3
    base_delay_ms: int = 1000
    max_delay_ms: int = 10000
    exponential_base: float = 2.0
    jitter: bool = True
    
    retryable_errors = [
        "ServiceUnavailable",
        "ThrottlingException",
        "InternalServerError",
        "RequestTimeout"
    ]
    
    non_retryable_errors = [
        "ValidationException",
        "AccessDeniedException",
        "InvalidParameterException",
        "GuardrailViolation"
    ]

async def retry_with_backoff(func, config: RetryConfig):
    """
    Execute function with exponential backoff retry
    """
    for attempt in range(config.max_attempts):
        try:
            return await func()
        except Exception as e:
            if e.__class__.__name__ in config.non_retryable_errors:
                raise
            
            if attempt == config.max_attempts - 1:
                raise
            
            delay = min(
                config.base_delay_ms * (config.exponential_base ** attempt),
                config.max_delay_ms
            )
            
            if config.jitter:
                delay = delay * (0.5 + random.random() * 0.5)
            
            await asyncio.sleep(delay / 1000)
```

### Circuit Breaker Pattern

For external service calls (Bhashini, Bedrock), implement circuit breaker to prevent cascading failures:

```python
class CircuitBreaker:
    """
    Circuit breaker for external service calls
    """
    def __init__(self, failure_threshold: int = 5, timeout_seconds: int = 60):
        self.failure_threshold = failure_threshold
        self.timeout_seconds = timeout_seconds
        self.failure_count = 0
        self.last_failure_time = None
        self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN
    
    async def call(self, func):
        if self.state == "OPEN":
            if time.time() - self.last_failure_time > self.timeout_seconds:
                self.state = "HALF_OPEN"
            else:
                raise CircuitBreakerOpenError("Service temporarily unavailable")
        
        try:
            result = await func()
            if self.state == "HALF_OPEN":
                self.state = "CLOSED"
                self.failure_count = 0
            return result
        except Exception as e:
            self.failure_count += 1
            self.last_failure_time = time.time()
            
            if self.failure_count >= self.failure_threshold:
                self.state = "OPEN"
            
            raise
```

### Monitoring and Alerting

**CloudWatch Alarms:**
- Lambda error rate > 5% for 5 minutes
- Step Functions execution failures > 10 per hour
- Bedrock throttling events > 100 per minute
- S3 upload failures > 5% for 10 minutes
- DynamoDB write throttling > 50 per minute

**CloudWatch Logs Insights Queries:**
```
# Find all guardrail violations
fields @timestamp, @message
| filter @message like /GuardrailViolation/
| sort @timestamp desc

# Track generation times
fields @timestamp, kitId, generationTimeMs
| filter @message like /MarketingKitGenerated/
| stats avg(generationTimeMs), max(generationTimeMs), count() by bin(5m)

# Monitor error rates by type
fields @timestamp, errorCode
| filter @message like /ERROR/
| stats count() by errorCode
```

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit testing and property-based testing as complementary approaches to ensure comprehensive coverage:

- **Unit Tests**: Validate specific examples, edge cases, error conditions, and integration points between components
- **Property Tests**: Verify universal properties across all inputs through randomized testing with minimum 100 iterations per property

Together, these approaches provide comprehensive coverage where unit tests catch concrete bugs and property tests verify general correctness across the input space.

### Property-Based Testing Framework

**Framework Selection: Hypothesis (Python)**

Hypothesis is the recommended property-based testing library for Python, providing:
- Automatic test case generation and shrinking
- Stateful testing capabilities
- Integration with pytest
- Excellent error reporting with minimal failing examples

**Configuration:**
```python
from hypothesis import given, settings, strategies as st

# Global settings for all property tests
settings.register_profile("ad-apt-india", 
    max_examples=100,  # Minimum 100 iterations per property
    deadline=5000,     # 5 second timeout per example
    print_blob=True    # Print reproduction blob on failure
)
settings.load_profile("ad-apt-india")
```

### Property Test Implementation

Each correctness property from the design document must be implemented as a property-based test with proper tagging:

**Tag Format:** `# Feature: ad-apt-india, Property {number}: {property_text}`

**Example Property Test:**

```python
import pytest
from hypothesis import given, strategies as st
from app.vision_analyzer import analyze_image
from app.models import ProductAnalysis

# Feature: ad-apt-india, Property 1: Image Analysis Output Completeness
@given(
    image=st.sampled_from(['jpeg', 'png', 'webp']).flatmap(
        lambda fmt: st.binary(min_size=1000, max_size=10*1024*1024).map(
            lambda data: create_valid_image(data, fmt)
        )
    )
)
@settings(max_examples=100)
def test_image_analysis_completeness(image):
    """
    For any valid product image (JPEG, PNG, or WebP up to 10MB),
    the Vision_Analyzer should return analysis results containing
    at least 3 dominant colors, a valid aesthetic classification,
    and all required attribute fields.
    """
    result = analyze_image(image)
    
    assert isinstance(result, ProductAnalysis)
    assert len(result.dominant_colors) >= 3
    assert result.visual_aesthetic in ['traditional', 'modern', 'luxury', 'casual']
    assert result.product_category is not None
    assert result.image_id is not None
    assert result.timestamp is not None
    assert 0.0 <= result.category_confidence <= 1.0
    assert 0.0 <= result.aesthetic_confidence <= 1.0

# Feature: ad-apt-india, Property 6: Marketing Kit Structure Invariant
@given(
    product_analysis=st.builds(ProductAnalysis),
    cultural_context=st.builds(CulturalContext)
)
@settings(max_examples=100)
def test_marketing_kit_structure_invariant(product_analysis, cultural_context):
    """
    For any generated Marketing_Kit, it should contain exactly 1 Reel script,
    exactly 3 WhatsApp_Poster designs, and exactly 5 SEO_Caption variations.
    """
    kit = generate_marketing_kit(product_analysis, cultural_context)
    
    assert kit.reel_script is not None
    assert len(kit.whatsapp_posters) == 3
    assert len(kit.seo_captions) == 5
    assert all(isinstance(p, WhatsAppPoster) for p in kit.whatsapp_posters)
    assert all(isinstance(c, SEOCaption) for c in kit.seo_captions)

# Feature: ad-apt-india, Property 13: Edit Persistence Round-Trip
@given(
    kit=st.builds(MarketingKit),
    edited_script=st.text(min_size=50, max_size=500)
)
@settings(max_examples=100)
def test_edit_persistence_round_trip(kit, edited_script):
    """
    For any Marketing_Kit that is edited and saved,
    retrieving the kit from storage should return the edited version
    with all modifications preserved.
    """
    # Edit the reel script
    kit.reel_script.full_text = edited_script
    
    # Save to storage
    save_marketing_kit(kit)
    
    # Retrieve from storage
    retrieved_kit = get_marketing_kit(kit.kit_id)
    
    # Verify edit was persisted
    assert retrieved_kit.reel_script.full_text == edited_script
    assert retrieved_kit.kit_id == kit.kit_id
```

### Custom Hypothesis Strategies

```python
from hypothesis import strategies as st
from app.models import ProductAnalysis, CulturalContext, Color

# Strategy for generating valid colors
@st.composite
def color_strategy(draw):
    r = draw(st.integers(min_value=0, max_value=255))
    g = draw(st.integers(min_value=0, max_value=255))
    b = draw(st.integers(min_value=0, max_value=255))
    return Color(
        hex_code=f"#{r:02x}{g:02x}{b:02x}",
        rgb=(r, g, b),
        percentage=draw(st.floats(min_value=0.0, max_value=100.0)),
        name=draw(st.sampled_from(['red', 'blue', 'green', 'yellow', 'gold']))
    )

# Strategy for generating product analyses
@st.composite
def product_analysis_strategy(draw):
    return ProductAnalysis(
        image_id=draw(st.uuids()).hex,
        user_id=draw(st.uuids()).hex,
        timestamp=draw(st.integers(min_value=1600000000, max_value=2000000000)),
        detected_labels=draw(st.lists(st.builds(Label), min_size=1, max_size=10)),
        dominant_colors=draw(st.lists(color_strategy(), min_size=3, max_size=8)),
        product_category=draw(st.sampled_from(['jewelry', 'clothing', 'food', 'electronics'])),
        visual_aesthetic=draw(st.sampled_from(['traditional', 'modern', 'luxury', 'casual'])),
        category_confidence=draw(st.floats(min_value=0.5, max_value=1.0)),
        aesthetic_confidence=draw(st.floats(min_value=0.5, max_value=1.0))
    )

# Strategy for generating cultural contexts
@st.composite
def cultural_context_strategy(draw):
    region = draw(st.sampled_from(['Kerala', 'Maharashtra', 'Tamil Nadu', 'Gujarat']))
    festivals = {
        'Kerala': ['Onam', 'Vishu'],
        'Maharashtra': ['Diwali', 'Ganesh Chaturthi'],
        'Tamil Nadu': ['Pongal', 'Diwali'],
        'Gujarat': ['Navratri', 'Diwali']
    }
    return CulturalContext(
        region=region,
        festival=draw(st.sampled_from(festivals[region])),
        language=draw(st.sampled_from(['Malayalam', 'Marathi', 'Tamil', 'Gujarati'])),
        color_palette=draw(st.lists(color_strategy(), min_size=3, max_size=6)),
        symbols=draw(st.lists(st.builds(Symbol), min_size=2, max_size=5))
    )
```

### Unit Testing Strategy

Unit tests complement property tests by focusing on:

1. **Specific Examples**: Test known input-output pairs
2. **Edge Cases**: Boundary conditions, empty inputs, maximum sizes
3. **Error Conditions**: Invalid inputs, service failures, timeouts
4. **Integration Points**: Component interactions, API contracts
5. **Mock External Services**: Bedrock, Rekognition, Bhashini responses

**Example Unit Tests:**

```python
import pytest
from unittest.mock import Mock, patch
from app.content_generator import generate_reel_script

def test_sankranti_cultural_mapping():
    """Example Test 4: Sankranti Cultural Mapping"""
    context = get_cultural_context(region="Telangana", festival="Sankranti")
    
    assert "kites" in [s.name.lower() for s in context.symbols]
    assert any(c.name in ['yellow', 'orange'] for c in context.color_palette)
    assert any('harvest' in keyword.lower() for keyword in context.keywords)

def test_onam_cultural_mapping():
    """Example Test 5: Onam Cultural Mapping"""
    context = get_cultural_context(region="Kerala", festival="Onam")
    
    assert any('pookalam' in s.name.lower() for s in context.symbols)
    assert any(c.name == 'gold' for c in context.color_palette)
    assert context.language == "Malayalam"

def test_invalid_image_format_rejection():
    """Test that GIF format is rejected"""
    with pytest.raises(ValidationError) as exc_info:
        analyze_image(create_gif_image())
    
    assert "JPEG, PNG, or WebP" in str(exc_info.value)
    assert exc_info.value.code == "INVALID_IMAGE_FORMAT"

@patch('app.external.bhashini_client.translate')
def test_bhashini_fallback_to_bedrock(mock_translate):
    """Test fallback when Bhashini fails"""
    mock_translate.side_effect = BhashiniAPIError("Service unavailable")
    
    result = translate_with_bhashini("Hello", "en", "hi")
    
    # Should fallback to Bedrock translation
    assert result is not None
    assert isinstance(result, str)

def test_retry_logic_on_failure():
    """Test that failures trigger retries"""
    call_count = 0
    
    def failing_function():
        nonlocal call_count
        call_count += 1
        if call_count < 3:
            raise ServiceException("Temporary failure")
        return "success"
    
    result = retry_with_backoff(failing_function, RetryConfig(max_attempts=3))
    
    assert result == "success"
    assert call_count == 3
```

### Integration Testing

Integration tests validate end-to-end workflows:

```python
@pytest.mark.integration
async def test_complete_marketing_kit_generation_workflow():
    """
    Test the complete workflow from image upload to kit export
    """
    # Upload image
    upload_response = await client.post(
        "/api/v1/upload",
        files={"image": ("product.jpg", sample_image_bytes, "image/jpeg")}
    )
    assert upload_response.status_code == 200
    workflow_id = upload_response.json()["workflowId"]
    
    # Submit cultural context
    context_response = await client.post(
        "/api/v1/context",
        json={
            "workflowId": workflow_id,
            "region": "Kerala",
            "festival": "Onam"
        }
    )
    assert context_response.status_code == 200
    
    # Poll for completion
    kit_id = await poll_workflow_completion(workflow_id, timeout=180)
    
    # Retrieve marketing kit
    kit_response = await client.get(f"/api/v1/kit/{kit_id}")
    assert kit_response.status_code == 200
    kit = kit_response.json()
    
    # Validate kit structure
    assert kit["reelScript"] is not None
    assert len(kit["whatsappPosters"]) == 3
    assert len(kit["seoCaptions"]) == 5
    
    # Export kit
    export_response = await client.get(f"/api/v1/export/{kit_id}")
    assert export_response.status_code == 200
    assert export_response.headers["content-type"] == "application/zip"
```

### Test Coverage Goals

- **Unit Test Coverage**: Minimum 80% code coverage
- **Property Test Coverage**: All 18 correctness properties implemented
- **Integration Test Coverage**: All critical user journeys (5+ scenarios)
- **Example Test Coverage**: All 11 example tests from design document

### Continuous Testing

- Run unit tests on every commit (< 2 minutes)
- Run property tests on every PR (< 10 minutes)
- Run integration tests nightly (< 30 minutes)
- Monitor property test failures for regression detection
- Track test execution time and flakiness metrics
