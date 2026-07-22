# product specification

## overview
"quote-door" is an website embedded price estimation tool by asking its users to upload pictures and answer a few questions.
in addition, this tool also identifies the type of lead based on 
deterministic scoring, create a historical analytics of such leads, and emails the admin for strong leads.
---
# core user flow
1. user chooses the construction type
2. upload 3-5 images of the site
3. answers a few questions
4. all these inputs are sent to an LLM with deterministic pricing in the prompt
5. the returned output follows a JSON schema to render the results in a professional UI
6. the lead is stored in the analytics and based on the deterministic lead scoring, it is categorized. if the lead is hot, the admin is notified using an email
---
# image types accepted
- JPG, JPEG, PNG, HEIC
---
# question types
- categories: (project-type,timeline, budget, zipcode)
- budget: drop-down range
- project-type,timeline: dropdown
- zipcode: input field