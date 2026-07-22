# price-estimation architecture
## technology stack
frontend:
1. react
2. typescript
3. nextjs
4. tailwind css
5. zustand

backend:
1. nextjs /api route

llm provider:
1. anthropic
---
# architectural goals
frontend responsibilities:
1. Estimation UI 
- clean and professional UI
- UX to upload photos
- UX to question (project-type,timeline, budget, zipcode) and drop down answers
- UX to display results based on "Result Schema" defined below.

2. dashboard UI
- UX for lead cards, scores, analytics and history

backend responsibilities:
1. secure API/LLM communication
2. successful photo upload and return URL from AWS S3 bucket
3. error logging without stopping the server completely
---
# security model
1. API keys should only be accessed through .env files
---
# state management

Use Zustand minimally.

Global state should contain:
- rewrite request state
- output state
- selected tone
- persisted preferences
- application visibility state

Avoid globalizing ephemeral component state.
---
# suggested folder structure
estimator-app/
├── app/
│   ├── widget/
│   │   └── [contractorId]/
│   │       └── page.tsx        # The embeddable widget UI
│   ├── dashboard/
│   │   └── [contractorId]/
│   │       └── page.tsx        # Contractor lead dashboard
│   └── api/
│       ├── estimate/
│       │   └── route.ts        # Claude API call
│       ├── leads/
│       │   └── route.ts        # Save & retrieve leads
│       └── notify/
│           └── route.ts        # Email contractor
│       └── upload/
│           └── route.ts        # upload a list of images to AWS
│                               S3 and returns a list of URLs 
├── components/
│   ├── widget/
│   │   ├── StepProjectType.tsx
│   │   ├── StepPhotoUpload.tsx
│   │   ├── StepQuestions.tsx
│   │   └── EstimateResult.tsx
│   └── dashboard/
│       ├── LeadCard.tsx
│       └── LeadList.tsx
├── lib/
│   ├── claude.ts               # Claude API logic
│   ├── email.ts                # Resend email logic
│   └── db.ts                   # Vercel Postgres
│   └── s3.ts                   # aws s3 upload and return url logic
└── middleware.ts               # iframe allow headers

---
# result schema
interface EstimateResponse {
low: number // lowest realistic price
high: number // highest realistic price
confidence: "high" | "medium" | "low"
reasoning: "driveway 650 sq ft, asphalt with base prep"
job_complexity: "simple" | "moderate" | "complex"
recommended_action: "site visit in next 5 days"
}
---
# project types
- Asphalt paving
- Concrete
- Pavers
- Masonry Repair
- Waterproofing
---
# timeline
- rush job (asap)
- 1-3 months
- far future