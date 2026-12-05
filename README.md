EXPERIMENT NO. 6
Login into AWS and Implement Identity Management Using Amazon IAM
Aim
To create and configure IAM users and groups in AWS, assign permissions using IAM policies, enable console access, and verify role-based access to Amazon S3.
Requirements
•	AWS Account 
•	Internet connection 
•	Web browser 
•	Amazon S3 bucket 

Procedure
Step 1: Login to AWS Management Console
1.	Open a web browser. 
2.	Go to the AWS Management Console. 
3.	Sign in using the AWS account credentials. 
4.	Search for IAM using the AWS search bar. 
5.	Open IAM (Identity and Access Management). 

<img width="631" height="407" alt="Screenshot 2026-12-05 212901" src="https://github.com/user-attachments/assets/68fb4358-f91f-4b1d-8107-8b2e935b43f8" />


Step 2: Create an IAM Group
1.	In the IAM dashboard, select User groups from the left-side menu. 
2.	Click Create group. 
3.	Enter the group name:
cloudSecurity_2026
4.	Do not add users at this stage if the user will be created separately. 
5.	Click Create user group. 
The group cloudSecurity_2026 is now created.

<img width="796" height="374" alt="Screenshot 2026-12-05 212927" src="https://github.com/user-attachments/assets/1d5d6d20-a4fb-4e1e-918c-50c39eb563a7" />


Step 3: Attach an IAM Policy to the Group
1.	Open the cloudSecurity_2026 group. 
2.	Select the Permissions tab. 
3.	Click Add permissions. 
4.	Select Attach policies directly. 
5.	Search for:
AmazonS3ReadOnlyAccess
6.	Select the checkbox for AmazonS3ReadOnlyAccess. 
7.	Click Next and then Add permissions. 
The group now has read-only access to Amazon S3.

<img width="779" height="342" alt="Screenshot 2026-12-05 212956" src="https://github.com/user-attachments/assets/d4cb713c-0d5f-4f2a-845c-2e767ea18da7" />


Step 4: Create an IAM User
1.	From the IAM navigation menu, select Users. 
2.	Click Create user. 
3.	Enter the username:
student01
4.	Click Next. 

<img width="759" height="325" alt="Screenshot 2026-12-05 213014" src="https://github.com/user-attachments/assets/6cea98e8-fc48-470d-82b0-8a4e4c6ea136" />


Step 5: Add the User to the IAM Group
1.	On the Permissions page, select Add user to group. 
2.	Select:
cloudSecurity_2026
3.	Click Next. 
4.	Review the configuration. 
5.	Click Create user. 
The user is now a member of the cloudSecurity_2026 group.

<img width="743" height="423" alt="Screenshot 2026-12-05 213030" src="https://github.com/user-attachments/assets/5f9a277d-5604-4c7a-bb7f-ba2cbd2d707e" />


Step 6: Verify User Permissions
1.	Open IAM → Users. 
2.	Click student01. 
3.	Open the Permissions tab. 
4.	Verify that the following policy is displayed:
AmazonS3ReadOnlyAccess
5.	Check the Attached via column. 
6.	It should indicate that the policy is attached through:
Group: cloudSecurity_2026
This demonstrates:
student01
↓
cloudSecurity_2026
↓
AmazonS3ReadOnlyAccess
↓
Amazon S3 Read-only Access

<img width="776" height="397" alt="Screenshot 2026-12-05 213045" src="https://github.com/user-attachments/assets/cdf54476-108c-4cf1-93d4-38f9d9919b03" />

Step 7: Enable Console Access
Initially, console access for student01 may be disabled.
1.	Open IAM → Users → student01. 
2.	Select Security credentials. 
3.	Locate Console access / AWS Management Console access. 
4.	Enable console access. 
5.	Create a console password for student01. 
6.	Complete the configuration. 
Note: Do not share the password with other users.

<img width="725" height="403" alt="Screenshot 2026-12-05 213056" src="https://github.com/user-attachments/assets/4f03278d-6d49-4e8c-adaa-e393cc22a9e1" />


Step 8: Obtain the AWS Account ID
The IAM user login requires the AWS account ID.
1.	Your AWS account ID is a 12-digit number. 
2.	It can be found in the AWS account information. 
3.	For the demonstration account used in this experiment, the account ID was:
360416501079
Students should use their own AWS account ID when performing the experiment.

<img width="604" height="434" alt="Screenshot 2026-12-05 213113" src="https://github.com/user-attachments/assets/9d996110-d062-4ba7-8609-d72567fce0cc" />


Step 9: Login as the IAM User
1.	Sign out from the current AWS administrator/root session. 
2.	Open a new browser window or Incognito/Private window. 
3.	Open the AWS sign-in page. 
4.	Select IAM user login. 
5.	Enter the AWS account ID. 
6.	Enter the IAM username:
student01
7.	Enter the password created in Step 7. 
8.	Click Sign in. 
The AWS Management Console should now open under the IAM user student01.

<img width="689" height="363" alt="Screenshot 2026-12-05 213129" src="https://github.com/user-attachments/assets/91fb71e0-d91a-49ee-b572-c8c8f2d15ddb" />


Step 10: Verify Amazon S3 Access
1.	After logging in as student01, search for S3. 
2.	Open Amazon S3. 
3.	Select General purpose buckets. 
4.	Verify that the previously created S3 bucket is visible. 
5.	Open the bucket. 
6.	Verify that the user can view the bucket and its objects. 
This confirms that the IAM policy is providing S3 read access.

<img width="761" height="385" alt="Screenshot 2026-12-05 215506" src="https://github.com/user-attachments/assets/dd6950eb-485c-4047-a4af-25312c13b236" />


Step 11: Verify Least-Privilege Access
The user student01 has been assigned:
AmazonS3ReadOnlyAccess
Therefore, the user should have read access but should not have permission to perform S3 write/delete operations.
For testing:
1.	Open the S3 bucket as student01. 
2.	Observe the available operations. 
3.	Do not delete any existing object. 
4.	If you test an upload operation, do not use an important file. 
5.	The actual permission check occurs when AWS attempts the S3 operation. 
6.	A read-only user should receive an Access Denied response for unauthorized write/delete operations. 
Important: The S3 console may display an Upload button even when the user does not have permission to complete the upload. The presence of the button alone does not prove that upload permission exists.

<img width="761" height="385" alt="Screenshot 2026-12-05 215506" src="https://github.com/user-attachments/assets/ec68dbcd-bbb8-4429-b3c7-a018f71ebaf4" />


Expected Result
The IAM group cloudSecurity_2026 is successfully created and assigned the AmazonS3ReadOnlyAccess policy. The IAM user student01 is successfully created, added to the group, and provided with AWS Management Console access. The user can log in to AWS and access the assigned S3 resources according to the permissions inherited from the group.
Result
Thus, Identity and Access Management (IAM) was successfully implemented in AWS by creating an IAM group, assigning an S3 read-only policy, creating an IAM user, enabling console access, and verifying permission-based access to Amazon S3.

