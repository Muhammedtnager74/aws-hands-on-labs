# AWS IAM Lab: Create an Admin User with Billing Access

A hands-on lab that creates an IAM user with administrator permissions and gives that user access to the AWS Billing and Cost Management console.

## Objective

- Create an IAM user named `admin-user` with administrator permissions.
- Allow IAM users to view Billing information.
- Sign in as the new user and verify that the Billing pages open.

## Prerequisites

- An AWS account and access to the **root user** (required for the billing access setting).
- Access to the IAM console.

## Why two steps are needed

`AdministratorAccess` grants full access to AWS services, but **it does not open Billing**. By default, only the root user can see Billing information. The account-level setting **IAM user and role access to Billing information** has to be activated by the root user before any IAM user, even an admin, can view it.

| Step | Purpose |
|---|---|
| `AdministratorAccess` policy | Full access to AWS services |
| Activate IAM access to Billing (root) | Lets IAM users open the Billing pages |

## Steps

### 1. Create the admin user

1. Open **IAM** > **Users** > **Create user**.
2. Enter the user name `admin-user`.
3. Enable **Provide user access to the AWS Management Console** and set a password.
4. On the permissions page, choose **Attach policies directly** and select **AdministratorAccess**.
5. Choose **Next**, then **Create user**.

![IAM users list showing admin-user](Assets/admin-user.png)

### 2. Activate IAM access to Billing

1. Sign in as the **root user**.
2. Select the account name in the top right > **Account**.
3. Scroll down to **IAM user and role access to Billing information** and choose **Edit**.
4. Select **Activate IAM Access** and choose **Update**.

The section should now show the status **Activated**.

![IAM user and role access to Billing information is Activated](Assets/Active.png)

### 3. Sign in as the IAM user

1. Open the account's IAM sign-in URL in an Incognito window, so it does not clash with the root session.
2. Enter the account ID (or alias), the IAM user name `admin-user`, and the password.
3. Choose **Sign in**.

![IAM user sign-in page](Assets/login.png)

### 4. Verify Billing access

1. In the search bar, open **Billing and Cost Management**.
2. Open **Bills**.

The page loads with no "You don't have permission" error, which confirms that the user can view Billing.

![Bills page opened by admin-user](Assets/bills.png)

> **Note:** On a new account, the cost summary may show "Data unavailable" for up to 24 hours. This is AWS preparing the usage data and is not a permissions problem.

## Result

- `admin-user` is created with `AdministratorAccess`.
- IAM access to Billing is activated at the account level.
- `admin-user` can sign in and open the Billing and Bills pages.

## Troubleshooting

| Problem | Fix |
|---|---|
| "You don't have permission" on Billing | Check that **Activate IAM Access** is set from the root user. |
| Cannot find the Billing access setting | It is only visible to the root user. Scroll to the bottom of the **Account** page. |
| User is not an admin and needs Billing only | Attach `AWSBillingReadOnlyAccess` instead of `AdministratorAccess`. |

## Tools

- AWS IAM
- AWS Billing and Cost Management
