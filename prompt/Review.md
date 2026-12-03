Not ready yet. I accept the full SQLite removal in this one pull request, instead of the small pull requests of the plan. Because it now changes code, I need code evidence before I merge it.

1. Fix the inventory. The summary says the work is complete, but about 20 rows and one section still describe it as pending, and one row contradicts the opening paragraph. Make every row match the summary, and remove the old section with the plan of small pull requests. Done when the document no longer contradicts itself.
Ref: P-13, P-14

2. Keep the test-only code. Do not delete the three agent wrappers or the fast path (default_registry() and best_match()). Retiring them is my decision, later. If they used SQLite, move them to SQL Server like the rest. Done when they are still in the code.
Ref: P-03, P-15

3. Show the live claim. Where the inventory says that something was confirmed live, say how and when, or mark it as not confirmed.
Ref: P-16

4. Post the tests. Run the full backend suite, the frontend tests and the frontend build, and post the commands and the results here.

5. Fix the small items of the review.
Ref: P-17, P-18, P-19

Then tell me, and I will run the code review.
