# Requirements Document: JanSetu AI

## Introduction

JanSetu AI is an AI-powered civic engagement platform that enables citizens to report local civic issues through geo-tagged photos. The system leverages computer vision and machine learning to verify authenticity, classify issues, detect duplicates, predict severity, and validate resolutions. It provides transparent, real-time tracking through a public dashboard while automatically notifying relevant municipal authorities.

## Glossary

- **Citizen**: A registered user who reports civic issues through the platform
- **Municipal_Authority**: Government body (MCD/local government) responsible for resolving civic issues
- **Issue_Report**: A citizen-submitted complaint containing geo-tagged photos and description
- **AI_Engine**: The machine learning system that processes images and classifies issues
- **Public_Dashboard**: Web interface displaying all reported issues on a live map
- **Geo_Tag**: GPS coordinates embedded in photo metadata
- **Severity_Score**: AI-calculated priority level for an issue (1-5 scale)
- **Resolution_Validation**: AI-based comparison of before and after images
- **Duplicate_Cluster**: Group of similar reports referring to the same issue
- **System**: The JanSetu AI platform

## Requirements

### Requirement 1: Issue Reporting

**User Story:** As a citizen, I want to report local civic issues with photos, so that authorities can address problems in my community.

#### Acceptance Criteria

1. WHEN a citizen captures a photo of a civic issue, THE System SHALL extract GPS coordinates from the image metadata
2. WHEN a citizen submits an issue report, THE System SHALL require at least one geo-tagged photo
3. WHEN a citizen submits an issue report, THE System SHALL accept optional text description up to 500 characters
4. WHEN GPS coordinates are missing from photo metadata, THE System SHALL prompt the citizen to enable location services
5. WHEN a report is submitted, THE System SHALL generate a unique tracking ID and return it to the citizen

### Requirement 2: AI-Based Image Authenticity Verification

**User Story:** As a municipal authority, I want to ensure reported images are authentic, so that resources are not wasted on fake complaints.

#### Acceptance Criteria

1. WHEN an image is uploaded, THE AI_Engine SHALL analyze the image for manipulation artifacts using deep learning models
2. WHEN an image shows signs of digital manipulation, THE System SHALL flag the report as potentially fraudulent
3. WHEN an image is flagged as fraudulent, THE System SHALL require additional verification before forwarding to authorities
4. WHEN image authenticity confidence is below 70%, THE System SHALL request the citizen to submit additional photos
5. WHEN an image passes authenticity verification, THE System SHALL proceed to issue classification

### Requirement 3: AI-Based Issue Classification

**User Story:** As a system administrator, I want issues automatically classified by type, so that they are routed to the correct department.

#### Acceptance Criteria

1. WHEN an authentic image is received, THE AI_Engine SHALL classify the issue into predefined categories (waste accumulation, water logging, blocked drainage, broken roads, street lighting, other)
2. WHEN classification confidence exceeds 85%, THE System SHALL automatically assign the category
3. WHEN classification confidence is between 60% and 85%, THE System SHALL suggest the category and allow citizen confirmation
4. WHEN classification confidence is below 60%, THE System SHALL prompt the citizen to manually select a category
5. WHEN a category is assigned, THE System SHALL tag the report with the appropriate department identifier

### Requirement 4: Duplicate Detection and Clustering

**User Story:** As a municipal authority, I want duplicate reports automatically identified, so that I can see the scale of an issue without processing redundant complaints.

#### Acceptance Criteria

1. WHEN a new report is submitted, THE AI_Engine SHALL compare it against existing reports using image similarity and geospatial proximity
2. WHEN image similarity exceeds 80% AND geospatial distance is less than 50 meters, THE System SHALL mark the report as a potential duplicate
3. WHEN a report is identified as a duplicate, THE System SHALL link it to the original report cluster
4. WHEN multiple reports are clustered, THE System SHALL increment the cluster count on the public dashboard
5. WHEN a duplicate is detected, THE System SHALL notify the citizen that their report has been linked to an existing complaint

### Requirement 5: AI-Based Severity Prediction

**User Story:** As a municipal authority, I want issues prioritized by severity, so that critical problems are addressed first.

#### Acceptance Criteria

1. WHEN an issue is classified, THE AI_Engine SHALL predict severity score (1-5) based on visual features, historical data, and issue type
2. WHEN severity score is 4 or 5, THE System SHALL mark the issue as high priority
3. WHEN severity score is 1 or 2, THE System SHALL mark the issue as low priority
4. WHEN severity prediction is complete, THE System SHALL include the severity score in the notification to authorities
5. WHEN severity changes based on clustering (multiple reports), THE System SHALL recalculate and update the severity score

### Requirement 6: Parallel Government Notification

**User Story:** As a citizen, I want my complaint automatically sent to the relevant authority, so that action is taken without manual intervention.

#### Acceptance Criteria

1. WHEN an issue report passes AI processing, THE System SHALL identify the responsible municipal authority based on geo-location and issue type
2. WHEN the responsible authority is identified, THE System SHALL send notification via email, SMS, and API webhook simultaneously
3. WHEN notification is sent, THE System SHALL include tracking ID, location, issue type, severity, photos, and citizen contact information
4. WHEN notification delivery fails, THE System SHALL retry up to 3 times with exponential backoff
5. WHEN all retry attempts fail, THE System SHALL alert system administrators and mark the report for manual review

### Requirement 7: Public Dashboard and Transparency

**User Story:** As a citizen, I want to see all reported issues on a public map, so that I can track community problems and government response.

#### Acceptance Criteria

1. THE Public_Dashboard SHALL display all verified issue reports on an interactive map
2. WHEN displaying issues on the map, THE System SHALL use color-coded markers based on status (red: pending, yellow: in-progress, green: resolved)
3. WHEN a citizen clicks on a map marker, THE System SHALL display issue details including photos, description, severity, report date, and current status
4. WHEN issues are clustered, THE System SHALL display cluster count on the map marker
5. THE Public_Dashboard SHALL update in real-time when new reports are submitted or status changes occur

### Requirement 8: Resolution Validation

**User Story:** As a citizen, I want to verify that issues are actually resolved, so that authorities are held accountable.

#### Acceptance Criteria

1. WHEN an authority marks an issue as resolved, THE System SHALL request the citizen to submit an after-photo from the same location
2. WHEN an after-photo is submitted, THE AI_Engine SHALL compare it with the original before-photo using computer vision
3. WHEN the AI comparison confirms resolution (similarity below 30% for the problem area), THE System SHALL mark the issue as verified-resolved
4. WHEN the AI comparison indicates the issue persists (similarity above 70%), THE System SHALL reject the resolution and notify the authority
5. WHEN resolution validation is ambiguous (similarity between 30% and 70%), THE System SHALL request community voting for final verification

### Requirement 9: User Authentication and Authorization

**User Story:** As a system administrator, I want secure role-based access control, so that only authorized users can perform specific actions.

#### Acceptance Criteria

1. WHEN a user registers, THE System SHALL require mobile number verification via OTP
2. WHEN a user logs in, THE System SHALL authenticate using mobile number and password or OAuth providers
3. THE System SHALL support three user roles: Citizen, Municipal_Authority, System_Administrator
4. WHEN a Municipal_Authority user logs in, THE System SHALL restrict access to issues within their jurisdiction
5. WHEN a System_Administrator logs in, THE System SHALL grant access to all system functions and analytics

### Requirement 10: Accessibility and Inclusion

**User Story:** As a citizen with disabilities, I want to use the platform easily, so that I can participate in civic engagement.

#### Acceptance Criteria

1. THE System SHALL support voice-based issue reporting for visually impaired users
2. THE System SHALL provide UI in multiple regional languages (Hindi, English, and at least 3 other Indian languages)
3. WHEN displaying content, THE System SHALL meet WCAG 2.1 Level AA accessibility standards
4. THE System SHALL support low-bandwidth mode for users with limited internet connectivity
5. THE System SHALL provide SMS-based status updates for users without smartphones

### Requirement 11: Data Privacy and Security

**User Story:** As a citizen, I want my personal data protected, so that my privacy is maintained while reporting issues.

#### Acceptance Criteria

1. WHEN storing citizen data, THE System SHALL encrypt personally identifiable information at rest using AES-256
2. WHEN transmitting data, THE System SHALL use TLS 1.3 or higher for all communications
3. THE System SHALL anonymize citizen contact information on the public dashboard
4. WHEN a citizen requests data deletion, THE System SHALL remove all personal data within 30 days while retaining anonymized issue reports
5. THE System SHALL log all data access attempts for audit purposes

### Requirement 12: API Integration with Government Systems

**User Story:** As a municipal authority, I want the platform integrated with our existing systems, so that complaints flow into our workflow.

#### Acceptance Criteria

1. THE System SHALL provide RESTful API endpoints for government systems to retrieve issue reports
2. WHEN a government system requests issue data, THE System SHALL authenticate using API keys and OAuth 2.0
3. THE System SHALL accept status updates from government systems via webhook callbacks
4. WHEN receiving status updates, THE System SHALL validate the update source and update the public dashboard
5. THE System SHALL provide API documentation following OpenAPI 3.0 specification

### Requirement 13: Social Media Integration

**User Story:** As a citizen, I want to share issues on social media, so that community awareness increases and authorities feel public pressure.

#### Acceptance Criteria

1. WHEN viewing an issue on the dashboard, THE System SHALL provide share buttons for Twitter, Facebook, and WhatsApp
2. WHEN a citizen shares an issue, THE System SHALL generate a shareable link with issue preview and tracking ID
3. THE System SHALL allow citizens to report issues by tagging the official social media handle with a photo
4. WHEN an issue is reported via social media, THE System SHALL automatically create a report and link it to the social media post
5. THE System SHALL display social media engagement metrics (shares, likes) on the public dashboard

### Requirement 14: Analytics and Reporting

**User Story:** As a municipal authority, I want analytics on issue trends, so that I can allocate resources effectively.

#### Acceptance Criteria

1. THE System SHALL generate daily reports showing issue count by type, location, and severity
2. THE System SHALL calculate average resolution time by department and issue type
3. THE System SHALL identify hotspot areas with recurring issues using geospatial clustering
4. THE System SHALL provide trend analysis showing issue patterns over time
5. THE System SHALL export analytics data in CSV and PDF formats

### Requirement 15: Performance and Scalability

**User Story:** As a system administrator, I want the platform to handle high traffic, so that it remains available during peak usage.

#### Acceptance Criteria

1. THE System SHALL process image uploads and AI analysis within 10 seconds for 95% of requests
2. THE System SHALL support at least 10,000 concurrent users without performance degradation
3. THE System SHALL handle at least 1,000 issue reports per hour during peak times
4. WHEN system load exceeds 80% capacity, THE System SHALL auto-scale compute resources
5. THE System SHALL maintain 99.5% uptime excluding planned maintenance

### Requirement 16: Mobile Application

**User Story:** As a citizen, I want a mobile app for easy issue reporting, so that I can report problems on the go.

#### Acceptance Criteria

1. THE System SHALL provide native mobile applications for Android and iOS platforms
2. WHEN a citizen takes a photo using the mobile app, THE System SHALL automatically capture GPS coordinates
3. THE System SHALL support offline report drafting with automatic submission when connectivity is restored
4. THE System SHALL send push notifications for status updates on reported issues
5. THE System SHALL allow citizens to browse nearby issues within a configurable radius

### Requirement 17: Misuse Prevention

**User Story:** As a system administrator, I want to prevent platform misuse, so that the system maintains credibility.

#### Acceptance Criteria

1. WHEN a citizen submits more than 10 reports in 24 hours, THE System SHALL flag the account for review
2. WHEN multiple reports from the same account are marked as fraudulent, THE System SHALL suspend the account
3. THE System SHALL implement CAPTCHA verification for web-based submissions
4. WHEN detecting patterns of coordinated fake reporting, THE System SHALL alert administrators
5. THE System SHALL maintain a reputation score for each citizen based on report quality and resolution validation participation

### Requirement 18: Notification System

**User Story:** As a citizen, I want timely updates on my reports, so that I stay informed about progress.

#### Acceptance Criteria

1. WHEN a report is successfully submitted, THE System SHALL send confirmation notification to the citizen
2. WHEN an issue status changes, THE System SHALL notify the reporting citizen within 5 minutes
3. WHEN an issue is marked for resolution validation, THE System SHALL send a notification requesting after-photo
4. THE System SHALL support notification delivery via email, SMS, push notification, and in-app messaging
5. WHEN a citizen has not received updates for 7 days, THE System SHALL send a reminder notification

### Requirement 19: Community Engagement

**User Story:** As a citizen, I want to support others' reports, so that important issues get more attention.

#### Acceptance Criteria

1. WHEN viewing an issue on the dashboard, THE System SHALL allow citizens to upvote the report
2. WHEN an issue receives more than 50 upvotes, THE System SHALL escalate the severity score
3. THE System SHALL allow citizens to add supporting photos to existing reports
4. WHEN a citizen adds a supporting photo, THE System SHALL link it to the original report cluster
5. THE System SHALL display upvote count and supporter count on the public dashboard

### Requirement 20: AI Model Training and Improvement

**User Story:** As a system administrator, I want the AI models to improve over time, so that accuracy increases with usage.

#### Acceptance Criteria

1. THE System SHALL collect feedback on AI classification accuracy from municipal authorities
2. WHEN classification is corrected by authorities, THE System SHALL store the correction for model retraining
3. THE System SHALL retrain AI models monthly using accumulated feedback data
4. THE System SHALL track and display AI model accuracy metrics on the admin dashboard
5. WHEN model accuracy drops below 80%, THE System SHALL alert administrators for manual review
