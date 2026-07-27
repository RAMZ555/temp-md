# Interview Guide — Feverly | Role: Java + Dell Boomi Developer

Duration: 30 minutes
Focus: Communication, Logical Reasoning, Java Fundamentals (support skill), Deep Dell Boomi Knowledge (primary skill)

---

## 1. Introduction (5 min)

Ask these in order, let her answer fully before moving on:

1. "Hi Feverly, thanks for joining. To start, walk me through your experience — tell me a bit about yourself and your career so far."
2. "How many years of experience do you have specifically with Dell Boomi, and how many with Java?"
3. "Tell me about a project where you worked on Boomi integrations. What was the business problem, what systems were you connecting, and what was your specific role in it?"
4. "What was the most complex or challenging integration you built, and why was it challenging?"

**What you're listening for:** Does she speak with specifics (real system names, data volumes, real problems) or vague generalities? Vague answers usually mean shallow hands-on experience.

---

## 2. Logic Problem — Frog in the Well (5-7 min)

**Ask her exactly this:**
> "A frog is at the bottom of a 10-meter well. Each day it climbs up 3 meters. But each night, while it rests, it slips back down 2 meters. How many days will it take the frog to climb completely out of the well?"

### Plain explanation for you (so you can judge her answer)

Think of it day by day:
- Day 1: climbs 3m (now at 3m), night: slips back 2m (now at 1m)
- Day 2: climbs 3m (now at 4m), night: slips back 2m (now at 2m)
- Day 3: climbs 3m (now at 5m), night: slips back 2m (now at 3m)
- ...pattern: net gain of 1 meter per full day-night cycle.

**The trick:** the moment the frog's daytime climb takes it to 10m or beyond, it has escaped the well — it does NOT slip back that night, because it's already out.

So after 7 full day-night cycles, frog is at 7 meters. On Day 8, it climbs 3m from 7m, reaching 10m exactly — it escapes. It never slips back on day 8.

**Correct answer: 8 days.**

The wrong (but common) answer is "10 days" — that's what you get if someone naively does 10 ÷ (3-2) = 10, without noticing the frog escapes mid-climb on the final day and doesn't slide back.

### What to test her on
1. Does she get 8, not 10? If she says 10, ask her to re-check — a strong candidate self-corrects when nudged.
2. Ask this follow-up to confirm she truly understands (not memorized): "What if the well is 11 meters deep, climbs 3m a day, slips back 2m a night?"
   - Answer: After 8 full cycles she's at 8m. Day 9: climbs 3m from 8m = 11m → escapes. **Answer: 9 days.**

### Java code to have her write live

```java
public class FrogWell {
    public static int daysToEscape(int wellDepth, int climb, int slip) {
        if (climb <= slip) {
            throw new IllegalArgumentException("Frog can never escape — climb must be greater than slip");
        }
        int position = 0;
        int day = 0;
        while (true) {
            day++;
            position += climb;
            if (position >= wellDepth) {
                return day;
            }
            position -= slip;
        }
    }

    public static void main(String[] args) {
        System.out.println(daysToEscape(10, 3, 2)); // expect 8
        System.out.println(daysToEscape(11, 3, 2)); // expect 9
        System.out.println(daysToEscape(7, 3, 1));  // expect 3
    }
}
```

**Test cases to give her (have her run these mentally or in code):**

| Well Depth | Climb | Slip | Expected Days |
|---|---|---|---|
| 10 | 3 | 2 | 8 |
| 11 | 3 | 2 | 9 |
| 7 | 3 | 1 | 3 |
| 5 | 5 | 2 | 1 |

**Good sign:** she adds the guard clause herself (what if climb ≤ slip — infinite loop) without you prompting.

**Reference link (same style problem, for backup):** https://leetcode.com/problems/climbing-stairs/

---

## 3. Core Java Questions — Senior-Relevant to Boomi (5-7 min)

These are the Java concepts that matter specifically because Boomi custom scripting steps use Java/Groovy, and senior integration developers need to reason about data structures, nulls, and control flow.

1. **"Explain the difference between checked and unchecked exceptions. In a Boomi custom scripting step, how would you handle a potential null field safely?"**
   - Good answer: Checked exceptions must be declared/caught at compile time (e.g., IOException); unchecked (RuntimeException, NullPointerException) don't need to be declared. For scripting, always null-check before using a field and throw a clear, descriptive exception rather than letting an NPE bubble up unexplained.

2. **"What's the difference between `==` and `.equals()` when comparing Strings in Java? Why does this matter in mapping/transformation logic?"**
   - Good answer: `==` compares object references (memory location); `.equals()` compares actual content. In data mapping, comparing string values (like status codes) with `==` can give false results — always use `.equals()`.

3. **"Explain HashMap vs. a simple List for lookups. If you're doing thousands of code-to-code lookups (like a cross-reference), which is faster and why?"**
   - Good answer: HashMap gives near O(1) lookup by key; a List requires O(n) scanning. For lookups (like cross-reference type logic), HashMap is far more efficient at scale.

4. **"What's a functional interface / lambda expression? Can you describe (or write) filtering a list of orders where amount > 100?"**
   - Good answer: Functional interface = interface with exactly one abstract method (e.g., `Runnable`, `Comparator`). Lambda: `list.stream().filter(o -> o.getAmount() > 100).collect(Collectors.toList());`

5. **"What's the difference between an abstract class and an interface in modern Java (8+)?"**
   - Good answer: Interfaces can now have default/static methods but no instance state; abstract classes can hold state (fields) and constructors. Interfaces support multiple inheritance of behavior, abstract classes don't (single inheritance).

**What matters here:** She doesn't need to write large Java programs, but she must be fluent enough to read/debug/write a short Groovy/Java script inside a Boomi Map or Data Process shape without help.

---

## 4. Dell Boomi — Deep Knowledge Questions (12-15 min)

This is the core of the interview. Ask these one at a time. Give her time to think — don't rush. If she answers only at a surface level, ask "why" or "what happens if..." to push deeper. Plain-text answers are provided below each question so you can evaluate her without needing Boomi expertise yourself.

---

### Q1. "Walk me through the difference between an Atom, a Molecule, and an Atom Cloud. When would you use each?"

**What to listen for:** Atom = single runtime node, used for smaller/dev workloads. Molecule = clustered/multi-node version of Atom for high availability and horizontal scaling — used when you need failover or higher throughput. Atom Cloud = Boomi-hosted and managed runtime, no infrastructure to maintain — used when the company doesn't want to manage servers.

**How to evaluate:** A senior candidate should also mention *why* you'd pick one over another (e.g., Molecule for production HA needs, Atom Cloud for simpler cost/maintenance tradeoffs), not just define the terms.

---

### Q2. "When a Map shape processes a document where the source has repeating elements (like multiple line items in an order), but your target profile is set up as a single non-repeating field — what actually happens to the extra data?"

**Correct/detailed answer:** Boomi will only map the *first* occurrence of the repeating source element into that single target field. All the other repeated values are **silently dropped** — no error, no warning. To handle this correctly, both the source and target profile elements need to be configured as repeating/looping, or a Data Process shape needs to be used first to flatten/restructure the data into the right shape.

**Why this matters:** This is a real production bug source — data quietly disappears with no error thrown. A senior developer should know this from experience, not guess.

---

### Q3. "If a Try/Catch shape catches an error inside a process, but you don't explicitly add anything after the Catch path (no Stop or Exception shape) — what status does the overall process execution report as: Success or Failure?"

**Correct/detailed answer:** It reports as **Success**, not Failure — because the error was "handled" by the catch path, Boomi doesn't automatically mark the whole run as failed. To make the process correctly show as failed (so alerting/monitoring catches it), you must explicitly add a Stop shape (configured to indicate failure) or an Exception shape after the Catch branch.

**Why this matters:** Teams have shipped integrations that "look green" in monitoring dashboards while silently failing underneath, because nobody added that explicit failure signal after the catch.

---

### Q4. "Do Dynamic Process Properties (DPPs) automatically carry over when your main process calls a sub-process? Or do you have to do something explicitly?"

**Correct/detailed answer:** No, DPPs do **not** automatically pass into a sub-process. You must explicitly configure Process Property inputs and outputs on the Sub-process shape to pass values in and get values back out. This is different from Document Properties, which travel automatically with the document itself as it flows between processes/sub-processes.

**Why this matters:** A common early-career mistake is assuming a DPP set in the parent process is "just there" inside the sub-process — leading to null/missing values that are hard to trace.

---

### Q5. "Inside a Map shape, if you use a Cross-Reference table to look up a value (say, converting an external status code to an internal code) and the incoming code isn't found in the table — what happens? Does it throw an error, or does something else happen?"

**Correct/detailed answer:** It returns an **empty/null value silently** — it does not throw an error or stop the process. This is a very common real-world bug: unmapped codes just produce blank fields downstream, and nobody notices until a report or a validation elsewhere breaks. Best practice is to add a Decision shape right after the map to explicitly check for blank/null values on that field, and route it to proper error handling instead of letting it flow through silently.

---

### Q6. "You have a process that produces 1,000 documents, then runs them through a Flow Control shape set to process 'one document at a time.' If document number 500 throws an error inside a Try/Catch — do documents 501 through 1000 still get processed?"

**Correct/detailed answer:** **Yes.** With Flow Control set to process documents individually, and a proper Try/Catch wrapping the risky shape, each document is handled independently. An error on document 500 (which gets caught) does not stop the remaining 500 documents from processing. This Flow Control + Try/Catch combination is the standard design pattern for "one bad record shouldn't kill the whole batch."

---

### Q7. "If your Boomi process is triggered by an inbound API call (a Listener/Web Services Server), and the caller's connection times out before Boomi finishes its work — does the Boomi process stop running, or does it keep going in the background?"

**Correct/detailed answer:** It **keeps running to completion** on the Atom — Boomi doesn't stop executing just because the caller stopped listening for a response. This matters practically: if a process does heavy/slow work but is called synchronously by an API, the caller may time out and think it failed, while Boomi is still finishing the job in the background (potentially causing confusion or duplicate retries from the caller side). For long-running work triggered synchronously, the better design is to send an immediate acknowledgment back to the caller and hand off the heavy lifting to an asynchronous sub-process.

---

### Q8. "How would you prevent an infinite loop in a process that calls a paginated API repeatedly (using something like a `nextPageToken`) if that API has a bug and never returns a null/empty token?"

**Correct/detailed answer:** Boomi does not automatically protect against this — you must build in a safeguard yourself. The standard pattern is a counter stored in a Dynamic Process Property, incremented on every loop iteration, checked against a hard maximum (e.g., 1000 iterations) using a Decision shape. If the limit is exceeded, force a Stop or Exception to end the process safely rather than looping forever and consuming resources.

---

### Q9. "If a scheduled process is set to run every 15 minutes, but a particular run takes 20 minutes to finish — what happens when the next scheduled trigger hits while the previous run is still going? Does Boomi wait, skip it, or run both at once?"

**Correct/detailed answer:** By default, Boomi will start the **new execution in parallel** — it does not automatically wait or skip. This can cause two instances of the same process to run against the same source data at the same time, which is a classic cause of duplicate records or race conditions. The fix is to build a "process lock" pattern — e.g., a flag or semaphore stored in a database or DPP, checked at the very start of the process, that causes the new run to skip or wait if a previous run is still marked active.

---

### Q10. "How do you make sure an integration is safe to retry — meaning if it fails halfway through and you re-run it, it doesn't create duplicate records on the target system?"

**Correct/detailed answer:** This is called **idempotency**. The key techniques are: (1) using an Upsert operation (update if exists, insert if not) on a unique business key, instead of a plain Insert/Create; and (2) for longer batches, checkpointing progress externally — e.g., writing which records have already been processed to a database table or tracking a high-watermark timestamp — so a restart can pick up only from where it left off instead of blindly reprocessing everything from scratch.

**Why this is a strong senior-level question:** Junior developers rarely think about this proactively; they only learn it after a production incident. If she brings this up unprompted earlier in the interview, that's a strong positive signal.

---

### Q11 (Scenario — best question to save for last). 

**Ask exactly this:**
> "Design a process for me: Every 15 minutes, pull new orders from a REST API that returns paginated results. Validate each order — reject it if the total amount is negative or the customer ID is missing. Transform each valid order into your internal schema, then upsert it into a database. If one record fails validation, log it separately for manual review — but don't let that one bad record stop the rest of the batch from processing."

**What a genuinely senior candidate should mention, ideally without you prompting each piece individually:**
- **Pagination handling** — looping through pages using something like `nextPageToken`, tracked via a Dynamic Process Property, with a safety limit to avoid infinite loops (ties back to Q8)
- **Flow Control** to process documents individually/in manageable batches (ties back to Q6)
- **Try/Catch** around the per-record validation and transformation logic, so one bad record doesn't kill the whole run
- **Routing bad records** to a separate path (Message/Notify or an error-logging sub-process) instead of stopping everything
- **Idempotent Upsert** into the database, not a plain Insert (ties back to Q10)

**How to score this:** If she naturally covers 4 or 5 of these pieces on her own, that's excellent — genuinely senior. If she needs you to prompt each piece one at a time ("what about pagination... what about bad records...") she's likely mid-level at best, having some exposure but not independent design experience.

---

## 4b. Additional Deep Boomi Shape & Scenario Questions (30 More)

Use these to go even deeper. You don't need to ask all 30 in one interview — pick 8-10 based on how she's performing on the earlier ones. If she's breezing through, use the harder ones (Q20+) to really push her limit.

---

### Q12. "What's the actual difference between a Web Services Server listener process and a Web Services Client connector call? When would you use each?"

**Detailed answer:** A Web Services Server (Listener) is used when Boomi is *receiving* a request — i.e., an external system calls into Boomi to trigger a process (Boomi is the API provider/server). A Web Services Client connector is used when Boomi is *initiating* a call outward to consume someone else's API (Boomi is the API consumer/client). Use Server when other systems need to push data into Boomi in real time; use Client when Boomi needs to pull data from or send data to an external system.

---

### Q13. "What is Document Cache in Boomi, and how does it differ from just holding data in a Dynamic Process Property?"

**Detailed answer:** Document Cache is a temporary storage mechanism that persists actual documents (not just simple string values like a DPP) across process executions or between shapes, and can be shared across processes. It's used when you need to store and later retrieve larger sets of structured data — e.g., caching a lookup dataset pulled once at the start of a batch run instead of querying the source system repeatedly. DPPs are meant for small scalar values (like a status flag or counter), not for holding full datasets.

---

### Q14. "How would you handle a scenario where your target system's API can only accept 50 records per call, but you're processing a batch of 5,000 records? Walk me through your shape design."

**Detailed answer:** Use a Data Process (or Flow Control) shape to break the 5,000 records into batches of 50, then loop the batches through the connector call sequentially. Track batch success/failure so a failure in one batch of 50 doesn't require re-sending all 5,000 — only the failed batch needs retrying. This also avoids overwhelming the target API and keeps memory usage manageable on the Atom.

---

### Q15. "What is the purpose of the Set Properties shape, and how is it different from configuring properties directly on a connector shape?"

**Detailed answer:** Set Properties shape lets you dynamically set connector-level properties (like a file name, a dynamic endpoint URL, or a header value) at runtime, based on data in the document or a process property — instead of hardcoding them in the connector's static configuration. This is essential when, for example, the output filename needs to include today's date or a customer ID that's only known at runtime.

---

### Q16. "If you're processing a large XML file (say 2GB) using standard document handling instead of streaming, what's likely to happen to the Atom, and how would you redesign it?"

**Detailed answer:** Loading a 2GB file as a single in-memory document is very likely to cause high memory pressure or an out-of-memory error on the Atom, since Boomi by default loads documents into memory for processing. The fix is to use large file / streaming-capable handling — splitting the file into smaller chunks before processing (e.g., via a Data Process Split shape configured for large files), or using connectors/profiles that support streaming rather than full in-memory loads, and increasing Atom JVM heap size as a secondary mitigation, not the primary fix.

---

### Q17. "Explain what a Trading Partner component is used for, and when you'd need one versus a normal connector."

**Detailed answer:** Trading Partner components are used specifically for B2B/EDI-style integrations, where you're exchanging structured documents (like EDI 850, 810) with external business partners, each of which may have different communication settings (AS2, SFTP, etc.) and document standards. You'd use Trading Partner setup instead of a plain connector when you need to manage multiple partners with different endpoints/credentials/document formats under one integration, with partner-specific configuration handled centrally rather than hardcoded per process.

---

### Q18. "What's the difference between a Splitter and a Data Process 'Split' operation? Are they interchangeable?"

**Detailed answer:** Boomi profiles/documents can be split into multiple documents at different points for different reasons — a Splitter typically works at the profile/document level to break repeating elements into individual documents as they're read in (e.g., splitting an XML file with many `<Order>` elements into one document per order), while Data Process Split is a shape you explicitly place in the process flow to split an existing document into parts based on configured criteria. They achieve a similar end result (many documents from one) but are configured and triggered differently — one happens naturally as part of reading a profile, the other is an explicit processing step you control mid-flow.

---

### Q19. "How do you handle a situation where the same Boomi process needs to behave slightly differently in Dev vs. Test vs. Production — for example, calling a sandbox API URL in Dev but the live URL in Production?"

**Detailed answer:** Use Environment Extensions — externalized, environment-specific values (like connector URLs, credentials, file paths) that are set per environment (Dev/Test/Prod) without changing the actual process logic. The process itself stays identical across environments; only the extension values differ. This avoids the risk of deploying a process with a hardcoded Dev URL accidentally into Production.

---

### Q20. "What happens if two developers are working on the same process in Boomi at the same time and both try to save changes — does Boomi merge the changes, block the second save, or overwrite silently?"

**Detailed answer:** Boomi generally does not do a smart merge of concurrent edits — depending on setup, the second person to save risks overwriting the first person's changes, since there's no field-level merge like in some code version control systems. Best practice for teams is to avoid simultaneous editing of the same component, use component locking/checkout conventions if available, and rely on Boomi's revision history to recover a previous version if an overwrite happens.

---

### Q21. "Explain what happens during a 'redeploy' versus a fresh 'deploy' of a process that's already running in Production. Is there any downtime or in-flight execution risk?"

**Detailed answer:** Redeploying an already-running process updates the process definition on the Atom; any executions already in progress at the moment of redeploy may continue on the old version or could behave unpredictably depending on timing, while new executions after the redeploy use the updated version. For processes with in-flight long-running executions (e.g., triggered by a Listener), it's safer to redeploy during a low-traffic window, and for scheduled processes, avoid redeploying right around a scheduled trigger time to prevent inconsistent behavior mid-run.

---

### Q22. "How would you design a process to detect and handle duplicate inbound messages — for example, if a webhook fires twice for the same event due to the sender's retry logic?"

**Detailed answer:** Extract a unique identifier from the incoming message (e.g., an event ID or order ID) and check it against a persisted store (a database table or Document Cache) of already-processed IDs before continuing. If the ID has already been seen, short-circuit the process (skip further processing) instead of reprocessing. This is a deduplication pattern that complements idempotent upserts — even if the target system's upsert would prevent a duplicate record, this avoids wasted processing and duplicate side-effects like notifications.

---

### Q23. "What's the difference between using a Query operation and a Get operation on a Database or Salesforce connector?"

**Detailed answer:** A Get operation typically retrieves a record (or set of records) directly by a known identifier/key. A Query operation lets you retrieve records based on filter criteria/conditions (like a WHERE clause) rather than a specific known ID — used when you need to search or retrieve a variable set of matching records rather than one specific known record.

---

### Q24. "If your process needs to call three different external APIs and combine their results into one output document, how would you design it — sequential connector calls, or something else?"

**Detailed answer:** If the three calls are independent of each other (don't depend on each other's results), use a Branch shape to call them in parallel rather than sequentially, improving performance since you're not waiting on each API one after another. After the branches complete, use a Data Process Combine (or a Map/scripting step) to merge the three results into a single output document. If one call depends on the output of another, they must be sequential instead.

---

### Q25. "How would you securely handle a scenario where an external partner requires mutual TLS (client certificate authentication) for their API?"

**Detailed answer:** Configure the client certificate in Boomi's certificate/keystore management within the connector's SSL/TLS settings, referencing the appropriate certificate component rather than hardcoding certificate data inline. The certificate should be environment-specific (via Environment Extensions) so Dev/Test/Prod each use their own certs, and access to the private key/certificate store should be restricted based on least-privilege principles within the Boomi account.

---

### Q26. "Explain what happens in Boomi's execution model when you have a Notify shape configured to alert on failure, but the process itself crashes catastrophically (e.g., Atom runs out of memory) before reaching the Notify shape. Would the alert still fire?"

**Detailed answer:** No — if the Atom itself crashes or the process fails so severely that it never reaches the Notify shape in the process flow, that in-process Notify logic will not execute, since it's just another shape in the flow that needs to be reached. This is why relying solely on in-process Notify shapes for critical failure alerting is risky; production-grade monitoring typically also uses Atom-level monitoring/alerting (e.g., Boomi's Atom Management alerts, or external monitoring hitting Boomi's execution status APIs) as a second layer, independent of whether the process itself completes gracefully enough to reach its own Notify shape.

---

### Q27. "What's the difference between a 'Test Mode' execution and a real Production execution in Boomi? What are the risks of only testing in Test Mode before going live?"

**Detailed answer:** Test Mode lets you run a process manually from Build/Test view with sample data and inspect the document at each shape (great for debugging logic), but it may not fully replicate production-scale data volume, concurrency, environment-specific extension values, or trigger-based execution behavior (e.g., how a Listener behaves under real concurrent calls). Relying only on Test Mode risks missing scale-related bugs (memory pressure with real data volume), environment-config mismatches, and concurrency issues that only appear under real production load or triggers.

---

### Q28. "If a JSON profile's structure changes slightly — say, a nested object becomes an array — but you don't update the Boomi profile, what happens when the process runs?"

**Detailed answer:** The process is likely to either fail to parse correctly or silently misinterpret the data, because Boomi's profile defines the expected structure and a structural mismatch (object vs. array) usually isn't self-correcting — the mapping downstream may get null/blank values, throw a parsing error, or in some cases map incorrectly without an obvious error. This is why schema/contract changes from source systems need proactive coordination — the profile needs to be updated and tested whenever the source system changes its JSON/XML shape, rather than assuming Boomi will adapt automatically.

---

### Q29. "How would you design an integration that needs to run a full data reconciliation (e.g., comparing all records between two systems) once a week, given that this could involve very large datasets on both sides?"

**Detailed answer:** Rather than pulling the entire dataset from both systems into Boomi and comparing in memory (which risks huge memory usage), a better design pulls data in manageable batches/pages from each side, uses a database or staging table as an intermediate comparison layer (loading records with keys and hash/checksums of relevant fields rather than full records), and then queries for mismatches at the database level, which is far more efficient than doing a full in-memory diff inside Boomi itself.

---

### Q30. "Explain what happens to error handling if you nest a Try/Catch inside a Branch shape, and one branch's Try/Catch catches an error — does that affect the process status of the other branches, or the overall process?"

**Detailed answer:** Since branches execute independently, a caught error in one branch (properly handled by its own Try/Catch) generally does not affect the execution or reported status of the other parallel branches — each branch's error handling is scoped to itself unless you've explicitly built cross-branch communication (e.g., via a shared DPP checked after branches rejoin) to propagate a failure signal to the overall process status.

---

### Q31. "What's the risk of using a hardcoded file path (like `C:\integration\output\file.csv`) directly in a Disk connector instead of using a dynamic/environment-based path?"

**Detailed answer:** A hardcoded path ties the process to one specific Atom's local filesystem structure — if the process is redeployed to a different Atom (different server/OS, like moving from a Windows dev machine to a Linux production Atom), the path may not exist or may be structured differently (e.g., backslashes vs. forward slashes), causing the process to fail. Best practice is to use Environment Extensions or dynamic properties for file paths so they're portable across Atoms and environments.

---

### Q32. "How would you handle rate-limited or quota-limited SaaS APIs (like Salesforce, which has daily API call limits) in a high-volume Boomi integration, to avoid exceeding the quota?"

**Detailed answer:** Batch operations wherever the connector/API supports bulk calls (e.g., Salesforce Bulk API instead of making one API call per record), track API call counts via a DPP or external counter if approaching a known daily limit, and build in throttling/backoff logic that respects the API's rate-limit headers or documented limits — proactively slowing down rather than hitting a hard quota error mid-batch and having the whole run fail.

---

### Q33. "What's the danger of using `SELECT *` equivalent (pulling all fields) from a source database connector when you only need 3 out of 30 columns, especially at scale?"

**Detailed answer:** Pulling unnecessary fields increases the size of every document flowing through the process, which increases memory usage on the Atom, network transfer time, and processing overhead in every downstream shape (Map, scripting, etc.) — at high volume, this compounds significantly. Best practice is to query only the specific fields actually needed downstream, keeping documents as lean as possible.

---

### Q34. "If a process is deployed and running fine, but someone modifies the *profile* (not the process) that it references — for example, adding a new required field to the source JSON profile — what's the risk?"

**Detailed answer:** Even without touching the process itself, changing a shared profile can break every process referencing that profile, because the profile defines the expected structure — a downstream Map that was working fine may suddenly get an unexpected field, and if the change is on the target profile requiring a new field, previously-working data may now fail transformation or delivery until every referencing process is updated. This is why profile changes need the same rigor and testing as process changes, especially when profiles are shared/reused across many processes.

---

### Q35. "How do you decide when to build a custom connector via Boomi's Connector SDK versus using a generic HTTP/REST connector to hit the same API?"

**Detailed answer:** A generic HTTP/REST connector is faster to set up and fine for simple, one-off, or low-reuse integrations. A custom connector (via the SDK) makes sense when the same external system is integrated with repeatedly across many processes/projects, and you want to encapsulate authentication, pagination, and error-handling logic once in a reusable, governed component rather than re-implementing HTTP call logic manually in every process — trading upfront development effort for long-term reusability and consistency.

---

### Q36. "Explain what a 'race condition' would look like specifically in a Boomi context, in your own words, and describe one way you've seen it happen or could happen."

**Detailed answer (what a strong answer sounds like):** A race condition happens when two things that can run at the same time (like two branches, or two overlapping scheduled runs of the same process) both read and then write shared state (like a DPP counter, or the same target record) without coordination, so the final outcome depends on unpredictable timing rather than deterministic logic — for example, two overlapping scheduled runs both reading "last processed timestamp = X" before either updates it, so both process the same batch of new records, causing duplicates. A strong candidate can explain this in their own words with a concrete example, not just recite the definition.

---

### Q37. "If you needed to migrate 50 Boomi processes from one Boomi account to another (e.g., due to a company merger), what would your high-level approach be, and what are the biggest risks?"

**Detailed answer:** High-level approach: export/package components (processes, profiles, connectors, cross-reference tables) — typically via Boomi's packaged component/deployment export features — then import into the target account, remap any account-specific references (like Atom IDs, connection credentials, environment extensions) which won't carry over automatically, and re-test thoroughly in the new account before cutover. Biggest risks: broken references to components not properly included in the migration package, credentials/certificates that must be manually re-entered (not exported for security reasons), and environment-specific configuration (extensions) needing to be rebuilt per environment in the new account rather than assumed to transfer automatically.

---

### Q38. "In your own experience, describe one real production incident you were involved in with a Boomi integration — what broke, how did you find the root cause, and what did you change afterward to prevent it happening again?"

**Purpose:** This is a pure judgment/experience question — there's no "correct" textbook answer. Use this specifically to separate genuine hands-on senior experience from someone who has only studied Boomi concepts. A real practitioner will have a specific, detailed story (a specific bug, a specific fix, a specific process change like adding monitoring or idempotency afterward). Someone without real production experience will struggle to answer this at all, give a vague/generic answer, or describe a "textbook" scenario rather than something they personally lived through.

---

### Q39. "How do you approach documenting a Boomi integration for other developers who might maintain it after you — what do you consider essential to document, versus what's obvious from the process canvas itself?"

**Detailed answer:** The process canvas itself shows the "what" (the shapes and flow), but it typically doesn't capture the "why" — business rules behind validation logic, why a particular retry/error-handling approach was chosen, what the source/target systems' quirks or limitations are, and any non-obvious dependencies (like a specific field format a partner system requires). A good developer documents these business-context and design-decision items separately (in a wiki, README, or Boomi's component notes/comments) rather than assuming the process diagram is self-explanatory to the next person.

---

### Q40. "Last one — if I gave you a Boomi process built by someone else with no documentation, and asked you to add a new field to the output without breaking anything, what's your step-by-step approach to safely understanding and modifying it?"

**Detailed answer (what a strong answer includes):** First, trace the process end-to-end using Test Mode with sample data to see the actual document shape at each step. Identify the relevant Map shape(s) that build the current output, and check the source profile to confirm the new field is available upstream (or needs to be added to a source query/profile first). Make the change in a copy/new version rather than editing the live version directly if possible, test thoroughly with sample data covering edge cases (nulls, repeating elements) before touching the target profile, and check whether any other processes share the same profile/component that could be affected by the change. A senior candidate emphasizes caution around shared components and testing before touching production-connected pieces — not just "I'd find the Map shape and add the field."

---

## 4c. Basic Shape Q&A (Warm-up — use these FIRST if she's less senior, or skip if she handles Q1-Q40 well)

Use these as a quick baseline check before the deep questions, especially if her confidence seems shaky early on.

**B1. What is the difference between Atom, Molecule, and Atom Cloud?**
A: Atom is a single-node runtime engine for executing processes. Molecule is a clustered, multi-node version of Atom for high availability and load balancing. Atom Cloud is Boomi's own hosted/managed runtime — you don't manage the infrastructure.

**B2. What does the Map shape do, and what's a Cross-Reference table used for inside it?**
A: Map shape transforms data from a source profile to a target profile field-by-field. A Cross-Reference table is a lookup table (like a mini database) used inside a map to convert values — e.g., mapping external country codes ("US") to internal IDs ("001").

**B3. What's the difference between Decision shape and Business Rules shape?**
A: Decision shape evaluates a single simple condition (true/false, two branches). Business Rules shape evaluates multiple conditions with AND/OR logic against document data in one shape, avoiding nested Decision shapes.

**B4. What is the Try/Catch shape used for?**
A: It catches errors from shapes inside it (like a connector call) so the whole process doesn't fail. You can route the caught error to a Catch path — e.g., log it, notify someone, or continue processing other records.

**B5. Difference between Document Properties and Dynamic Process Properties?**
A: Document Property is scoped to a single document/record and travels with it through the process. Dynamic Process Property (DPP) is scoped to the whole process execution and is shared across all documents in that run.

**B6. What does the Flow Control shape do?**
A: Controls how documents move through the process — e.g., process one document at a time vs. all together, or limit how many documents pass through per execution.

**B7. What is the Branch shape used for?**
A: Splits execution into multiple parallel paths so different actions can happen simultaneously (e.g., write to a database AND send a notification at the same time) instead of sequentially.

**B8. Difference between Exception shape and Stop shape?**
A: Exception shape deliberately throws an error, marking the process as failed and triggering any configured alerts/notifications. Stop shape just halts execution at that point without marking it as an error.

**B9. What is the Message shape used for?**
A: To send custom text/data — commonly combined with a Notify step to alert a distribution list, email, or webhook (e.g., Slack/Teams) about process status or failures.

**B10. What's the Data Process shape used for?**
A: Bulk operations on documents — combining multiple documents into one, splitting one into many, sorting, or specialized operations like PGP encryption/decryption and zip/unzip.

**B11. How do you handle pagination when calling a REST API that returns paged results?**
A: Use a loop (Branch or a looping sub-process) that checks for a nextPageToken/nextPageUrl in the response, stores it in a Dynamic Process Property, and re-calls the connector until no more pages are returned.

**B12. What's the difference between a Connector shape on canvas vs. a Connector Call shape?**
A: A Connector shape is configured directly in that process. A Connector Call shape references a reusable Connector Action defined separately — better for reusability and central governance when multiple processes call the same operation.

**B13. How do you achieve idempotency in a Boomi upsert process (avoiding duplicate records on retry)?**
A: Use an Upsert operation (update-if-exists, insert-if-not) keyed on a unique business ID, rather than a plain Create/Insert — so re-running the same batch doesn't create duplicates.

**B14. When would you use custom Groovy/JavaScript scripting instead of built-in shapes?**
A: When logic is too complex for standard shapes — e.g., custom string parsing, complex conditional transformations, or calling external libraries not natively supported by Boomi shapes.

---

## 4d. Groovy Scripting Questions (specific to Boomi custom scripting steps)

Ask these if she claims any Groovy experience. They test whether she can actually write/read Groovy, not just know it exists.

**G1. "In a Boomi Custom Scripting shape, how do you actually get the incoming document's data into your Groovy script, and how do you set the output back?"**
A: Boomi passes data to the script via `dataContext` (or similar Boomi-provided objects depending on version) which gives access to an array/list of input streams; you read the input stream (e.g., convert to a String), process it, then write the result to an output stream and add it back via the data context so it flows to the next shape. The exact API differs slightly by Boomi version, but the key concept is: scripts work with streams, not plain variables, and you must explicitly write your result back to the output collection or the document is lost.

**G2. "How would you access a Dynamic Process Property from inside a Groovy script, and how would you set one?"**
A: Using the `ExecutionUtil` class Boomi provides — something like `ExecutionUtil.getDynamicProcessProperty("propName")` to read, and `ExecutionUtil.setDynamicProcessProperty("propName", value, false)` to write. A candidate with real experience should recall this pattern (exact syntax may vary slightly), not just say "I'd use a variable."

**G3. "Write (or describe) a simple Groovy script that checks if a field called 'customerId' is missing or blank in the incoming document, and throws a clear error if so."**
A (expected logic, doesn't need to be syntactically perfect):
```groovy
for (int i = 0; i < dataContext.getDataCount(); i++) {
    InputStream is = dataContext.getStream(i)
    String content = is.text
    if (!content.contains("customerId") || content.trim() == "") {
        throw new Exception("Missing customerId in document " + i)
    }
    dataContext.storeStream(new ByteArrayInputStream(content.bytes), dataContext.getProperties(i))
}
```
**What to evaluate:** Not exact syntax — evaluate whether her described logic shows she understands looping through documents, checking a condition, and throwing a descriptive error. If she says "I've only ever copy-pasted existing scripts and tweaked a value," that confirms limited independent scripting ability — note this clearly in the feedback.

**G4. "If your Groovy script throws an unhandled exception, and there's no Try/Catch wrapping that Custom Scripting shape — what happens to the process?"**
A: The process fails at that shape and reports as Errored in Process Reporting, the same as any other shape failure — Groovy exceptions aren't handled any differently by Boomi's execution engine than a connector error, so the same Try/Catch wrapping practices apply.

**G5. "Have you ever had to debug a Groovy script that was silently producing wrong output (not throwing an error, just wrong data)? How did you approach debugging it?"**
**Purpose:** Open-ended, judgment-based — listen for a real approach (e.g., adding a Message shape to output intermediate values, using Test Mode to inspect the document after the script step, adding print/log statements). A candidate who has only edited existing scripts may not have a real debugging story here.

---

## 4e. Small Hands-On Tasks (5-10 min — pick 2 depending on time)

Have her actually type these live (screen share or shared editor), not just talk through them. This is the best way to separate real hands-on ability from talked-about knowledge.

**Task 1 — Null-safe field check (Java or Groovy, her choice)**
"Write a small function that takes a Map (or a simple object) representing an order with fields `customerId` and `amount`. Return `true` if the order is valid (customerId is not null/empty AND amount is greater than 0), otherwise `false`."

Expected shape of a correct answer:
```java
public boolean isValidOrder(String customerId, double amount) {
    return customerId != null && !customerId.trim().isEmpty() && amount > 0;
}
```

**Task 2 — Simple pagination loop (pseudocode or real code)**
"Write pseudocode (or real code) for a loop that keeps calling a `fetchPage(pageToken)` function, collecting results, until the returned `nextPageToken` is null — and add a safety limit so it can't loop forever."

Expected shape of a correct answer:
```java
String token = null;
int maxIterations = 1000;
int count = 0;
List<Object> allResults = new ArrayList<>();

do {
    Response response = fetchPage(token);
    allResults.addAll(response.getResults());
    token = response.getNextPageToken();
    count++;
    if (count >= maxIterations) {
        throw new RuntimeException("Max pagination iterations exceeded — possible API bug");
    }
} while (token != null);
```
**What to evaluate:** Does she add the safety limit herself, unprompted? That directly echoes Q8/Q9 from the deep Boomi section — a candidate who adds it here without being told is showing she genuinely internalizes that pattern, not just recites it as an answer.

**Task 3 — Duplicate/dedupe check (simple, quick)**
"Given a list of order IDs that may contain duplicates, write code to return only the unique order IDs."

Expected shape of a correct answer:
```java
Set<String> uniqueIds = new HashSet<>(orderIds);
```
or with a stream: `orderIds.stream().distinct().collect(Collectors.toList());`

**What to evaluate:** Very simple — mainly checks basic Java/Groovy fluency and whether she overcomplicates a simple problem (a red flag) or solves it cleanly.

---

## 5. Scoring Guide (Quick Reference)

- **Strong / Senior-level:** Explains the *why* behind behavior, not just definitions. Gives real project examples unprompted. Catches edge cases (frog day-8 logic, guard clause in code) without hints. On Boomi questions, describes actual bugs/incidents she's hit, not textbook answers.
- **Average / Mid-level:** Gets correct definitions but struggles to explain *why* something behaves that way or what breaks if misused. Solves the frog problem correctly but needs a nudge on the day-8 nuance. Java code works but doesn't consider edge cases unless asked.
- **Weak / Junior or overstated experience:** Gives vague, generic, or memorized-sounding answers. Cannot connect Boomi concepts to a real project she's worked on. Struggles to translate the frog word-problem into working code without heavy hints. On the deep Boomi Q&A (Q1–Q11), guesses or goes quiet on more than half.
