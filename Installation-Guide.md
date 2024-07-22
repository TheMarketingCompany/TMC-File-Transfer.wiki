# Installation Instructions for TMC-File-Transfer

To set up TMC-File-Transfer, follow the instructions outlined below. Make sure all prerequisites are fulfilled before proceeding.

## Prerequisites

Before you start, make sure you have the following information, as it is all mandatory:

1. **Fork the Repository**:
   - Fork this repository . This will create a personal copy that you can modify without affecting the original project.
   - Please make sure that you allow the Action of the repository under Actions in your forked repository. You can check the script beforehand.

1. **Create a Cloudflare Account**:
   - Here you can find all the information you need to [create a Cloudflare account](https://developers.cloudflare.com/fundamentals/setup/account/create-account/). Please do not forget to confirm your account.

2. A **Cloudflare R2 Bucket**:
   - Follow the [documentation to create an R2 bucket](https://developers.cloudflare.com/r2/buckets/create-buckets/). It will be necessary to add a credit card or Paypal account in the web interface. Please don't forget to add your billing address.

3. A **Cloudflare R2 API Key**:
   - Create an R2 API key via the [Cloudflare documentation](https://developers.cloudflare.com/r2/api/s3/tokens/). Make sure that you use read and write permissions for objects.

5. A **Cloudflare Account API Key**:
   - Information on generating your Account API Key can also be found in the same [Cloudflare documentation](https://developers.cloudflare.com/pages/how-to/use-direct-upload-with-continuous-integration/#get-credentials-from-cloudflare).

5. A **Cloudflare Page**:
   - Instructions for creating a Cloudflare Page can be found in the [Cloudflare Pages documentation](https://developers.cloudflare.com/pages/get-started/direct-upload/#drag-and-drop). After you have confirmed the project name, the page is created and you are done with this step.

6. A **D1 Database**:
   - Create a D1 Database and Copy your Database ID in your Cloudflare account under Workers & Pages. [Cloudflare dashboard](https://dash.cloudflare.com/).

4. A **Cloudflare Account ID**:
   - You can find information on retrieving your Account ID in the [Cloudflare documentation](https://developers.cloudflare.com/fundamentals/setup/find-account-and-zone-ids/#find-account-id-workers-and-pages).

# Install Steps for Configuring TMC-File-Transfer

## 1. Environment Variables in Cloudflare Pages
- Make sure you add the following environment variables exactly as described in the setting of your created Page. Make sure that you do that for "production":
  - **R2 Access Key ID:** `KEY_ID`
    Example: `KEY_ID`=`4a0d42c43135ee64598f687ed738498`
  - **R2 Secret Access Key:** `KEY`
    Example: `KEY`=`ff8091e012bf51c7adeb76194e1244de8fbde06647ab3462fb762e23be6183d`
  - **R2 Endpoint:** `endpoint`
    You will find it in the settings of the R2 bucket as "S3 API". Make sure you remove the bucket name from the endpoint.
    Example: `endpoint`=`https://152a1fcd0eebb96d1bc30d14b5a6af58.eu.r2.cloudflarestorage.com/`
  - **R2 Bucket:** `bucket` 
    Its the bucket name.
    Example: `bucket`=`your-bucket`
- Check the spelling, casing, and capitalization of the variables, as these are typically case-sensitive.

## 2. GitHub Secrets
- Go to the repository settings under Secrets and variables -> Actions and create the following:
- Create a **Repository secret** for the Cloudflare Account API Token:
  - **CLOUDFLARE API TOKEN:** `CLOUDFLARE_API_TOKEN`
    Example: `CLOUDFLARE_API_TOKEN`=`-kIzixQzbUNtj5JfzNjS8BV9hpl1UZ7OHyIoE4at`
- Create the following **Repository variables** to your GitHub project:
  - **Cloudflare Account ID:** `YOUR_ACCOUNT_ID`
    Example: `YOUR_ACCOUNT_ID`=`152a1fcd0bbaa96d1bc30d14b5a6af58`
  - **Cloudflare Pages Name:** `YOUR_PROJECT_NAME`
    This is the name of your Cloudflare Page.
- Make sure the account ID and page name do not contain any spaces or unwanted characters.

## 3. Edit the `wrangler.toml`
- Replace the `database_id = "f0b16271-5dd6-4bec-9c35-87d9e82b4e7d"` with your own ID.
- Commit and push your changes.

## 4. Set CORS Configuration for the R2 Bucket
To enable Cross-Origin Resource Sharing (CORS) for your R2 bucket, go into the settings of your bucket, configure the CORS Policy and configure it with the following settings. Do not forget to remove the example code:

`
[
  {
    "AllowedOrigins": [
      "https://uploads.tmc.jetzt"
    ],
    "AllowedMethods": [
      "HEAD",
      "GET",
      "PUT",
      "POST",
      "DELETE"
    ],
    "AllowedHeaders": [
      "*"
    ],
    "ExposeHeaders": [
      "ETag"
    ]
  }
]
`
## 5. GitHub Action Workflow
- Check the YAML file for GitHub Actions (usually located in `.github/workflows/publish.yml`) to ensure all the steps for the build and upload process are defined correctly.
- Ensure that the workflow responds to the correct branch to send changes to the production environment.

## 6. Logs of GitHub Actions
- Review the execution logs of your GitHub Action. Any errors or warnings can provide important insights into what is not working.
- Pay attention to error messages related to authorization issues or configuration errors.

## 7. Cloudflare Dashboard
- Check the Cloudflare Dashboard for any warnings or errors related to your Cloudflare Pages configuration.
- Sometimes, issues may arise from there that are not visible in the logs.

## Testing and Validation
- **Make Changes**: Make a small change in your project and push that change to the master or main branch, depending on what is configured for your production connection.
- **Test Expected Behavior**: Ensure that all functions of your application in the production environment work as expected. This may include user testing or automated testing.

## Additional Note
If you still encounter issues after testing, it might be helpful to repeat the steps with another Cloudflare project or minimal examples to ensure that the problem is not specific to your current setup.

If you have further questions or if specific issues have arisen, please let me know! I'm here to help.

## Additional Steps for Restricting Uploads

### Future Solution
In the future, we may consider implementing a more robust authentication and link management solution to further control and secure upload capabilities.

### Creating a Cloudflare Access App
To limit who can upload data, consider using Cloudflare Access. This will require associating Cloudflare Pages with a domain that runs through the Cloudflare proxy. Follow these points:
To set up a Cloudflare Access App, refer to the [Cloudflare Access Applications documentation](https://developers.cloudflare.com/cloudflare-one/applications/configure-apps/self-hosted-apps/). This guide will walk you through the process of creating and configuring your Access App for your Cloudflare Pages deployment.
- Ensure your Cloudflare Pages app is linked to a domain (e.g., `your.cloudflare-pages.domain`) and configure it to run through the Cloudflare proxy.
- The application must listen on the following routes:
  - `https://your.cloudflare-pages.domain/upload`
  - `https://your.cloudflare-pages.domain/api/transfer/auth`

### Authentication Methods
- You can use One-Time Password (OTP) as an authentication method. For more details, refer to the [One-Time PIN documentation](https://developers.cloudflare.com/cloudflare-one/identity/one-time-pin/).
- Set up a policy to whitelist email addresses using the [Access Policy Management documentation](https://developers.cloudflare.com/cloudflare-one/policies/access/policy-management/).
