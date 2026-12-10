# Yojana Saathi

An AI agent that helps people find the government schemes they likely qualify for. A user describes their situation in plain Hindi or English, and the agent asks follow-up questions and returns a list of matching schemes.

> **Status: in progress.** Started December 2026, targeting a working demo by 17th December, 2026. See [Roadmap](#roadmap) for what is built and what is planned.

## The problem

Many people miss out on government schemes they are eligible for. Eligibility rules are spread across official websites, written in formal language, and hard to match to a personal situation.

## What it does

1. The user describes their situation in chat (Hindi or English), for example age, occupation, income and state.
2. The agent asks follow-up questions when information is missing.
3. For each scheme the user likely qualifies for, it returns:
   - why they qualify
   - a checklist of documents to bring
   - where to apply
   - a link to the official source

## Scope

The first version covers a small set of **6-8 well-documented schemes** [list to be finalised]. A small set that works end to end is the goal, not wide coverage.

## Design decisions

| Decision | Why |
|---|---|
| **Eligibility is decided by code, not by the LLM.** Rules are stored as data and checked deterministically. | An LLM that decides eligibility can hallucinate, and wrongly telling someone they qualify is the worst failure for this product. The LLM only turns the chat into a structured profile and explains the result in plain language. |
| **Strands Agents** to orchestrate the agent | Open-source agent framework from AWS. The agent gets tools to save the profile, check eligibility and fetch scheme details. |
| **DynamoDB** for scheme data, with no vector database | With only a handful of schemes, direct lookup is simpler, cheaper and faster to build than a search index. A vector database would only be justified at hundreds of schemes. |
| **AWS Lambda + API Gateway** for the backend | Fast to deploy and easy to inspect. |
| **React on AWS Amplify** for the frontend | Quick hosting and deploys. |
| **Amazon Bedrock** for the model | Keeps the model call inside the same AWS account as the rest of the stack. [Model to be confirmed] |
| **AWS SAM** for infrastructure as code | The whole stack is defined in code, so a deploy is repeatable. |

## Architecture (planned)

```
User (React on Amplify)
        |
   API Gateway
        |
     Lambda  --->  Strands agent  --->  Amazon Bedrock (LLM)
        |                 |
        |                 +--> tools: save profile / check eligibility / get scheme details
        |
    DynamoDB (schemes + eligibility rules)
```

## Roadmap

- [ ] Pick the 6-8 schemes and write their eligibility rules as data
- [ ] Eligibility checker in code, with tests
- [ ] Strands agent with profile, eligibility and scheme-detail tools
- [ ] Hindi and English conversation with follow-up questions
- [ ] Backend deployed with SAM (Lambda, API Gateway, DynamoDB)
- [ ] React frontend deployed on Amplify
- [ ] Demo walkthrough
- [ ] Optional: login with Cognito

## Built so far

_Nothing yet. This section will be updated as each item above is completed._

## Running locally

_Coming soon._

## Author

Lavnish Kumar Singh, M.Tech CSE, Lovely Professional University.
