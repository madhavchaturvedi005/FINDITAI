# FindItAI - Requirements Document

## Project Overview

FindItAI is an AI-powered conversational shopping assistant specifically designed for the Indian market ("Bharat"). The application revolutionizes the e-commerce experience by replacing traditional filter-heavy interfaces with a natural language search system that eliminates choice paralysis and delivers curated product recommendations.

### Vision
To create a shopping experience that feels like getting advice from a knowledgeable friend who understands your needs, budget, and context—powered by AI and optimized for Indian consumers.

### Key Differentiators
- Natural language understanding for complex shopping queries
- Curated selection of exactly 3 products (no overwhelming lists)
- Regional language support for voice-based commerce
- Transparent affiliate model with bias mitigation
- Optimized for Indian market context and pricing

---

## User Stories

### Primary User Flows

**US-1: Natural Language Product Search**
- As a user, I want to describe what I'm looking for in plain language so that I don't have to navigate complex filters
- Example: "Best durable smartphone for a farmer under 15k with a great battery"
- Acceptance: System understands intent, extracts parameters, and returns 3 relevant products

**US-2: Voice Search in Regional Languages**
- As a non-English speaking user, I want to search using voice in my regional language so that I can shop comfortably
- Supported languages: Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam
- Acceptance: Voice input is accurately transcribed and processed

**US-3: Quick Product Comparison**
- As a user, I want to see exactly 3 curated options (Best Match, Value Pick, Alternative) so that I can make a decision quickly
- Acceptance: Each product has clear reasoning for why it was selected

**US-4: Search History Access**
- As a returning user, I want to see my last 5 searches so that I can quickly revisit previous shopping sessions
- Acceptance: History persists across sessions using localStorage

**US-5: Direct Purchase**
- As a user, I want to click "Buy Now" and go directly to the product page so that I can complete my purchase seamlessly
- Acceptance: Affiliate links work correctly with proper tracking and disclosures

---

## Technical Architecture

### System Architecture Diagram
```
┌─────────────────────────────────────────────────────────────┐
│                        Frontend Layer                        │
│  React/Next.js + Tailwind CSS + Framer Motion              │
│  - Search Interface  - Voice Input  - Product Cards         │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│                      API Gateway (AWS)                       │
│              RESTful endpoints + WebSocket                   │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│                   Lambda Functions Layer                     │
│  - Query Parser  - Intent Extractor  - Product Ranker       │
│  - Affiliate Fetcher  - Bias Checker                        │
└─────────────────┬───────────────────────────────────────────┘
                  │
        ┌─────────┴─────────┬──────────────┬─────────────┐
        ▼                   ▼              ▼             ▼
┌──────────────┐  ┌──────────────┐  ┌──────────┐  ┌──────────┐
│   Bedrock    │  │   Kendra/    │  │   AWS    │  │ Affiliate│
│   (Claude)   │  │   Pinecone   │  │Transcribe│  │   APIs   │
│              │  │              │  │          │  │          │
│ AI Logic &   │  │ Vector Search│  │  Voice   │  │ Amazon/  │
│ RAG          │  │ & Semantic   │  │  to Text │  │ Flipkart │
└──────────────┘  └──────────────┘  └──────────┘  └──────────┘
```

### Technology Stack

**Frontend**
- Framework: Next.js 14+ (App Router)
- UI Library: React 18+
- Styling: Tailwind CSS 3.x
- Animations: Framer Motion
- State Management: React Context API / Zustand
- HTTP Client: Axios / Fetch API
- Voice Recording: Web Speech API / MediaRecorder API

**Backend (Serverless)**
- Runtime: AWS Lambda (Node.js 20.x / Python 3.11)
- API: AWS API Gateway (REST + WebSocket)
- Authentication: AWS Cognito (optional for user accounts)
- Storage: Amazon S3 (for assets)

**AI & ML Services**
- LLM Orchestration: Amazon Bedrock
  - Primary Model: Claude 3 Sonnet/Haiku
  - Fallback: Llama 3 70B
- Vector Database: Amazon Kendra or Pinecone
- Voice Processing: AWS Transcribe
- Intent Classification: Custom logic + Bedrock

**Data & Caching**
- Client Storage: localStorage (search history)
- Caching: Amazon ElastiCache (Redis) for product data
- CDN: Amazon CloudFront

**External Integrations**
- Amazon Product Advertising API 5.0
- Flipkart Affiliate API
- Payment tracking: Custom affiliate link generator

---

## API Endpoints

### 1. Search Query Endpoint
```
POST /api/search
```

**Request Body:**
```json
{
  "query": "Best durable smartphone for a farmer under 15k with a great battery",
  "language": "en",
  "userId": "optional-user-id"
}
```

**Response:**
```json
{
  "requestId": "uuid-v4",
  "intent": {
    "category": "smartphones",
    "primaryNeed": "durability",
    "secondaryNeeds": ["battery life", "budget-friendly"],
    "priceRange": {
      "min": 0,
      "max": 15000,
      "currency": "INR"
    },
    "userContext": "farmer",
    "urgency": "medium"
  },
  "products": [
    {
      "rank": 1,
      "label": "Absolute Best Match",
      "reasoning": "This phone has IP68 rating, 6000mAh battery, and Gorilla Glass protection—perfect for outdoor use",
      "product": {
        "id": "B09XYZ123",
        "name": "Samsung Galaxy M34 5G",
        "brand": "Samsung",
        "price": 14999,
        "originalPrice": 18999,
        "discount": 21,
        "rating": 4.3,
        "reviewCount": 12453,
        "imageUrl": "https://...",
        "affiliateLink": "https://amzn.to/...",
        "platform": "amazon",
        "keyFeatures": [
          "6000mAh battery",
          "IP67 water resistance",
          "Gorilla Glass 5"
        ],
        "availability": "in_stock"
      }
    },
    {
      "rank": 2,
      "label": "Value for Money",
      "reasoning": "Best battery life in this range at ₹2000 less, with solid build quality",
      "product": { /* similar structure */ }
    },
    {
      "rank": 3,
      "label": "Top Alternative",
      "reasoning": "If you prefer better camera quality, this offers great durability too",
      "product": { /* similar structure */ }
    }
  ],
  "searchMetadata": {
    "totalProductsAnalyzed": 247,
    "processingTime": 1.8,
    "confidence": 0.92,
    "biasScore": 0.15
  }
}
```

### 2. Voice Search Endpoint
```
POST /api/voice-search
```

**Request:**
- Content-Type: multipart/form-data
- Body: audio file (WAV/MP3, max 10MB)
- Headers: `X-Language: hi` (language code)

**Response:**
```json
{
  "transcription": "किसान के लिए 15 हजार से कम में सबसे अच्छा फोन",
  "translatedQuery": "Best phone for farmer under 15000",
  "confidence": 0.94,
  "searchResults": { /* same as /api/search response */ }
}
```

### 3. Search History Endpoint
```
GET /api/history?userId={userId}
```

**Response:**
```json
{
  "history": [
    {
      "id": "hist-001",
      "query": "Best durable smartphone for a farmer under 15k",
      "timestamp": "2026-02-15T10:30:00Z",
      "resultCount": 3
    }
  ],
  "limit": 5
}
```

### 4. Product Details Endpoint
```
GET /api/product/{productId}?platform={amazon|flipkart}
```

**Response:**
```json
{
  "product": { /* detailed product object */ },
  "similarProducts": [],
  "priceHistory": [],
  "affiliateDisclosure": "We may earn a commission from purchases made through our links"
}
```

---

## AI Orchestration Logic

### Intent Extraction Pipeline

**Step 1: Query Preprocessing**
- Language detection
- Spelling correction
- Slang/colloquial term normalization
- Entity extraction (brand names, price, features)

**Step 2: Bedrock Prompt for Intent**
```
System: You are a shopping assistant for Indian consumers. Extract structured intent from queries.

User Query: "{user_input}"

Extract:
1. Product category
2. Price range (in INR)
3. Primary need/use case
4. Must-have features
5. User context (profession, location, etc.)
6. Urgency level

Return as JSON.
```

**Step 3: Vector Search**
- Convert intent to embedding using Bedrock
- Query Kendra/Pinecone for semantic matches
- Retrieve top 50 candidate products

**Step 4: RAG-Enhanced Ranking**
- Feed candidates + user intent to Bedrock
- Prompt: "Rank these products based on user needs. Consider durability, value, reviews, and context."
- Apply bias mitigation filter

**Step 5: Final Selection**
- Select top 3 products with distinct value propositions
- Generate natural language reasoning for each pick

### Bias Mitigation Logic

**Bias Score Calculation:**
```python
def calculate_bias_score(product, commission_rate):
    """
    Returns bias score between 0 (no bias) and 1 (high bias)
    """
    base_score = 0
    
    # Check if commission rate is unusually high
    if commission_rate > average_commission * 1.5:
        base_score += 0.3
    
    # Check review authenticity
    if product.review_velocity > threshold:
        base_score += 0.2
    
    # Check if product is overly promoted
    if product.sponsored_rank < 5:
        base_score += 0.2
    
    # Verify sentiment analysis of reviews
    if product.sentiment_score < 0.6:
        base_score += 0.3
    
    return min(base_score, 1.0)
```

**Filtering Rule:**
- Products with bias_score > 0.7 are excluded
- Recommendations must have average bias_score < 0.3
- Log all bias scores for transparency

---

## UI/UX Components

### 1. Search Interface Component
```jsx
<SearchBar>
  - Single input field with placeholder: "What are you looking for?"
  - Voice button (microphone icon)
  - Language selector dropdown
  - Auto-suggestions based on popular queries
  - Loading state with animated dots
</SearchBar>
```

**Design Specs:**
- Height: 56px
- Border radius: 28px (pill shape)
- Shadow: soft elevation
- Animation: Framer Motion spring on focus

### 2. Product Card Component
```jsx
<ProductCard>
  - Rank badge (1, 2, 3)
  - Label: "Absolute Best Match" / "Value for Money" / "Top Alternative"
  - Product image (aspect ratio 1:1)
  - Product name + brand
  - Price with discount badge
  - Star rating + review count
  - AI reasoning text (2-3 lines)
  - Key features (3 bullet points)
  - "Buy Now" CTA button
  - Platform logo (Amazon/Flipkart)
</ProductCard>
```

**Interaction:**
- Hover: Lift effect (translateY: -8px)
- Click: Expand to show more details
- Buy Now: Opens affiliate link in new tab

### 3. Voice Search Modal
```jsx
<VoiceModal>
  - Animated waveform visualization
  - Language selector
  - "Listening..." / "Processing..." states
  - Transcription preview
  - Cancel button
</VoiceModal>
```

### 4. Search History Sidebar
```jsx
<HistorySidebar>
  - Last 5 searches as clickable cards
  - Timestamp (relative: "2 hours ago")
  - Quick preview of results
  - Clear history button
</HistorySidebar>
```

### 5. Affiliate Disclosure Banner
```jsx
<AffiliateDisclosure>
  - Text: "We may earn a commission from purchases. This doesn't affect our recommendations."
  - Dismissible
  - Appears on first visit
</AffiliateDisclosure>
```

---

## Tone of Voice: "Expert Friend"

### Personality Traits
- **Knowledgeable but not condescending**: Explains technical details in simple terms
- **Honest and transparent**: Admits limitations, discloses affiliate relationships
- **Contextually aware**: Understands Indian market nuances (budget sensitivity, durability needs)
- **Conversational**: Uses natural language, avoids corporate jargon
- **Helpful without being pushy**: Provides information, lets user decide

### Example Responses

**Good Example:**
> "For a farmer who needs a phone that can handle dust and long days without charging, the Samsung M34 is your best bet. It has a massive 6000mAh battery (easily 2 days of use) and IP67 rating, which means it can survive accidental water splashes. At ₹14,999, it's a solid investment."

**Bad Example (Avoid):**
> "The Samsung Galaxy M34 5G features a 6000mAh lithium-polymer battery with 25W fast charging support and IP67 certification as per IEC standard 60529."

### Language Guidelines
- Use "you" and "your" (second person)
- Include relatable comparisons ("battery lasts 2 days" vs "6000mAh")
- Mention real-world use cases
- Use Indian English spellings and terms (₹, lakh, crore)
- Keep sentences under 20 words when possible

---

## Data Schemas

### Product Schema
```json
{
  "id": "string (unique identifier)",
  "name": "string",
  "brand": "string",
  "category": "string",
  "price": "number (INR)",
  "originalPrice": "number",
  "discount": "number (percentage)",
  "rating": "number (1-5)",
  "reviewCount": "number",
  "imageUrl": "string (URL)",
  "affiliateLink": "string (URL)",
  "platform": "enum (amazon, flipkart)",
  "keyFeatures": ["string"],
  "specifications": {
    "key": "value"
  },
  "availability": "enum (in_stock, out_of_stock, pre_order)",
  "deliveryTime": "string",
  "warranty": "string",
  "returnPolicy": "string"
}
```

### Intent Schema
```json
{
  "category": "string",
  "primaryNeed": "string",
  "secondaryNeeds": ["string"],
  "priceRange": {
    "min": "number",
    "max": "number",
    "currency": "string"
  },
  "userContext": "string",
  "urgency": "enum (low, medium, high)",
  "mustHaveFeatures": ["string"],
  "niceToHaveFeatures": ["string"],
  "excludeFeatures": ["string"]
}
```

### Search History Schema (localStorage)
```json
{
  "searches": [
    {
      "id": "string",
      "query": "string",
      "timestamp": "ISO 8601 string",
      "resultCount": "number",
      "selectedProduct": "string (optional)"
    }
  ],
  "maxItems": 5
}
```

---

## AWS Services Configuration

### Lambda Functions

**1. query-parser-lambda**
- Runtime: Node.js 20.x
- Memory: 512 MB
- Timeout: 10 seconds
- Trigger: API Gateway POST /api/search
- Environment Variables:
  - BEDROCK_MODEL_ID
  - KENDRA_INDEX_ID

**2. voice-transcribe-lambda**
- Runtime: Python 3.11
- Memory: 1024 MB
- Timeout: 30 seconds
- Trigger: API Gateway POST /api/voice-search
- IAM Role: Access to AWS Transcribe

**3. product-ranker-lambda**
- Runtime: Python 3.11
- Memory: 2048 MB
- Timeout: 15 seconds
- Trigger: Internal (invoked by query-parser)
- Environment Variables:
  - PINECONE_API_KEY
  - BIAS_THRESHOLD

**4. affiliate-fetcher-lambda**
- Runtime: Node.js 20.x
- Memory: 512 MB
- Timeout: 10 seconds
- Trigger: Scheduled (CloudWatch Events - every 6 hours)
- Purpose: Refresh product data from affiliate APIs

### Bedrock Configuration
```json
{
  "modelId": "anthropic.claude-3-sonnet-20240229-v1:0",
  "inferenceConfig": {
    "maxTokens": 2000,
    "temperature": 0.7,
    "topP": 0.9
  },
  "guardrailConfig": {
    "enabled": true,
    "filters": ["hate", "violence", "sexual"]
  }
}
```

### Kendra Index Configuration
- Index type: Enterprise Edition
- Data sources: S3 bucket with product catalog (JSON)
- Update frequency: Every 6 hours
- Custom attributes: price, category, brand, rating
- Query capacity: 0.5 units (adjustable)

### Transcribe Configuration
- Language identification: Automatic
- Supported languages: en-IN, hi-IN, ta-IN, te-IN, bn-IN, mr-IN, gu-IN, kn-IN, ml-IN
- Custom vocabulary: Brand names, product terms
- Output format: JSON

---

## Security & Compliance

### Data Privacy
- No PII collection without consent
- Search history stored locally (not on server)
- Optional user accounts with Cognito
- GDPR-compliant data handling

### API Security
- API Gateway with API keys
- Rate limiting: 100 requests/minute per IP
- CORS configuration for frontend domain only
- Lambda function IAM roles with least privilege

### Affiliate Disclosure
- Clear disclosure on every product page
- "Affiliate Link" badge on Buy Now buttons
- Privacy policy explaining commission model
- No hidden tracking pixels

---

## Performance Requirements

### Response Time SLAs
- Text search: < 2 seconds (p95)
- Voice search: < 5 seconds (p95)
- Product card rendering: < 500ms
- API Gateway latency: < 100ms

### Scalability Targets
- Concurrent users: 10,000
- Searches per day: 100,000
- Lambda cold start: < 1 second
- CDN cache hit ratio: > 80%

### Availability
- Uptime: 99.9% (excluding planned maintenance)
- Failover: Multi-region deployment (primary: ap-south-1, backup: ap-southeast-1)
- Error handling: Graceful degradation (show cached results if AI fails)

---

## Future Roadmap

### Phase 1 (MVP - Months 1-2)
- ✅ Text-based search with English support
- ✅ 3-product recommendation system
- ✅ Amazon affiliate integration
- ✅ Basic UI with Tailwind CSS
- ✅ Search history (localStorage)

### Phase 2 (Months 3-4)
- 🔄 Voice search with Hindi support
- 🔄 Flipkart affiliate integration
- 🔄 Advanced animations with Framer Motion
- 🔄 Bias mitigation v1
- 🔄 User accounts (optional)

### Phase 3 (Months 5-6)
- 📋 Multi-language voice support (8 Indian languages)
- 📋 Price tracking and alerts
- 📋 Comparison mode (side-by-side)
- 📋 Social sharing features
- 📋 Mobile app (React Native)

### Phase 4 (Months 7-9)
- 📋 AR product preview
- 📋 Video reviews integration
- 📋 Personalized recommendations based on history
- 📋 Seller ratings and trust scores
- 📋 WhatsApp bot integration

### Phase 5 (Months 10-12)
- 📋 Marketplace expansion (Myntra, Nykaa, etc.)
- 📋 B2B wholesale search
- 📋 Influencer partnership program
- 📋 Advanced analytics dashboard
- 📋 API for third-party integrations

---

## Success Metrics

### Primary KPIs
- **Conversion Rate**: % of searches leading to affiliate clicks (Target: 15%)
- **User Satisfaction**: Average rating of recommendations (Target: 4.2/5)
- **Search Success Rate**: % of queries returning relevant results (Target: 85%)
- **Return User Rate**: % of users returning within 7 days (Target: 40%)

### Secondary KPIs
- Average session duration (Target: 5 minutes)
- Voice search adoption rate (Target: 25% of searches)
- Bias score average (Target: < 0.25)
- API response time p95 (Target: < 2s)
- Revenue per search (Target: ₹2)

### Analytics Events to Track
- `search_initiated` (text/voice)
- `results_displayed`
- `product_card_clicked`
- `affiliate_link_clicked`
- `search_history_accessed`
- `language_changed`
- `voice_search_failed`

---

## Development Guidelines

### Code Standards
- TypeScript for frontend (strict mode)
- ESLint + Prettier for code formatting
- Conventional Commits for Git messages
- Unit test coverage: > 70%
- E2E tests for critical flows

### Git Workflow
- Main branch: `main` (production)
- Development branch: `develop`
- Feature branches: `feature/feature-name`
- Hotfix branches: `hotfix/issue-description`
- PR reviews required before merge

### Deployment Pipeline
1. Push to `develop` → Deploy to staging (auto)
2. PR to `main` → Manual approval required
3. Merge to `main` → Deploy to production (auto)
4. Rollback strategy: CloudFormation stack versioning

### Environment Variables
```
# Frontend (.env.local)
NEXT_PUBLIC_API_URL=https://api.finditai.com
NEXT_PUBLIC_AFFILIATE_DISCLOSURE=true

# Backend (Lambda env vars)
BEDROCK_MODEL_ID=anthropic.claude-3-sonnet
KENDRA_INDEX_ID=abc-123-xyz
AMAZON_AFFILIATE_TAG=finditai-21
FLIPKART_AFFILIATE_ID=finditai
BIAS_THRESHOLD=0.7
REDIS_ENDPOINT=finditai-cache.redis.amazonaws.com
```

---

## Glossary

- **RAG**: Retrieval-Augmented Generation - AI technique combining search with generation
- **Bias Score**: Metric measuring potential recommendation bias (0-1 scale)
- **Intent Extraction**: Process of understanding user needs from natural language
- **Vector Search**: Semantic search using embeddings instead of keywords
- **Affiliate Link**: Trackable URL that earns commission on purchases
- **Cold Start**: Initial Lambda invocation delay when function hasn't run recently
- **p95**: 95th percentile - metric where 95% of values are below this threshold

---

## Contact & Support

**Project Owner**: [Your Name]
**Technical Lead**: [Tech Lead Name]
**Repository**: [GitHub URL]
**Documentation**: [Confluence/Notion URL]
**Slack Channel**: #finditai-dev

---

**Document Version**: 1.0
**Last Updated**: February 15, 2026
**Status**: Draft → Ready for Review → Approved → In Development
