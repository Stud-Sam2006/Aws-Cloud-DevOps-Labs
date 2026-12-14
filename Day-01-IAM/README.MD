## 1. Practical Implementation

### Lab Objective

To understand how IAM users, groups, and policies work together to manage access to AWS services.

### Step 1: Created an IAM User

- Created an IAM user named `user-01`.
- Enabled AWS Management Console access.
- Logged in using the newly created IAM user.
- Tested the available permissions.

Initially, the user did not have the required permissions to access the intended AWS resources.

### Step 2: Created an IAM Group

- Switched back to the AWS root account.
- Created an IAM group named `Development-group`.

### Step 3: Attached IAM Policy

Attached the AWS Managed Policy:

`AmazonS3FullAccess`

This was done for practical learning and permission testing.

### Step 4: Added User to IAM Group

Added `user-01` to the `Development-group`.

This allowed the user to receive permissions assigned through the group.

### Step 5: Tested Direct User Permissions

Also attached `AmazonS3FullAccess` directly to `user-01` as a separate practice exercise.

This helped me understand the difference between direct user permissions and group-based permissions.

### Practical Result

Successfully created an IAM user, created a development group, attached AWS managed policies, and tested permission assignment through both direct and group-based access.

## 2. Key Learnings

Through this hands-on lab, I learned:

- How to create IAM users.
- How to create IAM groups.
- How to attach AWS managed policies.
- How to assign permissions directly to users.
- How users inherit permissions through groups.
- How to understand IAM access management.
- Why the Principle of Least Privilege is important.

## 3. Technologies Used

- Amazon Web Services (AWS)
- AWS IAM
- IAM Users
- IAM Groups
- IAM Policies
- AWS Management Console

## 4. Conclusion

This hands-on lab helped me understand the fundamentals of AWS Identity and Access Management.


## Screenshots

### IAM User
![IAM User](Screenshots/iam-user.png)

### Development Group
![Development Group](Screenshots/development-group.png)

I gained practical experience in creating users, managing groups, attaching policies, and understanding how permissions control access to AWS resources.

This was my first step towards learning AWS Cloud Engineering and Security.
