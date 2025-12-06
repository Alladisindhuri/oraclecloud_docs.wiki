# Budget in OCI

In Oracle Cloud Infrastructure (OCI), a budget is a way to set soft spending limits, track costs across compartments or tags, and receive alerts when usage approaches or exceeds those limits.

## 🌐 What Budgets Do in OCI

- Soft Limits: Budgets don’t block usage but help you monitor and control spending by setting thresholds.

- Scope Options: 

### You can apply a budget to:

- Compartments (including the root compartment)

- Tags (to track costs across resources with the same tag)

- Child Tenancies (if you’re in an organization with multiple tenancies)

- Alerts: OCI evaluates budgets every 24 hours and sends notifications when thresholds are crossed.

- Visibility: All budgets and spending can be viewed in one place in the OCI Console.

### 🛠️ How to Create a Budget

- Navigate to Billing & Cost Management → Budgets.


<img width="1919" height="672" alt="image" src="https://github.com/user-attachments/assets/5c4aa6cc-2192-4804-9e8f-e620aec966be" />

<img width="1915" height="868" alt="image" src="https://github.com/user-attachments/assets/8c705010-5952-4efb-bd07-a6647f6bdd49" />


- Click “Create Budget.”

- Choose Scope:Compartment/Tag
Here selecting scope as Compartment.


<img width="1916" height="856" alt="image" src="https://github.com/user-attachments/assets/4c872a75-bc75-4ef0-9f26-c5f2d677044e" />


- Enter Details:

- Name, Description, Budget amount (monthly or custom)

<img width="1919" height="870" alt="image" src="https://github.com/user-attachments/assets/2be78bbc-7f3e-4773-8386-8dd4a0d3a61b" />


- Set Alerts: Define thresholds (e.g., 80%, 100%) to trigger notifications to emails.

<img width="1889" height="830" alt="image" src="https://github.com/user-attachments/assets/b4cfb9c5-905b-4829-858a-03b318f242cd" />

- Add Tags

<img width="1913" height="860" alt="image" src="https://github.com/user-attachments/assets/f50127fe-9c89-4d41-bb7f-d93f6c5f76aa" />


### ⚠️ Risks & Best Practices
- Not Enforced: Budgets are advisory only—they don’t stop resources from consuming beyond limits. Always combine with governance policies.

- Granularity: Apply at compartment level rather than applying at root compartment level. Budgets can also be set at Tag level.

- Tagging Strategy: Consistent tagging is critical if you want budgets to track specific workloads.

- Alert Frequency: Alerts are evaluated once every 24 hours, so sudden spikes may not be caught immediately.

- Governance Tip: Pair budgets with Cost Analysis and Usage Reports for full visibility.

### 📊 Example Use Case
Imagine you want to monitor a project running in a compartment called DevProject:

- Create a budget scoped to DevProject.

- Set a monthly limit of $500.

- Configure alerts at 75% and 90%

- OCI will notify you if spending trends toward or exceeds those thresholds.
