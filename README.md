This is the Feishu/Lark official OpenAPI MCP (Model Context Protocol) tool designed to help users quickly connect to the Feishu/Lark platform and enable efficient collaboration between AI Agents and Feishu/Lark. The tool encapsulates Feishu/Lark Open Platform API interfaces as MCP tools, allowing AI assistants to directly call these interfaces and implement various automation scenarios such as document processing, conversation management, calendar scheduling, and more.

Creating a Feishu/Lark Application
Before using the lark-mcp tool, you need to create a Feishu/Lark application:

kaishiapidianranchicreditdiantopjieshu

Visit the Feishu Open Platform or Lark Open Platform and log in
Click "Console" and create a new application
Obtain the App ID and App Secret, which will be used for API authentication
Add the necessary permissions for your application based on your usage scenario
If you need to call APIs as a user, set the OAuth 2.0 redirect URL to http://localhost:3000/callback
For detailed application creation and configuration guidelines, please refer to the Feishu Open Platform Documentation - Creating an Application.

Installing Node.js
Before using the lark-mcp tool, you need to install the Node.js environment.

Using the Official Installer (Recommended):

Visit the Node.js website
Download and install the LTS version
After installation, verify in the terminal:
