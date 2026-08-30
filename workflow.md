### 1. Check out the bug to see what it is and which module it's in (from CVE notes, commit messages, etc.)

### 2. Set up the patch diff environment.

### 3. Apply the patch diff and note what’s been fixed.

### 4. Read more about vectors, external notes, etc., to do root cause analysis; after step 4, you'll get why the bug exists and what impact it has.

### 5. Alongside step 4, set up a debug environment. The debug setup helps with RCA and later exploit development. After steps 4 + 5, you should have a PoC triggering the bug (crash, error, assert, etc.).

### 6. Evaluate exploitability. If the bug can be exploited, look for exploitation routes. Usually, exploiting a 1-day creates a pattern, so do some more recon. If lucky, you might even discover another 0-day during recon :V

### 7. Do exploit development based on the vector(s) found. What does this primitive enable? Which chains can it fit into?

### 8. Summarize: attack surface related to the 1-day, exploitable vectors, cases where this bug could appear again, exploit tricks, mitigations to watch, etc.