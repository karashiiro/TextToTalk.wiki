The Amazon Polly backend requires AWS access keys to submit TTS requests. This guide describes how to generate keys with the appropriate access permissions.

0. If you haven't already, create an AWS account at https://aws.amazon.com.

1. Navigate to the IAM console. You can access it easily via the search bar:
<img width="838" alt="1" src="https://user-images.githubusercontent.com/49822414/215562771-8be5606f-9776-4764-ba0d-64301c234d07.png">

2. Select **Users** on the IAM console:
<img width="587" alt="2" src="https://user-images.githubusercontent.com/49822414/215562795-3996292f-0ec0-4bf1-8e7b-2f3991cb0773.png">

3. Select **Add users**:
<img width="1099" alt="3" src="https://user-images.githubusercontent.com/49822414/215562808-a0521372-dffe-4d2a-a121-41bae4f09b2f.png">

4. Enter a name for the user:
<img width="1100" alt="4" src="https://user-images.githubusercontent.com/49822414/215562823-2e9a49c2-2ab9-404b-828d-efa44e5083c9.png">

5. Select **Attach policies directly**, and search for **AmazonPollyFullAccess** and select it:
<img width="1102" alt="5" src="https://user-images.githubusercontent.com/49822414/215562832-782bc79c-d7dc-49c2-83c9-b54432fca8e7.png">

6. Select **Create user**:
<img width="1100" alt="6" src="https://user-images.githubusercontent.com/49822414/215562846-35cbdf04-dde8-4f39-a5ef-631b10d9240b.png">

7. This will bring you back to the users page. Select the user you created:
<img width="847" alt="7" src="https://user-images.githubusercontent.com/49822414/215562859-00277ccf-995f-4f37-bb76-e2988507a2d3.png">

8. Select **Security credentials**:
<img width="824" alt="8" src="https://user-images.githubusercontent.com/49822414/215562925-efb8a1ed-0d9b-4549-88e4-4520cb0b64ea.png">

9. Select **Create access key**:
<img width="803" alt="9" src="https://user-images.githubusercontent.com/49822414/215562942-ee64a75c-e3bd-4020-ba01-ac56d962e2d0.png">

10. Choose **Application running outside AWS**:
<img width="844" alt="10" src="https://user-images.githubusercontent.com/49822414/215562956-f9d2a7b5-7d47-4872-985b-b394465b36d4.png">

11. Select **Create access key**:
<img width="839" alt="11" src="https://user-images.githubusercontent.com/49822414/215562976-be6dd513-6753-4313-9881-7626050645ea.png">

12. The access keys will be created. After exiting the page, you will not be able to access them, and you will need to go back to step 7. Clicking the icon next to each key will copy it to your clipboard, allowing you to paste it into TextToTalk's configuration window. **Access key** is the access key you should use, and **Secret access key** is the secret key you should use.
<img width="852" alt="12" src="https://user-images.githubusercontent.com/49822414/215562997-61983c55-0aef-4aca-a884-74f612c50889.png">
