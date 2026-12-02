EXPERIMENT NO. 6


Login into AWS and Implement Identity Management Using Amazon IAM

AIM
To create and configure IAM users and groups in AWS, assign permissions using IAM policies, enable console access, and verify role-based access to Amazon S3.

REQUIREMENTS
- AWS Account
- Internet connection
- Web browser
- Amazon S3 bucket

--------------------------------------------------------------------------------
PROCEDURE

Step 1: Login to AWS Management Console
1. Open a web browser and go to the AWS Management Console.
2. Sign in using the AWS account credentials.
3. Search for IAM using the AWS search bar.
4. Open IAM (Identity and Access Management).

<img width="1535" height="778" alt="image" src="https://github.com/user-attachments/assets/f11cbcc8-71d7-4abd-91a9-be9d370a8c85" />


Step 2: Create an IAM Group
1. In the IAM dashboard, select User groups from the left-side menu.
2. Click Create group.
3. Enter the group name: cloudSecurity_2026
4. Do not add users at this stage if the user will be created separately.
5. Click Create user group.
(The group cloudSecurity_2026 is now created.)

<img width="1535" height="782" alt="image" src="https://github.com/user-attachments/assets/e210e672-6005-428a-b6b3-e657068c47f0" />


Step 3: Attach an IAM Policy to the Group
1. Open the cloudSecurity_2026 group.
2. Select the Permissions tab.
3. Click Add permissions and select Attach policies directly.
4. Search for and select the checkbox for: AmazonS3ReadOnlyAccess
5. Click Next and then Add permissions.
(The group now has read-only access to Amazon S3.)

<img width="1535" height="785" alt="image" src="https://github.com/user-attachments/assets/1805b794-dcf6-40e0-82d6-3a61ccde764c" />


Step 4: Create an IAM User
1. From the IAM navigation menu, select Users.
2. Click Create user.
3. Enter the username: student01
4. Click Next.
<img width="1533" height="778" alt="image" src="https://github.com/user-attachments/assets/1b9fce87-a3bf-4034-a93a-1eebd7df6206" />


Step 5: Add the User to the IAM Group
1. On the Permissions page, select Add user to group.
2. Select cloudSecurity_2026.
3. Click Next, review the configuration, and click Create user.
(The user is now a member of the cloudSecurity_2026 group.)

<img width="1533" height="778" alt="image" src="https://github.com/user-attachments/assets/e41606b7-4f2d-43f4-b96d-748c5a3c6c4f" />


Step 6: Verify User Permissions
1. Open IAM -> Users -> student01.
2. Open the Permissions tab.
3. Verify that the policy AmazonS3ReadOnlyAccess is displayed.
4. Check the Attached via column — it should indicate Group: cloudSecurity_2026.

<img width="1535" height="690" alt="image" src="https://github.com/user-attachments/assets/715dd99a-21f4-44d0-be33-38965cdac598" />


Permission Inheritance Flow:
student01 -> cloudSecurity_2026 -> AmazonS3ReadOnlyAccess -> Amazon S3 Read-only Access

Step 7: Enable Console Access
(Initially, console access for student01 may be disabled.)
1. Open IAM -> Users -> student01.
2. Select the Security credentials tab.
3. Locate Console access / AWS Management Console access and enable it.
4. Create a console password for student01 and complete the configuration.
(Note: Do not share the password with other users.)

<img width="1535" height="621" alt="image" src="https://github.com/user-attachments/assets/a8e45d85-7149-4b2c-bf48-60402e571800" />


Step 8: Obtain the AWS Account ID
1. Locate your 12-digit AWS account ID in the AWS account information menu (top-right corner).
2. Demonstration reference Account ID: 360416501079 (use your own AWS account ID when performing the experiment).

<img width="1534" height="89" alt="image" src="https://github.com/user-attachments/assets/52f9fb88-f5cd-4950-871b-e23243215267" />
Account ID: 637551066745


Step 9: Login as the IAM User
1. Sign out from the current AWS administrator/root session (or open a new Incognito/Private window).
2. Open the AWS sign-in page and select IAM user.
3. Enter your 12-digit AWS account ID.
4. Enter the IAM username: student01
5. Enter the password created in Step 7 and click Sign in.
(The AWS Management Console opens under the IAM user student01.)

<img width="1535" height="775" alt="image" src="https://github.com/user-attachments/assets/af9e6e9f-5a59-42e5-8920-c44d2580758b" />


Step 10: Verify Amazon S3 Access
1. After logging in as student01, search for and open Amazon S3.
2. Select General purpose buckets.
3. Verify that the previously created S3 bucket is visible.
4. Open the bucket and verify that the user can view the bucket and its objects.
(This confirms that the IAM policy provides S3 read access.)

<img width="1535" height="774" alt="image" src="https://github.com/user-attachments/assets/aeed25aa-c93b-4d48-b74a-92030b7bbda3" />


Step 11: Verify Least-Privilege Access
Because student01 is only assigned AmazonS3ReadOnlyAccess, write and delete operations are restricted:
1. Open the S3 bucket as student01 and observe the available operations.
2. Do not delete any existing object. If testing an upload operation, use a non-important test file.
3. Attempt the operation to trigger the actual AWS permission check.
4. Confirm that AWS returns an Access Denied response for unauthorized write/delete operations.
(Note: The S3 console may still display an Upload button even when the user lacks permission; the permission check occurs upon execution.)

<img width="1535" height="770" alt="image" src="https://github.com/user-attachments/assets/8774832b-09be-4121-8076-000eb88fb0e0" />


--------------------------------------------------------------------------------
EXPECTED RESULT
The IAM group cloudSecurity_2026 is successfully created and assigned the AmazonS3ReadOnlyAccess policy. The IAM user student01 is successfully created, added to the group, and provided with AWS Management Console access. The user can log in to AWS and access the assigned S3 resources according to the permissions inherited from the group.

RESULT
Thus, Identity and Access Management (IAM) was successfully implemented in AWS by creating an IAM group, assigning an S3 read-only policy, creating an IAM user, enabling console access, and verifying permission-based access to Amazon S3.
