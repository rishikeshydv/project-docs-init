# quote-door: Development Milestones

## Stage 1 — Project Bootstrap

**Goal:** Working Next.js dev server with the correct folder skeleton, TypeScript, Tailwind, and Zustand configured.

**Tasks:**
- Initialize Next.js project with TypeScript, Tailwind CSS, and App Router
- Install Zustand (`zustand`) and Anthropic SDK (`@anthropic-ai/sdk`)
- Create folder skeleton: `app/widget/`, `app/dashboard/`, `app/api/`, `components/widget/`, `components/dashboard/`, `lib/`
- Create `.env.development` and `.env.production` with placeholder keys
- Add `middleware.ts` with `frame-ancestors *` CSP header for iframe embedding

**Verification:** `npm run dev` loads at `localhost:3000`

---

## Stage 2 — Widget UI (No API)

**Goal:** Full multi-step widget flow with professional, animated, light-mode UI. Static/mock data only — no API calls yet.

**Tasks:**
- `app/widget/[contractorId]/page.tsx` — orchestrates the 4-step flow with step indicator
- `components/widget/StepProjectType.tsx` — card/grid selector for 5 project types (Asphalt Paving, Concrete, Pavers, Masonry Repair, Waterproofing)
- `components/widget/StepPhotoUpload.tsx` — drag-and-drop zone accepting JPG/JPEG/PNG/HEIC; thumbnail previews; enforces 3–5 image minimum/maximum
- `components/widget/StepQuestions.tsx` — dropdowns for timeline and budget range; text input for zipcode
- `components/widget/EstimateResult.tsx` — renders full `EstimateResponse` schema: price range, confidence badge, job complexity, reasoning text, recommended action
- `lib/store.ts` — Zustand store: current step, selected project type, uploaded files, question answers, estimate result
- Tailwind animations: step slide/fade transitions, loading spinner on estimate step
- Light-mode design: clean cards, subtle shadows, consistent brand palette

**Verification:** Navigate all widget steps end-to-end at `/widget/demo`; mock data renders correctly in `EstimateResult`

---

## Stage 3 — Image Upload (S3)

**Goal:** Photos selected in the widget are uploaded to AWS S3; real URLs stored in widget state.

**Tasks:**
- `lib/s3.ts` — `uploadImages(files: File[]): Promise<string[]>` using AWS SDK v3 (`@aws-sdk/client-s3`)
- `app/api/upload/route.ts` — POST handler; receives multipart form data; calls `lib/s3.ts`; returns `{ urls: string[] }`
- Wire `StepPhotoUpload.tsx` to POST to `/api/upload` on "Next" click; store returned URLs in Zustand
- Add `AWS_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `S3_BUCKET_NAME` to env files

**Verification:** Upload images through widget; confirm files appear in S3 bucket; Zustand state contains real S3 URLs

---

## Stage 4 — LLM Estimate Integration

**Goal:** Widget submits project data + S3 image URLs to Claude; structured `EstimateResponse` returned and displayed.

**Tasks:**
- `lib/claude.ts` — builds prompt from widget inputs; calls `anthropic.messages.create` with vision; validates response against `EstimateResponse` schema
- `app/api/estimate/route.ts` — POST handler accepting `{ projectType, imageUrls, timeline, budget, zipcode }`; calls `lib/claude.ts`; returns `EstimateResponse` JSON
- Prompt: system message establishes pricing expertise; user message includes project type, location, images, budget signal; instructs Claude to return strict JSON matching `EstimateResponse`
- Add `ANTHROPIC_API_KEY` to env files
- Wire `StepQuestions.tsx` "Get Estimate" button to call `/api/estimate`; load result into Zustand; navigate to `EstimateResult`
- Replace mock data in `EstimateResult.tsx` with live Zustand state

**EstimateResponse schema:**
```ts
interface EstimateResponse {
  low: number
  high: number
  confidence: "high" | "medium" | "low"
  reasoning: string
  job_complexity: "simple" | "moderate" | "complex"
  recommended_action: string
}
```

**Verification:** Submit full widget flow; confirm real estimate JSON is returned from Claude and rendered in `EstimateResult`

---

## Stage 5 — Database & Lead Scoring

**Goal:** Every completed estimate is saved as a lead with a deterministic quality score; leads are retrievable by contractor.

**Tasks:**
- `lib/db.ts` — Vercel Postgres client; SQL migration creating `leads` table (id, contractorId, createdAt, projectType, timeline, budget, zipcode, imageUrls, estimateResult JSONB, leadScore, leadTier)
- `lib/scoring.ts` — pure deterministic scoring: weights on budget range, timeline urgency, estimate confidence → integer score → tier: `"hot" | "warm" | "cold"`
- `app/api/leads/route.ts` — POST (save lead) and GET (retrieve by contractorId)
- Auto-POST to `/api/leads` after estimate returns successfully in Stage 4
- Add `POSTGRES_URL` to env files

**Scoring tiers:**
- **Hot:** high budget + urgent timeline + high confidence
- **Warm:** medium budget or 1–3 month timeline
- **Cold:** low budget or far-future timeline

**Verification:** Complete estimate flow; check Postgres `leads` table has new row with correct score and tier

---

## Stage 6 — Email Notifications

**Goal:** Hot leads trigger an immediate email notification to the contractor.

**Tasks:**
- `lib/email.ts` — `sendLeadNotification(to: string, lead: Lead): Promise<void>` using Resend SDK (`resend`)
- `app/api/notify/route.ts` — POST handler; sends formatted email with lead summary
- Invoke `/api/notify` internally from `/api/leads` POST handler when `leadTier === "hot"`
- Add `RESEND_API_KEY`, `CONTRACTOR_EMAIL` to env files
- Email content: project type, estimate range, timeline, zipcode, timestamp, link to dashboard

**Verification:** Submit hot lead (high budget + urgent); confirm contractor email arrives via Resend dashboard

---

## Stage 7 — Dashboard UI

**Goal:** Contractors can review all leads, quality scores, and aggregate analytics at `/dashboard/[contractorId]`.

**Tasks:**
- `app/dashboard/[contractorId]/page.tsx` — fetches leads from `/api/leads`; renders analytics header + lead list
- `components/dashboard/LeadCard.tsx` — individual lead display: project type, date, estimate range, tier badge (hot/warm/cold), score, recommended action
- `components/dashboard/LeadList.tsx` — filterable/sortable list of `LeadCard`s (filter by tier, sort by date or score)
- Analytics summary: total leads, hot lead count, average estimate value, tier distribution chart (native SVG)
- Light-mode design consistent with widget

**Verification:** Visit `/dashboard/demo`; confirm leads list populates with real data; analytics counts are accurate

---

## Stage 8 — Production Polish

**Goal:** App is error-resilient, fully accessible, and ready for Vercel deployment.

**Tasks:**
- API routes: typed error responses (`{ error: string, code: string }`)
- Widget: friendly error states for upload failures and estimate API errors
- Loading skeletons in `EstimateResult` and `LeadList` while fetching
- Form validation in `StepQuestions`: invalid zip format, missing budget
- Accessibility: keyboard navigation for step flow, ARIA labels on all interactive elements
- `next.config.ts`: S3 image domain allowlist, security headers
- Confirm `npm run build` passes with zero TypeScript errors

**Verification:** `npm run build` exits 0; deploy to Vercel preview URL; run full widget flow end-to-end on preview