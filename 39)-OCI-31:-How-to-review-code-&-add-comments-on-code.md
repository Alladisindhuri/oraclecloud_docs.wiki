# 📖 CODE REVIEWS & COLLABORATION
This document serves as the standard operating procedure for performing code reviews within our DevOps and Cloud Infrastructure team. Code reviews are the "Gatekeeper" of quality, ensuring that every change is secure, efficient, and well-documented.
## 1. TECHNICAL EXECUTION: HOW TO REVIEW
To begin, go to the Pull Request (PR) and click the "Files changed" tab.

### A. Adding Line Comments
Action: Hover over a line, click the blue (+) icon.

The "Batch" Rule: ALWAYS click [Start a review] instead of "Add single comment."

Why? This holds your comments in a "pending" state so the author gets one notification at the end instead of 20 separate emails.

### B. Using Code Suggestions
Use the [±] icon in the comment toolbar.

It wraps your code like this: ```suggestion new_code_here ```

Benefit: The author can click "Apply" to merge your fix instantly.

## 2. REVIEW SCENARIOS: WHAT TO LOOK FOR

### Scenario A: Security & Safeguarding (The "Secret" Check)
Focus: Cloud Credentials.

The Check: Look for Hardcoded IDs (Azure Subs, GCP Projects, OCI OCIDs).

Requirement: 1. IDs must be in variables.tf. 2. Values must be loaded via .env. 3. .gitignore must block .json or .pem files.

### Scenario B: Networking (The "Routing" Check)
Focus: Hub-Spoke Integrity.

The Check: Look for Asymmetric Routing.

Requirement: Ensure User-Defined Routes (UDRs) force return traffic back through the Hub Firewall.

Performance: Check that Transit Time (TT) isn't increased by unnecessary hops.

## 3. SUBMITTING THE DECISION

Click [Finish your review] at the top right.

<img width="847" height="191" alt="image" src="https://github.com/user-attachments/assets/61616762-3267-49ec-998c-c03842cf2bef" />

## 4. CRITICAL Q&A (THE "WHY")
### Q1: Why is "Request Changes" mandatory for hardcoded IDs?
Answer: Hardcoding an OCID or Subscription ID "locks" the code to one person's account. It makes the code non-portable and creates a security risk if that ID reveals private environment details.

### Q2: Why check for Asymmetric Routing in Hub-Spoke?
Answer: In OCI/Azure, if traffic goes to a Spoke via a Firewall but returns directly (bypassing the Firewall), the Firewall will drop the packet because it doesn't recognize the return state. This causes a total connection failure.

### Q3: Why is the terraform plan output needed in the PR?
Answer: It acts as a "Proof of Work." It allows the reviewer to see if the code change will [Destroy] or [Modify] resources before the code is merged.

## 🛡️ FINAL REVIEWER CHECKLIST
[ ] No Hardcoding: Are all IDs replaced with var.name?

[ ] Safeguarding: Is the .env referenced and .gitignore updated?

[ ] Symmetry: Does the network routing avoid Asymmetry?

[ ] Documentation: Is there a corresponding update in this Wiki?

<img width="1896" height="844" alt="image" src="https://github.com/user-attachments/assets/6c72636b-099c-42ed-9104-5c4cc7917f75" />

Open a file and click on History

<img width="1899" height="860" alt="image" src="https://github.com/user-attachments/assets/070c2d35-b0cd-45ac-ad0f-0d2188ba941a" />

<img width="1905" height="949" alt="image" src="https://github.com/user-attachments/assets/81db90f5-74a3-4140-85b9-51ec9aa7ea74" />

<img width="1897" height="841" alt="image" src="https://github.com/user-attachments/assets/769841fe-013e-42b5-9bbf-48cc98942fa6" />
