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

---


