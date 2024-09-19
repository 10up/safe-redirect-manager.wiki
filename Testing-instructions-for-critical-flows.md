### Can activate the plugin without any error

**Test steps:**

1. Download the [plugin](https://wordpress.org/plugins/safe-redirect-manager/) 
2. Go to Plugins > Installed Plugins
3. Click on the activate link under the Safe Redirect Manager
4. Check that the relevant plugin information appears, i.e. Descriptions ,Version and Support links.


**Expected Result:**

The plugin should activate without any error

---

### Navigate to safe redirect manager

Verify the user can access the Redirect Manager from the tools.

**Test steps:**

1. Login with admin
2. Go to Tools
3. Click on Safe Redirect Manager

**Expected Result:**

Users can access the Redirect Manager module from Tools.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/10up/safe-redirect-manager/assets/67687255/d4cfb201-07b0-42f7-9bbd-b91d1513dc68)

</details>

---

### Create a Redirect rule

**Test Steps**

1. Login with admin
2. Go to Tools
3. Click on Safe Redirect Manager
4. Click on the Create Redirect Rule Button.
5. Enter a valid URL in the Redirect From and Redirect To fields.
6. Select HTTP Status Code.
7. Enter message 
8. Redirect Protocol 
9. Enter Notes
10. Click on Publish.

**Expected Result:**

The rule should be created successfully with the "Redirect rule published" message.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/10up/safe-redirect-manager/assets/67687255/46a947fe-bc0c-489b-888b-a905417ee238)
![image](https://github.com/10up/safe-redirect-manager/assets/67687255/4f42c4bc-eff0-4f29-a0ad-8e42f64a2108)

</details>

---

### Validate the redirection rule with different HTTP Status Code

**Test Steps**

Select the different HTTP Status Code and check the behavior of the redirection.

1. Login with admin
2. Go to Tools
3. Click on Safe Redirect Manager
4. Click on the Create/Edit Redirect Rule Button.
5. Enter a valid URL in the Redirect From and Redirect To fields.
6. Select HTTP Status Code
7. Click on Update

**Expected Result:**

The HTTP Status Code configured by the admin, users should be redirected to the correct page.

---

### Default max number of redirections

Verify that by default the plugin only allows at most 1000 redirects.

**Test Steps**

1. Login with admin
2. Go to Tools
3. Click on Safe Redirect Manager
4. Click on create Redirect Rule Button.
5. Enter a valid URL in the Redirect From and Redirect To fields.
6. Select HTTP Status Code.
7. Click on publish.
8. Repeat the same steps and Imports redirects from a CSV file. [Example here](https://github.com/10up/safe-redirect-manager?tab=readme-ov-file#cli-commands)

**Expected Result:**

Repeat the same steps for creating more than 1000 redirect url or Import redirect rules CSV file using WP-CLI command. You can find information on CLI commands[ here](https://github.com/10up/safe-redirect-manager?tab=readme-ov-file#cli-commands)

![image](https://github.com/user-attachments/assets/5b99248d-e325-4cd7-a864-e84b699fb628)

---

### Edit redirection rules

Verify the edit redirection rules and update the fields

**Test Steps**

1. Login with admin
2. Go to Tools
3. Click on the redirect rule
4. Update the fields and click on Update

**Expected Result:**

Data should be updated with "Redirect rule updated." success message.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/10up/safe-redirect-manager/assets/67687255/9f6c11ed-42eb-4bb1-925a-74581fefd26b)

</details>

---

### Delete redirection rules

**Test Steps**

1. Login with admin
2. Go to Tools
3. Hover over the redirect rule
4. Click on Trash

**Expected Result:**

Redirect rule should be deleted with "Redirect rule deleted." success message.

![image](https://github.com/10up/safe-redirect-manager/assets/67687255/c87a255a-abe5-4dfe-8af4-390c7adbd75c)

