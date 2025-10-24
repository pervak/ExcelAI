# ExcelAI Assistant

ExcelAI Assistant is a VBA-based tool that integrates with Amazon Bedrock's Converse API to provide intelligent responses directly within the Excel environment. This assistant can help users with a variety of Excel tasks by providing accurate and context-aware responses using powerful AI models like Claude.

![Untitled design (4)](https://github.com/ThePromptIndex/ExcelAI/assets/144904800/8159ff51-52b8-4001-9cfe-f111163b9ced)

If you enjoyed this sort of stuff then [sign up to our newsletter](https://www.thepromptindex.com/newsletter.html).
Looking to learn? Check out [The Ministry of AI](https://www.theministryofai.org).

**Features**

- **Amazon Bedrock Integration**: Communicates with Amazon Bedrock's Converse API using AWS Signature Version 4 authentication.
- **Multiple AI Models**: Supports various models including Claude 3.5 Sonnet, Claude 3 Opus, and other Bedrock-supported models.
- **Customizable Prompts**: Allows users to input queries and specify a word limit for responses.
- **Robust Error Handling**: Includes comprehensive error handling for API requests, AWS authentication, and response parsing.
- **Excel-Friendly Output**: Adjusts responses to fit well within Excel, including handling formula responses appropriately.
- **Secure Authentication**: Implements AWS Signature Version 4 signing for secure API access.

**Usage**

1. **Set Up**: Configure your AWS credentials and region in the VBA code:
   - Update `awsAccessKey` with your AWS Access Key ID
   - Update `awsSecretKey` with your AWS Secret Access Key
   - Set `region` to your preferred AWS region (e.g., "us-east-1")
   - Choose your preferred `modelId` (e.g., "anthropic.claude-3-5-sonnet-20241022-v2:0")
2. **Enable Bedrock Access**: Ensure you have access to Amazon Bedrock and the specific models you want to use in your AWS account.
3. **Run the Function**: Use the `AskAI` function in Excel cells to send queries to Bedrock and receive AI-powered responses.
4. **Customizable Queries**: You can specify a maximum word count for the response by passing an optional parameter.

**Code Overview**

- `AskAI`: Main function to send a query to Amazon Bedrock and retrieve the AI response.
- `BuildBedrockRequestBody`: Constructs the JSON request body following Bedrock's Converse API format.
- `ParseBedrockContent`: Extracts the relevant content from the Bedrock API response.
- `ParseBedrockError`: Extracts error messages from the API response for debugging purposes.
- `SignAWSRequest`: Implements AWS Signature Version 4 authentication for secure API access.
- `SHA256Hash` & `HMACSHA256`: Cryptographic functions for AWS request signing (requires .NET Framework).
- `GetAWSTimestamp`: Generates properly formatted timestamps for AWS authentication.

**Installation**

1. **Prerequisites**:
   - Excel with VBA support (Windows)
   - .NET Framework installed (for SHA256/HMAC cryptographic functions)
   - AWS Account with Amazon Bedrock access
   - AWS Access Key ID and Secret Access Key with Bedrock permissions

2. **Setup Steps**:
   - Open your Excel workbook
   - Press `ALT + F11` to open the VBA editor
   - Insert a new module (Insert > Module)
   - Copy-paste the VBA code from the `VBA` file in this repository
   - Update the configuration variables in the `AskAI` function:
     - `awsAccessKey`: Your AWS Access Key ID
     - `awsSecretKey`: Your AWS Secret Access Key
     - `region`: Your AWS region (e.g., "us-east-1", "us-west-2")
     - `modelId`: Your preferred Bedrock model ID
   - Save as a macro-enabled workbook (.xlsm)

3. **Using the Function**:
   - In any cell, type: `=AskAI("Your question here")`
   - Or with word limit: `=AskAI("Your question here", 50)`
   - Press Enter to get the AI response

**Available Bedrock Models**

You can use any model available in Amazon Bedrock. Popular options include:
- `anthropic.claude-3-5-sonnet-20241022-v2:0` (Claude 3.5 Sonnet - recommended)
- `anthropic.claude-3-opus-20240229-v1:0` (Claude 3 Opus)
- `anthropic.claude-3-haiku-20240307-v1:0` (Claude 3 Haiku)
- And many others available in Bedrock

**Security Note**

For production use, consider using AWS IAM roles or temporary credentials instead of hardcoding access keys. Never commit your AWS credentials to version control.

**Contributing**

Feel free to submit issues or pull requests if you have suggestions or improvements. Contributions are always welcome!
