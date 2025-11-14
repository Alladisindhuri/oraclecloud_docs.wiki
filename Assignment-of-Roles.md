OCI policies are a core part of Oracle Cloud Infrastructure's Identity and Access Management (IAM) for controlling access to resources by granting permissions to users or groups.

Structure: A policy is a collection of one or more statements written in English. 
Permissions: Each statement grants permissions, specifying the subject (a group), the action (verb like manage), the resource type (e.g., instance-family), and the location (compartment or tenancy). 

Default behavior: Access is denied by default. Permissions must be explicitly granted with an allow statement. 

Scope: Policies can be attached to a tenancy (global level) or a specific compartment (local level). 

Levels of access: Actions are defined by verbs that correspond to increasing levels of permission: 
inspect: List resources. 

read: Inspect and read data. 

**use:** Work with resources. 

**manage:** Grant all permissions. 

**Conditions:** Policies can include conditions to restrict access based on variables, such as resource tags or time of day. 

### 📝 Policy Syntax and Structure
Every OCI policy consists of one or more statements following a simple, clear syntax:Allow < subject > to < verb > < resource-type > in < location > [where < conditions >]

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/pavan/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/pavan/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial, sans-serif;
	mso-font-charset:0;}
.font6
	{color:black;
	font-size:11.0pt;
	font-weight:700;
	font-style:normal;
	text-decoration:none;
	font-family:Arial, sans-serif;
	mso-font-charset:0;}
.font7
	{color:black;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Google Sans Text", sans-serif;
	mso-font-charset:0;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border:1.0pt solid black;
	white-space:normal;}
.xl66
	{font-size:10.0pt;
	font-weight:700;
	font-family:"Google Sans Text", sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border:1.0pt solid black;
	white-space:normal;}
.xl67
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border:1.0pt solid black;
	white-space:normal;}
.xl68
	{font-size:10.0pt;
	font-family:"Google Sans Text", sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border:1.0pt solid black;
	white-space:normal;}
.xl69
	{white-space:normal;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Component | Description | Example Value
-- | -- | --
Allow | The   required starting keyword (policies only grant access). | Allow
< subject > | Who is being granted the permission. | group   NetworkAdmins
< verb > | What action is allowed. Verbs are cumulative, from least to most   permissive. | manage
< resource-type > | Which type of resource the action can be performed on. Can be a   family (e.g., instance-family) or a specific resource (e.g., vcns). | virtual-network-family
< location > | Where the resource resides (a compartment or the entire tenancy). | in   compartment Project-A
[where < conditions >] | (Optional)   Additional constraints that must be met, such as region or time of day. | where   request.region = 'us-ashburn-1'



</body>

</html>


<html>
<body>
<!--StartFragment--><html><head></head><body><h2 style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">🔠 Key Policy Components</h2><p style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></p><p style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></p><h3 style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">1. Subject (Who)</h3><p style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></p><p style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">The entity being granted the permission:</p><ul style="padding-inline-start: 32px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">group &lt;group_name&gt;</code>:</b> The most common subject; permissions apply to all users in that group.</p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">dynamic-group &lt;dynamic_group_name&gt;</code>:</b> Used to grant permissions to OCI compute instances that match defined rules (known as Instance Principals).</p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">service &lt;service_name&gt;</code>:</b> Grants permissions to an OCI service (e.g., <code style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">service objectstorage</code> for Object Storage).</p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">any-user</code>:</b> Applies to all users in the tenancy.</p></li></ul><p style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></p><h3 style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">2. Verbs (What Action)</h3><p style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></p><p style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Verbs represent a set of permissions. They are arranged in increasing order of privilege:</p>
Verb | Privilege Level | Access Granted
-- | -- | --
inspect | Least | View metadata and list resources (no access to resource contents).
read | Low | inspect + Get details of the resource (e.g., read a user's OCID, read the contents of a bucket).
use | Medium | read + Update or work with the resource (e.g., launch instances, update a VCN). Excludes create/delete.
manage | Highest | All permissions, including create, delete, and update.

<p style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></p><h3 style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></h3></body></html><!--EndFragment-->
</body>
</html>

