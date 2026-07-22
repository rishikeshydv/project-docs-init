This repository is built incrementally with a strong emphasis on maintainabillity, performance, and production-quality engineering practice. The goal is to build a software like a senior engineer working on a real product, not to mximize code genertion volume.
---
# engineering philosophy
Prioritize:
1. Readability
2. Maintinability
3. Professional UX
4. Performance
---
Avoid:
1. premature optimization
2. speculative abstractions
3. unnecessary indirections
---
# workflow rules
Implement features incrementally.
For every task:
1. Understand existing architecture
2. Explain intended changes briefly
3. Implement the minimal complete solution
4. Verify correctness
Do not:
1. refactor unrelated code
2. crete future-facing abstractions
3. modify files unrelated to the task
---
# ui principles
characteristics:
1. light-mode first
2. appealing animations and graphics
3. should have a single section for MVP with relevant content about construction price-estimation
---
# code style
Typescript:
1. avoid `any`
2. use explicit typing

React:
1. functional components only
2. void unnecessary hooks
3. avoid premature memoization
---
# api architecture
1. All LLM/API communication must go through nextjs /api route.
2. environment variables should be accessed using .env.development for development and .env.production for production
---
# modification rules

1. Before adding a new file, verify if an appropriate file does not already exist.
2. Before creating abstractions, confirm if duplicates do not exist
3. Before introducing dependencies, justify why native APIs are not sufficient
---

# important
Do not generate large amounts of speculative code.
Build the application step-by-step with production-quality decision.