How to Use the Prevent Duplicate App in Dynamics 365

The Prevent Duplicate app helps ensure clean data in Dynamics 365 by stopping users from creating duplicate records in the Account, Contact, and Lead entities. This guide walks you through configuration and usage.

🔑 Step 1: Access the Prevent Duplicate Configuration
Go to the Configuration area in Dynamics 365.
Select Duplicate Prevent.
Here, you will see a list of existing duplicate prevention rules.
You can either manage existing rules or create new ones.

📝 Step 2: Create a New Duplicate Rule
Click the New button to set up a new rule.
In the popup configuration window:
Entity → Choose the target entity (Account, Contact, or Lead).
Field → Select the field(s) to check for duplicates. Only fields of the same data type can be compared.
Conditions → Add multiple conditions if needed using the Add Conditions option (e.g., check both Email and Phone Number).

💾 Step 3: Save or Publish the Rule
When you finish defining conditions, you have two choices:
Save → Saves the rule in draft mode.
You can revisit, edit, or delete it later.
Draft rules are not active until published.
Save & Publish → Saves the rule and makes it active immediately.
Published rules are read-only and cannot be edited.
Use this option only when you are sure the rule is ready for enforcement.

📂 Step 4: Manage Draft and Published Rules
Use the view filters to switch between:
Draft Rules → Editable, can be updated or deleted.
Published Rules → Active, enforce duplication checks during record creation and updates.
Remember: Only published rules actively prevent duplicates in your CRM.

⚠️ Important Notes
Duplicate prevention works only on published rules.
Draft rules are inactive until published.
Rules can apply across multiple entities (Account, Contact, Lead) as long as the fields share the same data type.