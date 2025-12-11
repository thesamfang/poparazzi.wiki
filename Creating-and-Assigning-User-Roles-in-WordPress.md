This page provides step-by-step instructions for creating and assigning user roles in POParazzi’s WordPress backend. It ensures users have appropriate access levels to protect sensitive campaign materials while supporting efficient collaboration.

## **Intended Audience**

This guide is intended for:

* Site administrators  
* Team Editors

## **Prerequisites**

Before starting this task, confirm:

* You have **Administrator-level access** in WordPress  
* The new user’s **email address** is available  
* Role definitions have been approved internally  
* You understand the user's job responsibilities  
  
## **Role Overview**

| Role | Recommended Usage for POParazzi |
| ----- | ----- |
| Administrator | Full site control, technical configuration, user management |
| Editor | Manages, maintains and publishes press kits and campaign pages |
| Author | Creates drafts of press releases and bios |
| Contributor | Writes draft copy but cannot publish |
| Subscriber | View-only access for internal or external reviewers, press outlets, etc. |

# **Task: Create and Assign a New User Role**

## **Step 1: Log In to WordPress**

1. Navigate to the WordPress admin URL (e.g., `poparazzi.org/wp-admin`).  
2. Enter your administrator username and password.  
3. Select **Log In**.

   ![Wordpress](https://github.com/thesamfang/poparazzi/blob/2c7f6f6cb5c25e0fa1e72f1aa7ce6ddd8ec3ecdd/images/image1.png)

✅ **Expected Outcome:** WordPress Dashboard loads successfully.

## **Step 2: Navigate to the Users Panel**

1. From the left navigation menu, select **Users**.

2. Select **Add User**.  
   ![](https://github.com/thesamfang/poparazzi/blob/2c7f6f6cb5c25e0fa1e72f1aa7ce6ddd8ec3ecdd/images/image8.png)

✅ **Expected Outcome:** The “Add New User” form appears.

## **Step 3: Enter the User’s Information**

1. In the **Username** field, enter a unique username.

2. In the **Email** field, enter the user’s work email address.

3. Enter **First Name** and **Last Name**.

4. Leave **Website** blank unless specifically required.

5. Make sure Wordpress has automatically generated a **Strong** password for the user.

   ![](https://github.com/thesamfang/poparazzi/blob/2c7f6f6cb5c25e0fa1e72f1aa7ce6ddd8ec3ecdd/images/image2.png)

✅ **Expected Outcome:** User profile fields are populated correctly.

## **Step 4: Assign an Entertainment-Specific Role**

1. Locate the **Role** dropdown menu.

2. Select the appropriate role based on job function:

   * Select **Administrator** only for new users needing full access over the entire website with the power to create or delete anything and everything. This is very rare.

   * Select **Editor** for PR managers publishing press kits and uploading assets

   * Select **Author** for marketing staff drafting press releases

   * Select **Contributor** for interns preparing bios or asset notes that need reviewed before publication

   * Select **Subscriber** for legal or executive reviewers needing view-only access

     ![](https://github.com/thesamfang/poparazzi/blob/2c7f6f6cb5c25e0fa1e72f1aa7ce6ddd8ec3ecdd/images/image9.png)

✅ **Expected Outcome:** The correct role appears selected in the Role dropdown.

## **Step 5: Send Account Credentials**

1. Ensure **Send User Notification** is checked.

2. Select **Add User**.

   ![](https://github.com/thesamfang/poparazzi/blob/2c7f6f6cb5c25e0fa1e72f1aa7ce6ddd8ec3ecdd/images/image9.png)

✅ **Expected Outcome:**

* The user is created.

* A password setup email is sent automatically.


# **Task: Edit or Reassign an Existing User Role**

## **Step 1: Access the User List**

1. From the WordPress dashboard, select **Users \> All Users**.

   ![](https://github.com/thesamfang/poparazzi/blob/2c7f6f6cb5c25e0fa1e72f1aa7ce6ddd8ec3ecdd/images/image4.png)

✅ **Expected Outcome:** A full list of existing users appears.

## **Step 2: Modify an Existing User**

1. Locate the target user.

2. Select **Edit** under the username.

   ![](https://github.com/thesamfang/poparazzi/blob/2c7f6f6cb5c25e0fa1e72f1aa7ce6ddd8ec3ecdd/images/image6.png)

✅ **Expected Outcome:** The user’s profile page opens.

## **Step 3: Update the User Role**

1. Scroll to the **Role** dropdown menu.

2. Select the new role.

   ![](https://github.com/thesamfang/poparazzi/blob/2c7f6f6cb5c25e0fa1e72f1aa7ce6ddd8ec3ecdd/images/image3.png)

✅ **Expected Outcome:** The updated role displays correctly.

## **Step 4: Save Changes**

1. Scroll to the bottom of the page.

2. Select **Update User**.  
   ![](https://github.com/thesamfang/poparazzi/blob/2c7f6f6cb5c25e0fa1e72f1aa7ce6ddd8ec3ecdd/images/image7.png)

✅ **Expected Outcome:** A confirmation message appears indicating the profile was updated.

# **Task Completion Checklist**

✅ User created successfully  
✅ Role assigned correctly  
✅ Notification sent  
✅ Access verified

# **Troubleshooting**

| Issue | Cause | Solution |
| ----- | ----- | ----- |
| User does not receive welcome email | Email delivery issue | Instruct user to check spam folder or provide Wordpress login link so they can reset the password |
| Role not saving | Insufficient permissions | Confirm you have admin access |
| User cannot see press content | Role too restrictive | Upgrade to Editor or Author as appropriate, or verify that necessary press content is actually published and not embargoed. |


# **Security Notes**

* Assign the **lowest level of access** needed to perform the user’s job.

* Remove access for contractors immediately after campaign completion.

* Do not share administrator credentials.

* Review active users quarterly.  