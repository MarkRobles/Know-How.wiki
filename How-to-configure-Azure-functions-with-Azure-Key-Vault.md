Create the following resources inside the same resource group:
1. Create your azure functions project 
2. Create your azure key vault resource
3. Add a secret to your azure key vault
4. Go to your azure functions project and select the "Identity" tab. 
4.1 Enable it:

![imagen](https://user-images.githubusercontent.com/25327459/206872699-0a1c0a80-0fd3-4492-99de-9e32f526a804.png)

5.- Go to your azure key vault and select the tab "Access Policies":
![imagen](https://user-images.githubusercontent.com/25327459/206872788-5189bbd1-f113-4bb7-9e23-4cef0f9d4c58.png)

6.- Clic "Create" and select the persmissions you need: 
(Follow the less privilegies principle giving only the required permission. Get)
![imagen](https://user-images.githubusercontent.com/25327459/206873183-9f6cd872-6274-430e-bd80-8c0f1fd99f40.png)


7.- Select the identity(Principal) of your azure functios you previusly created:
![imagen](https://user-images.githubusercontent.com/25327459/206872941-8f6ec1b7-a6f7-4565-a91c-eeeeefa50862.png)

8.  Go to the configuration settings of your azure function
8.1 .- Set the id of the key vaul secret on the appropiate setting :
 



