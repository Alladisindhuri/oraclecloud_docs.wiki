# Tags in OCI
<HTML><HEAD></HEAD><BODY><!--StartFragment --><p>OCI Tags and Tag Namespaces</p>
<p>📌 Overview</p>
<p>Tags in Oracle Cloud Infrastructure (OCI) are metadata you attach to resources to improve <strong>organization, governance, automation, and cost tracking</strong>.<br/>
Tag namespaces are logical containers that group related tags, ensuring <strong>consistency and enforceability</strong> across your tenancy.</p>
<p></p>
<p>🏷️ Types of Tags</p>
<ul><li><strong>Free-form tags</strong></li>
<ul><li>Simple key–value pairs.</li>
<li>Flexible but prone to inconsistency.</li>
<li>Example: <code>Department=Finance</code>.</li>
</ul>
<li><strong>Defined tags</strong></li>
</ul>
<ul><li>Pre-created keys within a <strong>tag namespace</strong>.</li>
<li>Enforceable via IAM policies.</li>
<li>Example: <code>CostCenter=1234</code> under namespace <code>Finance</code>.</li>
</ul>
<p></p>
<p>📂 Tag Namespaces</p>
<ul><li><strong>Definition:</strong> A container for defined tags.</li>
<li><strong>Purpose:</strong> Organize related tags (e.g., <code>Environment</code>, <code>Owner</code>, <code>Project</code>).</li>
<li><strong>Lifecycle:</strong> Can be created, updated, retired, or reactivated.</li>
<li><strong>Standard Namespaces:</strong> Oracle provides common ones (like <code>CostCenter</code>, <code>Owner</code>) that can be imported.</li>
</ul>
<p></p>
<p>🔑 Common Uses</p>
<p>
  |  
-- | --
  | CostCenter=1234Project=Migration
  | Environment=ProdDepartment=HR
  | Department=Finance
  |  
  |  
  | OwnerProject


</p>
<p></p>
<p>⚙️ Best Practices</p>
<ul><li>✅ Prefer <strong>defined tags</strong> over free-form tags for governance.</li>
<li>✅ Establish a <strong>tagging policy</strong> (mandatory keys like <code>Owner</code>, <code>Environment</code>, <code>CostCenter</code>).</li>
<li>✅ Automate tagging with <strong>Terraform/Resource Manager</strong>.</li>
<li>✅ Retire unused namespaces to reduce clutter.</li>
<li>✅ Enforce <strong>mandatory tagging</strong> at compartment level.</li>
</ul>
<p></p>
<p></p>
<!--EndFragment --></BODY></HTML>

## Steps to Create Tags

### Creatation of Tag Namespaces

1. login to OCI.

2. Click on Burger Menu/ Navigational Menu.


<img width="1911" height="845" alt="image" src="https://github.com/user-attachments/assets/62759724-c3d3-4baa-a9e6-6fe396458ed9" />


3. Click on "Governance and Administration"


<img width="1900" height="612" alt="image" src="https://github.com/user-attachments/assets/435f79c1-cef4-4108-bf2f-808acc7fb479" />


4. Click on Tag Namespaces. Always select root compartment while creating tags.


<img width="1919" height="676" alt="image" src="https://github.com/user-attachments/assets/70a2937d-d172-4d4e-b35e-1715361ba109" />

<img width="1910" height="711" alt="image" src="https://github.com/user-attachments/assets/980c34f4-bf18-403f-a8df-85f6acf785c9" />

<img width="1917" height="563" alt="image" src="https://github.com/user-attachments/assets/d16aee0d-9b35-4818-a7d3-e897f39aba4d" />


5. Click on "Create tag namespace". Create "Tag Namespace" form will be opened. Fill all the details and Click on "Create".


<img width="1919" height="734" alt="image" src="https://github.com/user-attachments/assets/3dbd8431-e504-4350-a887-d6b8ded8c9c9" />

<img width="1919" height="660" alt="image" src="https://github.com/user-attachments/assets/e8e642cf-4d55-40cd-908b-83c384bf13c3" />


### Steps to Create Tag


1.Login to OCI. Click on Burger Menu/ Navigational Menu.


<img width="1911" height="845" alt="image" src="https://github.com/user-attachments/assets/62759724-c3d3-4baa-a9e6-6fe396458ed9" />


2. Click on "Governance and Administration"


<img width="1900" height="612" alt="image" src="https://github.com/user-attachments/assets/435f79c1-cef4-4108-bf2f-808acc7fb479" />


4. Click on Tag Namespaces. (Select Root compartment/select compartment where your Tag namespaces exists).


<img width="1919" height="660" alt="image" src="https://github.com/user-attachments/assets/e8e642cf-4d55-40cd-908b-83c384bf13c3" />


5. Click on Tag Namespace. Click on "Create Tag key Definition".


<img width="1912" height="865" alt="image" src="https://github.com/user-attachments/assets/61d55deb-892a-4433-b9f2-641f10cf2a57" />

<img width="1917" height="827" alt="image" src="https://github.com/user-attachments/assets/b68796c5-ff94-4f13-b92b-e6009dc96ed2" />


6. Enter the details. Provide **"Tag Key", Description for the Tag, Enable the cost Tracking**, Select Tag type Static or List(Based to the type of Tag). click on Create.


<img width="1919" height="831" alt="image" src="https://github.com/user-attachments/assets/d69fecfb-2fb6-4fc8-ad41-336c62b2d4b1" />

<img width="1918" height="832" alt="image" src="https://github.com/user-attachments/assets/ca7c7330-a909-472a-8843-a492dda98cca" />

<img width="1914" height="863" alt="image" src="https://github.com/user-attachments/assets/3c6a4a1c-6c69-4aa6-86fd-9b36fbce4817" />

