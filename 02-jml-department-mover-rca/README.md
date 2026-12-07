GitHub File 2: 02-jml-department-mover-rca/README.md
Copy everything inside the box below and paste directly into 02-jml-department-mover-rca/README.md on
GitHub.
# Root Cause Analysis: SailPoint IIQ 8.2 Mover Workflow Failing on Department Transfers
## Executive Summary
During end-to-end Joiner-Mover-Leaver (JML) lab testing in **SailPoint IdentityIQ 8.2**,
authoritative HR CSV updates simulating an employee promotion/department transfer failed to
update the target Identity Cube or trigger the Mover Lifecycle Event. Troubleshooting spanned
three focused lab sessions and uncovered **two distinct bottlenecks**:
1. **Infrastructure Resource Starvation:** Uncapped Tomcat 9 JVM heap allocation exhausted host
memory (16GB RAM), causing severe UI hangs and stalled Refresh Identity Cube tasks.
2. **Schema Mapping Gap:** Unlike newer SaaS IGA platforms, SailPoint IIQ 8.2 does not include
`department` as an out-of-the-box searchable attribute on the `Identity` `ObjectConfig` schema.
---
## Environment Details
* **Platform:** SailPoint IdentityIQ 8.2
* **Web Container:** Apache Tomcat 9 on Windows (16GB Host RAM)
* **Database:** MySQL (`identityiq` database)
* **Authoritative Source:** Delimited File (HR CSV) connector
---
## Investigation Timeline & Diagnostic Steps
### Session 1: Symptom Isolation & Database Verification
* **Scenario:** After successfully onboarding 5 test identities via an authoritative HR CSV,
test user *"Alex"* was modified in the CSV to simulate a department promotion.
* **Actions Taken:**
* Executed **Account Aggregation** and **Refresh Identity Cube** tasks multiple times via the
IIQ GUI.
* Inspected the Identity XML directly through the **IIQ Debug Console (`/debug`)**.
* Queried the MySQL backend directly (`SELECT * FROM spt_identity WHERE name = '...'`) to
verify whether the attribute change was persisting at the database layer.
* **Observation:** Neither the UI, the `/debug` XML object, nor the `spt_identity` table
reflected the department promotion. Host system responsiveness degraded sharply under Tomcat +
MySQL load.
### Session 2: Resource Bottleneck Analysis
* **Actions Taken:**
* Rebooted the host OS, MySQL service, and Apache Tomcat 9 to clear potential Hibernate cache
locks and re-ran the aggregation/refresh cycle.
* Audited host hardware capacity via Windows CLI (`wmic` / `systeminfo`) to evaluate physical
RAM expansion options (16GB installed across 4 slots).
* **Observation:** Re-running the tasks still failed to propagate the `department` attribute,
and uncapped JVM memory usage continued to throttle local lab performance.
### Session 3: JVM Heap Tuning & Root Cause Discovery
* **Infrastructure Fix:** Configured `CATALINA_HOME/bin/setenv.bat` to cap Tomcat's JVM heap
allocation (`set JAVA_OPTS=-Xms1024m -Xmx2048m`), immediately stabilizing host responsiveness
and task execution speed.
* **Clean Baseline Test:** Performed a clean environment rebuild and onboarded a fresh test
identity (*"Adam"*) from the authoritative CSV, then attempted a department transfer.
* **Root Cause Identified:** Cross-checking IIQ 8.2's default `Identity` schema revealed that
**`department` is not mapped as a default Identity attribute out of the box**. Because the
attribute did not exist in the `Identity` `ObjectConfig` / Identity Mappings, the aggregation
engine ignored the incoming CSV column during attribute synchronization, and the Mover
Lifecycle Event had no mapped attribute change to evaluate.
---
## Resolution
1. **Added Extended Identity Attribute:** Used the **IIQ Console (`iiq console`)** and **Global
Settings > Identity Mappings** to define `department` as a searchable Identity attribute mapped
to the authoritative HR Delimited File source.
2. **Re-ran Aggregation & Identity Refresh:** Executed the HR Account Aggregation followed by
**Refresh Identity Cube** (with *Process Events* enabled).
3. **Validated Full JML Lifecycle:**
* **Joiner:** Verified birthright onboarding for all test users.
* **Mover:** Confirmed `department` updated cleanly in both the IIQ UI and `spt_identity`
table, firing the Mover workflow.
* **Leaver:** Executed termination workflow for test user *"Adam"* to validate end-to-end
offboarding and access revocation.
---
## Key Takeaways for Enterprise IAM Operations
* **Never assume standard HR fields are pre-mapped in IIQ:** Always audit `ObjectConfig`
(`Identity`) and Identity Mappings before building Lifecycle Event triggers around attributes
like `department`, `costCenter`, or `jobTitle`.
* **Separate infrastructure latency from logic bugs:** Capping JVM heap (`-Xmx2048m`) in lab
and lower environments prevents memory thrashing from masking genuine configuration issues.
* **Verify across all three tiers:** Confirming state across **UI -> `/debug` XML ->
`spt_identity` SQL** rapidly isolates whether a failure occurs during ingestion, Hibernate
persistence, or workflow evaluation.
