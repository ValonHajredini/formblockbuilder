# External APIs

Based on PRD requirements for social media optimization, file uploads, email notifications, and GDPR compliance, I've identified the key external service integrations needed for FormBlockBuilder.

## AWS S3 API

- **Purpose:** Secure file and image upload storage for form submissions
- **Documentation:** https://docs.aws.amazon.com/s3/
- **Base URL(s):** https://s3.amazonaws.com, https://s3.{region}.amazonaws.com
- **Authentication:** AWS IAM credentials with S3 bucket policies
- **Rate Limits:** 3,500 PUT/COPY/POST/DELETE requests per second per prefix

**Key Endpoints Used:**
- `PUT /bucket-name/object-key` - Upload files directly from frontend
- `POST /bucket-name` - Multipart upload for large files
- `GET /bucket-name/object-key` - Retrieve uploaded files
- `DELETE /bucket-name/object-key` - Remove files (GDPR compliance)

**Integration Notes:** Presigned URL strategy for direct frontend uploads, lifecycle policies for automatic file cleanup, CORS configuration for cross-origin uploads from form domains

## SendGrid Email API

- **Purpose:** Transactional emails for user registration, password reset, and form submission notifications
- **Documentation:** https://docs.sendgrid.com/api-reference
- **Base URL(s):** https://api.sendgrid.com/v3
- **Authentication:** Bearer token authentication
- **Rate Limits:** 600 requests per minute for free tier, higher for paid plans

**Key Endpoints Used:**
- `POST /mail/send` - Send transactional emails
- `POST /templates` - Create email templates for notifications
- `GET /stats` - Track email delivery statistics
- `POST /suppression/unsubscribes` - Handle unsubscribe requests

**Integration Notes:** Template-based emails for consistency, webhook integration for delivery tracking, unsubscribe handling for GDPR compliance

## Open Graph Scraper API

- **Purpose:** Generate rich social media previews for shared form URLs
- **Documentation:** https://www.opengraph.io/documentation
- **Base URL(s):** https://opengraph.io/api/1.1/site
- **Authentication:** API key authentication
- **Rate Limits:** 1,000 requests per month for free tier

**Key Endpoints Used:**
- `GET /site/{url}` - Extract Open Graph meta data
- `POST /bulk` - Batch process multiple URLs

**Integration Notes:** Cache scraped data to minimize API calls, fallback to manual Open Graph tags for form URLs, integration with social platform optimization features

## reCAPTCHA v3 API

- **Purpose:** Spam protection for form submissions without user interaction
- **Documentation:** https://developers.google.com/recaptcha/docs/v3
- **Base URL(s):** https://www.google.com/recaptcha/api
- **Authentication:** Site key (public) and secret key (server-side verification)
- **Rate Limits:** 1,000 requests per minute per site

**Key Endpoints Used:**
- `POST /siteverify` - Verify reCAPTCHA tokens server-side
- JavaScript API for frontend token generation

**Integration Notes:** Score-based verification (0.0-1.0), configurable threshold per form, analytics integration for spam detection patterns
