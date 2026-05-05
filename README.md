# Project 9 – Serverless REST API with Azure Functions, Postman, and Application Insights

![Azure](https://img.shields.io/badge/Microsoft-Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Functions](https://img.shields.io/badge/Azure-Functions-0062AD?style=flat&logo=azurefunctions&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Domain](https://img.shields.io/badge/Domain-Serverless%20%7C%20REST%20API%20%7C%20Cloud%20Architecture%20%7C%20Monitoring-blueviolet)

---

## Overview

This project demonstrates the design, deployment, and testing of a **serverless REST API** using **Azure Functions**. Two HTTP-triggered endpoints were built and deployed — a GET endpoint returning a JSON item list and a POST endpoint accepting a request body and returning a confirmation response. Both endpoints were tested live using **Postman** and monitored in real time through **Azure Application Insights**, confirming successful invocations, response times, and request telemetry.

---

## Environment

| Tool | Purpose |
|------|---------|
| Microsoft Azure Portal | Cloud resource provisioning and Function App management |
| Azure Functions (Consumption Plan) | Serverless HTTP-triggered function hosting |
| Postman | API endpoint testing for GET and POST requests |
| Azure Application Insights | Live telemetry, invocation monitoring, and error tracking |
| Node.js | Function runtime and inline code editor |
| GitHub | Documentation, function code, and version control |

---

## API Design

### Endpoints

| Function | Method | URL | Response |
|----------|--------|-----|----------|
| GetItems | GET | /api/GetItems | 200 OK — JSON array of items |
| PostItems | POST | /api/PostItems | 201 Created — confirmation message |

---

## Build Walkthrough

---

### 🟡 Step 1 — Deployed VaultBridge-API Function App

Provisioned the **VaultBridge-API** Function App in Azure Portal using the Consumption (Serverless) plan with Node.js runtime on Windows. Confirmed the app deployed successfully with Status: Running. Both functions — GetItems and PostItems — were visible in the Functions tab with HTTP trigger type and Enabled status confirmed.

**Function App Details:**
- Resource Group: VaultBridge-RG
- Location: West Europe
- OS: Windows
- Runtime: 4.1048.200.26180
- App Service Plan: ASP-VaultBridgeRG-81bc (Y1:0)

![Function App Overview](function-app-overview.png)
*VaultBridge-API Function App — Status: Running, GetItems and PostItems both Enabled with HTTP triggers confirmed*

---

### 🔵 Step 2 — Built GetItems Function (GET Endpoint)

Opened the GetItems function in the Code + Test inline editor. Wrote the function to log a trigger message and return a JSON array with two items — Item A and Item B — with a 200 status and application/json Content-Type header. Confirmed the editor connected to live function logs successfully.

**Function Code:**
```javascript
module.exports = async function (context, req) {
    context.log('GetItems function triggered.');
    const items = [
        { id: 1, name: "Item A" },
        { id: 2, name: "Item B" }
    ];
    context.res = {
        status: 200,
        headers: { "Content-Type": "application/json" },
        body: items
    };
};
```

![GetItems Function Code](getitems-function-code.png)
*GetItems Code + Test — function returning JSON array with 200 status, live logs connected*

---

### 🔵 Step 3 — Built PostItems Function (POST Endpoint)

Opened the PostItems function in the Code + Test editor. Wrote the function to read the request body, extract the name field, and return a 201 Created response with a confirmation message. If no name is provided the function defaults to Unknown.

**Function Code:**
```javascript
module.exports = async function (context, req) {
    context.log('PostItem function triggered.');
    const name = (req.body && req.body.name) ? req.body.name : 'Unknown';
    context.res = {
        status: 201,
        headers: { "Content-Type": "application/json" },
        body: {
            message: `Item '${name}' received successfully`,
            status: "created"
        }
    };
};
```

![PostItems Function Code](postitems-function-code.png)
*PostItems Code + Test — function reading request body and returning 201 Created confirmation*

---

### 🟠 Step 4 — Tested GET Endpoint in Postman

Copied the GetItems function URL from the Azure Portal and executed a GET request in Postman. The response returned Status: 200 OK with the correct JSON body containing both items — id 1 name Item A and id 2 name Item B. Response time confirmed at 458ms.

**GET Test Result:**
- URL: https://vaultbridge-api-cbfhfnf8amh5hzg6.westeurope-01.azurewebsites.net/api/GetItems
- Status: 200 OK
- Response Time: 458ms
- Body: JSON array with Item A and Item B confirmed

![Postman GET Response](postman-get-response.png)
*Postman GET request — 200 OK response with correct JSON array returned from live Azure Function*

---

### 🟠 Step 5 — Tested POST Endpoint in Postman

Sent a POST request to the PostItems endpoint with a raw JSON body containing name: Item C. The function returned Status: 201 Created with the confirmation message confirming the item was received successfully.

**POST Test Result:**
- URL: https://vaultbridge-api-cbfhfnf8amh5hzg6.westeurope-01.azurewebsites.net/api/PostItems
- Request Body: {"name": "Item C"}
- Status: 201 Created
- Response Time: 796ms
- Body: Item 'Item C' received successfully, status: created

![Postman POST Response](postman-post-response.png)
*Postman POST request — 201 Created response with Item C confirmation returned from live Azure Function*

---

### ✅ Step 6 — Monitored Live Telemetry in Application Insights

Navigated to Application Insights for VaultBridge-API and reviewed the live telemetry dashboard. Confirmed 31 total server requests, average server response time of 11.98ms, and 18 failed requests captured in the failed requests chart. All activity visible within the 1-hour monitoring window reflecting the Postman test invocations.

**Application Insights Metrics:**
- Server Requests: 31
- Average Response Time: 11.98ms
- Failed Requests: 18
- Availability: Tracked
- Monitoring Window: 1 hour

![Application Insights Telemetry](application-insights-telemetry.png)
*VaultBridge-API Application Insights — 31 server requests, 11.98ms avg response time, failed requests and availability tracked*

---

## API Endpoints Reference

| Endpoint | Method | Auth | Response Code | Response Body |
|----------|--------|------|--------------|---------------|
| /api/GetItems | GET | Anonymous | 200 OK | JSON array of items |
| /api/PostItems | POST | Anonymous | 201 Created | Confirmation message with item name |

---

## Skills Demonstrated

| Skill | How It Was Applied |
|-------|--------------------|
| Serverless Architecture | Deployed Function App on Azure Consumption (Serverless) plan |
| REST API Development | Built GET and POST HTTP-triggered endpoints with correct status codes |
| Function Code | Wrote Node.js async functions with request handling and JSON responses |
| API Testing | Tested both endpoints in Postman and verified response body and status |
| Cloud Monitoring | Reviewed live telemetry in Application Insights for requests and errors |
| Azure Portal | Provisioned and managed Function App, functions, and monitoring resources |
| JSON Response Design | Returned correctly structured JSON with proper Content-Type headers |

---

## Lessons Learned

**Serverless means no server management, not no infrastructure.** The Consumption plan auto-scales, auto-provisions, and charges only for execution time. But the cold start delay on the first invocation (visible in the 458ms GET response vs 11.98ms average) is a real tradeoff. In production, always-warm premium plans are used for latency-sensitive APIs. Understanding these tradeoffs is part of cloud architecture decision-making.

**HTTP status codes are part of the API contract.** Returning 200 for a GET and 201 for a POST is not arbitrary. These codes tell the client exactly what happened. A 200 means the request succeeded and data was returned. A 201 means a resource was created. Returning the wrong code breaks integrations silently. Every developer, cloud engineer, and security analyst who works with APIs needs to understand what each status code communicates.

**Application Insights shows you what Postman cannot.** Postman confirms a response was received. Application Insights shows how many requests hit the function, how long they took, which ones failed, and what the error was. The 18 failed requests visible in the telemetry represent real invocations that returned errors during testing. In a production environment those failures would trigger alerts and feed into incident response workflows.

---

## 💼 Real-World Application

Serverless APIs power real-time features across virtually every modern cloud application. Cloud engineers build and maintain these endpoints. Application security engineers audit them for authentication gaps, injection vulnerabilities, and exposed function keys. DevOps teams monitor them through Application Insights and set up alerting for error rate thresholds. Understanding how to build, test, and monitor a serverless API is a foundational cloud skill that applies across engineering, security, and operations roles in any organization running on Azure or AWS Lambda.

---

## References

- [YouTube: Serverless REST API with Azure Functions](https://www.youtube.com/watch?v=3HZjmYohlgc)
- [Azure Functions Documentation](https://learn.microsoft.com/en-us/azure/azure-functions/)
- [Azure Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)
- [HTTP Status Codes Reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
