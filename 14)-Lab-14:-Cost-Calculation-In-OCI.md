# Cost Calculation In OCI

In Oracle Cloud Infrastructure (OCI), cost calculation is done using the OCI Cost Estimator tool, which lets you model expenses based on compute, storage, networking, and database usage. Costs are calculated per resource (OCPU, GB, TB, etc.) and aggregated to give you a monthly estimate.

## OCI Cost Calculation steps:
1. Click on Navigational Menu.

2. Click on Billing and Cost Management


<img width="1896" height="902" alt="image" src="https://github.com/user-attachments/assets/d3fdef9d-59e8-495e-a15e-479582572fb3" />

3. Click on "Cost Analysis". Cost Analysis page will be opened.

<img width="1917" height="840" alt="image" src="https://github.com/user-attachments/assets/d50e0179-c926-43b2-b735-84d9b0d74653" />

4. Click on Add Filter. Select Tag. Ui form appers. Select the appropriate Tag Namespace. Tag key and value. Click on Select.


<img width="1807" height="907" alt="image" src="https://github.com/user-attachments/assets/b3cc3be2-cb33-40a8-ad21-38b77094ca1b" />


5.Click on Apply. You can see the cost.

  <!-- 
🧮 How OCI Cost Calculation Works
- Compute (VMs, Bare Metal, Containers):
- Charged per OCPU per hour and memory per GB per hour.
- Different shapes (VM.Standard, BM.Standard, GPU) have different rates.
- Storage:
- Block Storage: Charged per GB per month.
- Object Storage: Standard vs. Archive tiers, charged per GB stored and per request.
- File Storage: Charged per GB per month.
- Networking:
- Data Transfer Out: Charged per GB depending on destination (same region, cross-region, internet).
- Load Balancer: Charged based on bandwidth and shape.
- Databases & Services:
- Autonomous Database: Charged per OCPU per hour plus storage.
- Exadata Cloud Service: Premium pricing based on configuration.
- Other Services:
- Monitoring, logging, and analytics may have usage-based costs. 


📊 Using the [OCI Cost Estimator]

Oracle provides an official OCI Cost Estimator where you can:

- Select services (Compute, Storage, Networking, Database).

- Input configuration details (OCPUs, memory, GB storage, bandwidth).

- Get an estimated monthly cost.

- Save scenarios for comparison.

For example:
- VM.Standard2.4 (4 OCPUs, 60 GB RAM) running 24/7 → ~$120/month.
- 100 GB Block Storage → ~$4/month.
- 1 TB outbound data transfer to internet → ~$42/month.

⚠️ Risks & Best Practices

- Risk: Costs can spike if workloads scale unexpectedly (e.g., autoscaling compute).

- Risk: Data transfer charges are often underestimated—especially cross-region traffic.

- Best Practices:

- Use budgets and alerts to monitor spend.

- Apply compartment-level granularity for tracking costs by project.

- Leverage tag-based budgets for cross-compartment workloads.

- Regularly review usage reports and cost analysis dashboards.

🛠️ Example Scenario
Suppose you deploy:
- 2 × VM.Standard2.2 (2 OCPUs, 30 GB RAM each) → ~$60/month.
- 500 GB Block Storage → ~$20/month.
- 2 TB outbound internet traffic → ~$84/month.
Total Estimated Monthly Cost = ~$164.    -->

In short: OCI cost calculation is resource-based (OCPU, GB, TB) and best managed using the OCI Cost Estimator tool. Combine estimator modeling with budgets, tagging, and cost analysis for governance and predictability.
