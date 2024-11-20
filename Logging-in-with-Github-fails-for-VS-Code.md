# Logging in with Github fails for VS Code

Hello, if you are receiving the following message, it is likely because you are using **Visual Studio Code Remote**.

![Try login in vscode / Login in vscode fail!](https://user-images.githubusercontent.com/22123705/162588867-56f3aa0c-c8cb-4ecc-86b8-d81a6693de6b.png)

Single-Sign-On (SSO) is known to have issues for remote connections. To log into **Database Client**, please
set a password on your account, then use your **Email** and **Password** to log in.

1. Log into [database-client.com](https://database-client.com/#/login) normally.
2. Click your profile on the top-right, and select **Change Password**.

![Profile Menu](https://user-images.githubusercontent.com/27798227/162602238-36f6b1ba-49da-4d24-ba15-f7833a2ad4dc.png)

3. Enter a password in **New Password** and click **Confirm**. _Leave **Current Password** Blank!_

![Change Password](https://user-images.githubusercontent.com/27798227/162602247-f58f6025-faa1-4619-9fa6-1f70cea091d6.png)

4. Return to VSCode, and log into Database Client using your Email and Password.

_If you continue to have issues, please [create an issue](https://github.com/cweijan/vscode-database-client/issues). Thank you!_