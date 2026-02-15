# Implementation Plan: Ad-Apt India

## Overview

This implementation plan breaks down the Ad-Apt India serverless architecture into discrete coding tasks. The approach follows a bottom-up strategy: starting with data models and core utilities, then building individual Lambda functions, followed by Step Functions orchestration, API Gateway integration, and finally comprehensive testing. Each task builds incrementally on previous work to ensure continuous validation.

## Tasks

- [ ] 1. Set up project structure and core infrastructure
  - Create Python project with Poetry for dependency management
  - Set up AWS CDK infrastructure-as-code structure
  - Configure development, staging, and production environments
  - Install core dependencies: boto3, pydantic, hypothesis, pytest
  - Create shared Lambda layer for common dependencies
  - _Requirements: 8.1, 8.2_

- [ ] 2. Implement core data models
  - [ ] 2.1 Create Pydantic models for ProductAnalysis, CulturalContext, and MarketingKit
    - Define all data classes from design document with validation
    - Implement serialization/deserialization methods for DynamoDB
    - Add type hints and docstrings
    - _Requirements: 1.1, 1.2, 1.3, 2.1, 2.2, 3.2, 3.3, 3.4_
  
  - [ ]* 2.2 Write property test for data model serialization
    - **Property: Serialization round trip**
    - **Validates: Requirements 1.6, 6.6**
    - Test that any data model instance can be serialized to JSON and deserialized back to an equivalent object
  
  - [ ] 2.3 Create prompt template models and builders
    - Implement PromptTemplate, ReelScriptPrompt, and PosterPrompt classes
    - Build prompt generation functions with variable substitution
    - _Requirements: 3.5, 3.6, 3.7_

- [ ] 3. Implement cultural data layer
  - [ ] 3.1 Create DynamoDB table schemas using CDK
    - Define Users, MarketingKits, CulturalData, and WorkflowExecutions tables
    - Configure GSIs, TTL, and on-demand billing
    - _Requirements: 2.1, 2.2, 2.3_
  
  - [ ] 3.2 Implement cultural data repository
    - Create functions to query cultural data by region and festival
    - Implement caching layer using DynamoDB DAX or Lambda cache
    - _Requirements: 2.2, 2.3, 5.1, 5.2, 5.3, 5.4_
  
  - [ ] 3.3 Seed cultural database with initial data
    - Create seed data for 28+ Indian states
    - Add cultural mappings for major festivals (Diwali, Onam, Sankranti, Pongal, etc.)
    - Include visual themes, color palettes, symbols, and design patterns
    - _Requirements: 2.1, 2.4, 5.1, 5.2, 5.3_
  
  - [ ]* 3.4 Write unit tests for cultural data mappings
    - **Example Test 1: Region List Completeness**
    - **Example Test 3: Pan-Indian and Regional Festival Support**
    - **Example Test 4-6: Sankranti, Onam, Diwali Cultural Mappings**
    - _Requirements: 2.1, 2.4, 5.1, 5.2, 5.3_

- [ ] 4. Implement S3 storage layer
  - [ ] 4.1 Create S3 bucket structure using CDK
    - Define buckets for uploads, analyzed, generated, and exports
    - Configure lifecycle policies and encryption
    - Set up CloudFront distribution for content delivery
    - _Requirements: 7.1, 7.2, 7.3, 7.7_
  
  - [ ] 4.2 Implement S3 utility functions
    - Create functions for upload, download, and presigned URL generation
    - Implement image compression and format validation
    - _Requirements: 1.4, 1.5, 7.2, 7.3_
  
  - [ ]* 4.3 Write property test for image format validation
    - **Property 2: Invalid Image Rejection**
    - **Validates: Requirements 1.5**

- [ ] 5. Implement Vision Analyzer Lambda
  - [ ] 5.1 Create Lambda function for image analysis
    - Integrate Amazon Rekognition for object detection and label extraction
    - Integrate Bedrock Claude for visual aesthetic analysis
    - Extract dominant colors and product category
    - Store analysis results in DynamoDB
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.6_
  
  - [ ]* 5.2 Write property test for image analysis completeness
    - **Property 1: Image Analysis Output Completeness**
    - **Validates: Requirements 1.2, 1.3, 1.4, 1.6**
  
  - [ ]* 5.3 Write unit tests for Rekognition integration
    - Test with mock Rekognition responses
    - Test error handling for service failures
    - _Requirements: 1.1, 1.2_

- [ ] 6. Implement Cultural Mapper Lambda
  - [ ] 6.1 Create Lambda function for cultural context mapping
    - Query cultural database by region and festival
    - Merge product analysis with cultural themes
    - Generate preview data for user confirmation
    - _Requirements: 2.2, 2.3, 2.5, 2.6, 5.4_
  
  - [ ]* 6.2 Write property test for cultural data completeness
    - **Property 4: Cultural Data Completeness**
    - **Validates: Requirements 2.3, 2.6, 5.4**
  
  - [ ]* 6.3 Write property test for regional festival variation
    - **Property 5: Regional Festival Variation**
    - **Validates: Requirements 2.5**
  
  - [ ]* 6.4 Write property test for festival data ordering
    - **Property 3: Festival Data Ordering**
    - **Validates: Requirements 2.2**

- [ ] 7. Implement Bhashini API integration
  - [ ] 7.1 Create Bhashini client with authentication
    - Implement API client with retry logic and circuit breaker
    - Store API keys in AWS Secrets Manager
    - Implement fallback to Bedrock translation
    - _Requirements: 4.1, 4.2, 4.3_
  
  - [ ]* 7.2 Write unit tests for Bhashini fallback logic
    - Test fallback when Bhashini is unavailable
    - Test circuit breaker behavior
    - _Requirements: 4.1, 4.2_

- [ ] 8. Implement Bedrock Guardrails configuration
  - [ ] 8.1 Create Bedrock Guardrails using CDK
    - Configure content filters for hate, violence, sexual content
    - Define denied topics (political, religious controversy)
    - Set up word filters and PII anonymization
    - _Requirements: 9.2, 9.3, 9.5_
  
  - [ ] 8.2 Implement guardrail validation wrapper
    - Create utility function to invoke Bedrock with guardrails
    - Handle guardrail violations with appropriate error messages
    - _Requirements: 9.2, 9.3_

- [ ] 9. Implement Reel Script Generation Lambda
  - [ ] 9.1 Create Lambda function for Reel script generation
    - Build prompts using ReelScriptPrompt template
    - Invoke Bedrock Claude 3.5 Sonnet with guardrails
    - Parse response into Scene objects with timing
    - Translate script using Bhashini API
    - Store generated script in S3 and metadata in DynamoDB
    - _Requirements: 3.2, 3.5, 4.2, 4.3_
  
  - [ ]* 9.2 Write property test for Reel script structure
    - **Property 7: Reel Script Structure**
    - **Validates: Requirements 3.5**
  
  - [ ]* 9.3 Write unit tests for prompt generation
    - Test prompt building with various product and cultural contexts
    - _Requirements: 3.5_

- [ ] 10. Implement WhatsApp Poster Generation Lambda
  - [ ] 10.1 Create Lambda function for poster generation
    - Build prompts using PosterPrompt template with variations
    - Invoke Bedrock Nova Canvas for image-to-image generation
    - Generate exactly 3 posters with different styles
    - Validate poster dimensions and format
    - Store generated posters in S3
    - _Requirements: 3.3, 3.6, 7.3, 7.5_
  
  - [ ]* 10.2 Write property test for poster readability standards
    - **Property 17: Poster Readability Standards**
    - **Validates: Requirements 9.4**
  
  - [ ]* 10.3 Write unit tests for poster dimension validation
    - Test that exported posters have correct dimensions (1080x1920 or 1200x1200)
    - _Requirements: 7.5_

- [ ] 11. Implement SEO Caption Generation Lambda
  - [ ] 11.1 Create Lambda function for caption generation
    - Build prompts for SEO-optimized captions
    - Invoke Bedrock Claude for caption generation
    - Generate exactly 5 caption variations
    - Extract hashtags, keywords, and CTAs
    - Translate captions to regional language using Bhashini
    - _Requirements: 3.4, 3.7, 4.2, 4.5_
  
  - [ ]* 11.2 Write property test for SEO caption structure
    - **Property 8: SEO Caption Structure**
    - **Validates: Requirements 3.7**
  
  - [ ]* 11.3 Write property test for bilingual caption content
    - **Property 10: Bilingual Caption Content**
    - **Validates: Requirements 4.5**

- [ ] 12. Checkpoint - Ensure all generation Lambda tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 13. Implement Step Functions state machine
  - [ ] 13.1 Define Step Functions state machine using CDK
    - Create state machine with ValidateInput, AnalyzeImage, MapCulturalContext states
    - Add parallel execution for GenerateReel, GeneratePosters, GenerateCaptions
    - Configure error handling, retries, and timeouts
    - Add AssembleKit final state
    - _Requirements: 3.1, 8.5_
  
  - [ ] 13.2 Implement Assembly Lambda
    - Combine all generated components into MarketingKit
    - Update DynamoDB with complete kit metadata
    - Generate presigned URLs for all assets
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 6.1_
  
  - [ ]* 13.3 Write property test for Marketing Kit structure invariant
    - **Property 6: Marketing Kit Structure Invariant**
    - **Validates: Requirements 3.2, 3.3, 3.4**
  
  - [ ]* 13.4 Write property test for retry logic
    - **Property 16: Retry Logic on Failure**
    - **Validates: Requirements 8.5**

- [ ] 14. Implement API Gateway and Lambda handlers
  - [ ] 14.1 Create API Gateway REST API using CDK
    - Define endpoints: /upload, /context, /status, /kit, /regenerate, /export
    - Configure CORS, throttling, and request validation
    - Integrate with Cognito for authentication
    - _Requirements: 2.1, 2.2, 6.1, 7.1_
  
  - [ ] 14.2 Implement Upload Handler Lambda
    - Validate image format and size
    - Upload to S3 with unique key
    - Start Step Functions execution
    - Return workflow ID to client
    - _Requirements: 1.4, 1.5, 8.1_
  
  - [ ] 14.3 Implement Status Handler Lambda
    - Query Step Functions execution status
    - Return progress updates to client
    - _Requirements: 8.3_
  
  - [ ] 14.4 Implement Kit Retrieval Handler Lambda
    - Query DynamoDB for kit metadata
    - Generate presigned URLs for all assets
    - Return complete kit with preview data
    - _Requirements: 6.1, 7.1_
  
  - [ ]* 14.5 Write property test for preview completeness
    - **Property 14: Preview Completeness**
    - **Validates: Requirements 6.1, 7.1**

- [ ] 15. Implement editing and regeneration functionality
  - [ ] 15.1 Create Edit Handler Lambda
    - Accept edited Reel script, poster, or caption
    - Validate edits preserve required structure
    - Update DynamoDB with modified version
    - _Requirements: 6.2, 6.4, 6.6_
  
  - [ ] 15.2 Create Regenerate Handler Lambda
    - Accept component type to regenerate (reel, poster, caption)
    - Invoke appropriate generation Lambda
    - Update only the specified component in DynamoDB
    - _Requirements: 6.3, 6.5_
  
  - [ ]* 15.3 Write property test for edit preservation invariant
    - **Property 11: Edit Preservation Invariant**
    - **Validates: Requirements 6.2**
  
  - [ ]* 15.4 Write property test for selective regeneration isolation
    - **Property 12: Selective Regeneration Isolation**
    - **Validates: Requirements 6.3, 6.5**
  
  - [ ]* 15.5 Write property test for edit persistence round-trip
    - **Property 13: Edit Persistence Round-Trip**
    - **Validates: Requirements 6.6**

- [ ] 16. Implement export functionality
  - [ ] 16.1 Create Export Handler Lambda
    - Retrieve all kit components from S3
    - Export Reel script as text/PDF
    - Export posters as PNG/JPEG with correct dimensions
    - Bundle all components into ZIP file
    - Store ZIP in S3 and return presigned URL
    - _Requirements: 7.1, 7.2, 7.3, 7.5, 7.7_
  
  - [ ]* 16.2 Write property test for export format compliance
    - **Property 15: Export Format Compliance**
    - **Validates: Requirements 7.2, 7.3, 7.5, 7.7**

- [ ] 17. Implement user onboarding and guidance features
  - [ ] 17.1 Create onboarding data and sample kits
    - Create tutorial content for first-time users
    - Generate sample Marketing Kits for common use cases
    - Create contextual help content for each workflow step
    - Store in DynamoDB or S3
    - _Requirements: 10.1, 10.2, 10.3, 10.4, 10.5_
  
  - [ ] 17.2 Implement Helper Lambda for onboarding
    - Detect first-time users
    - Return tutorial and sample kits
    - Provide contextual help based on workflow step
    - Return cultural theme previews
    - _Requirements: 10.1, 10.2, 10.3, 10.4_
  
  - [ ]* 17.3 Write example tests for onboarding features
    - **Example Test 7: Feedback Mechanism Availability**
    - **Example Test 8: First-Time User Tutorial**
    - **Example Test 9: Contextual Help Presence**
    - **Example Test 10: Sample Marketing Kits**
    - **Example Test 11: First Completion Tips**
    - _Requirements: 9.6, 10.1, 10.2, 10.4, 10.5_
  
  - [ ]* 17.4 Write property test for cultural preview availability
    - **Property 18: Cultural Preview Availability**
    - **Validates: Requirements 10.3**

- [ ] 18. Implement monitoring and error handling
  - [ ] 18.1 Set up CloudWatch alarms and dashboards
    - Create alarms for Lambda errors, Step Functions failures, Bedrock throttling
    - Create dashboard with key metrics (generation time, success rate, error rate)
    - Configure SNS topics for alert notifications
    - _Requirements: 8.4, 8.5_
  
  - [ ] 18.2 Implement error handling utilities
    - Create retry logic with exponential backoff
    - Implement circuit breaker for external services
    - Add structured logging with correlation IDs
    - Configure dead letter queues for failed invocations
    - _Requirements: 8.5, 9.2_
  
  - [ ]* 18.3 Write unit tests for error handling
    - Test retry logic with various failure scenarios
    - Test circuit breaker state transitions
    - Test error response formatting
    - _Requirements: 8.5_

- [ ] 19. Implement region-language mapping
  - [ ] 19.1 Create region-to-language mapping service
    - Implement function to determine primary language for each region
    - Support 10+ major Indian languages
    - _Requirements: 4.1, 4.2_
  
  - [ ]* 19.2 Write property test for region-language mapping
    - **Property 9: Region-Language Mapping**
    - **Validates: Requirements 4.2**
  
  - [ ]* 19.3 Write example test for language support coverage
    - **Example Test 2: Language Support Coverage**
    - **Validates: Requirements 4.1**

- [ ] 20. Checkpoint - Integration testing
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 21. Deploy infrastructure and run integration tests
  - [ ] 21.1 Deploy complete stack to staging environment
    - Deploy all CDK stacks (API, Lambda, Step Functions, DynamoDB, S3)
    - Configure environment variables and secrets
    - Verify all resources are created correctly
    - _Requirements: All_
  
  - [ ]* 21.2 Write and run end-to-end integration tests
    - Test complete workflow from upload to export
    - Test editing and regeneration flows
    - Test error scenarios and retry logic
    - Validate performance targets (2-minute generation time)
    - _Requirements: 3.1, 6.2, 6.3, 8.4, 8.5_

- [ ] 22. Final checkpoint - Production readiness
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Property tests validate universal correctness properties with 100+ iterations
- Unit tests validate specific examples, edge cases, and error conditions
- Integration tests validate end-to-end workflows in staging environment
- All Lambda functions use Python 3.12 runtime
- All external API calls include retry logic and circuit breakers
- Cultural data seeding is critical for system functionality
