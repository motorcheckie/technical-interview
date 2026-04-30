# MotorCheck Technical Test for PHP Developer

## Introduction

As a candidate, you are expected to build a small but production-quality HTTP service that acts as a **credential-aware proxy** to an external API. The service receives a JSON payload, inspects a field within it to determine which set of credentials to use, forwards the request to an external service with the appropriate credentials, and comprehensively logs both the inbound and outbound interactions.

## Objectives

By the end of this exercise you will have delivered a working PHP application that will be reviewed by our team. The application should be well-structured and follow best practices for PHP development.

Our team will review your application based on the following criteria:

- AI usage knowledge and workflow
- PHP Knowledge;
- Object Oriented Programming
- SQL and Relational Database Knowledge using or not ORM;
- Code Style, Readability and Organization
- Problem Solving
- Testing
- Documentation

Your test must be sent as a public repository link.

## Minimum requirements

- Latest stable version of PHP
- Docker
- Docker Compose
- Framework is optional, but if you use it, please use a latest stable version and preferably Laravel or Symfony

## AI Driven Development

You are encouraged to use AI tools to assist in your development process. However, please ensure that you understand the code you are producing and can explain your design decisions. You are also required to document your AI usage in the `AI_DEVELOPMENT_LOG.md` file, along with a brief description of how you used AI to develop the application in the `README.md` file. You don't need to share the AI responses.

## Functional Requirements

### 1. Inbound Endpoint

The service must expose a single HTTP endpoint:

```text
POST /vehicle/lookup
Content-Type: application/json
```

The request body is a JSON object and it must contain at minimum a `country` and `registration` fields:

```json
# Country IE example
{
  "country": "ie",
  "registration": "921D1234" # sample registration number for IE
}

# Country UK example
{
  "country": "uk",
  "registration": "AB12CDE" # sample registration number for UK
}
```

The service must respond with a JSON body reflecting the result of the external API call, including at minimum the HTTP status code and the response body received from the external service.

### 2. Credential Routing

Upon receiving a request, the service must inspect the `country` field and resolve it to one of two named credential sets — **Credential 1** or **Credential 2**.

```text
# The api key below are the valid one configured in the mock server.

# Api key for country IE
Credential 1: simple-api-key-ie

# Api key for country UK
Credential 2: simple-api-key-uk
```

### 3. External API Call

Using the resolved credentials, the service must call the configured external API. The credential must be applied to the outbound request as an `x-api-key` header.

For the purposes of this exercise, you may use the public available API `https://aaf0c9e7-141c-4607-b337-cfdc969ed318.mock.pstmn.io`.

Follow the documentation of the external API to know the request and response format available in [https://documenter.getpostman.com/view/40330151/2sBXqJMMpK](https://documenter.getpostman.com/view/40330151/2sBXqJMMpK)

### 4. Inbound Request Logging (`userRequests.log`)

Every request received by the service and the corresponding response returned to the caller must be written to a log file named `userRequests.log`. You are free to choose the log data and context information stored and it must be stored in json format.

### 5. Outbound Request Logging (`externalRequests.log`)

Every call made to the external API, along with the response received from it, must be written to a log file named `externalRequests.log`. You are free to choose the log data and context information stored and it must be stored in json format.

---

## Technical Requirements

| Requirement                                 | Mandatory   | Notes                                           |
| ------------------------------------------- | ----------- | ----------------------------------------------- |
| Single POST endpoint (`/request`)           | ✅ Yes      | Must accept `application/json`                  |
| Credential routing by `country` field       | ✅ Yes      |                                                 |
| External API call with resolved credentials | ✅ Yes      | Mock or real external service                   |
| `userRequest.log` file                      | ✅ Yes      | Inbound requests + responses with timestamps    |
| `externalRequests.log` file                 | ✅ Yes      | Outbound requests + responses with timestamps   |
| Docker / Docker Compose startup             | ✅ Yes      | `docker compose up` must start the full service |
| Unit tests                                  | ⬜ Optional | Valued but not required                         |

## What to Document

Create a file named `README.md` and add the following information:

- Details about the application stack
- Details about the application architecture
- How to run the application

Question to answer in the README.md file:

- What was your development process workflow and AI Usage?
- Where AI helped you to build the application?
- Where you decided not to use AI and why?

> We are not looking for perfect AI output. We are looking for a developer who understands what they are building, can critically evaluate AI suggestions and fix them if needed, and can guide AI tools toward the right outcome.

## Next Steps

- Send the public repository link to person that contacted you
- Wait for our team to review your solution
- Prepare for a technical interview related to the solution

## License

See `LICENSE` file for details.
