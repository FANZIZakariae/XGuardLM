# XGuardLM — Privacy and Prompt-Injection Defense for LLM Applications

XGuardLM is an application-security solution developed during an internship at **XAI.ma** to protect enterprise conversations with large language models. The system secures both sides of the interaction: it protects the user’s sensitive information before a request reaches the model and prevents malicious prompts from crossing the model boundary.

The production source code, training data, policy checkpoints, thresholds, and deployment infrastructure are private and remain the property of the organization. This repository presents the public-facing interface and system architecture without exposing proprietary assets.

## Business need

Organizations want to use LLMs with operational and customer data, but an ordinary chat interface creates two important risks:

- prompts may contain names, email addresses, phone numbers, locations, or other personally identifiable information;
- attackers may attempt prompt injection to reveal hidden instructions, bypass controls, or manipulate the model.

XGuardLM introduces a controlled gateway between the user and the LLM so unsafe requests can be stopped and sensitive values do not need to enter the model context in clear text.

## How the system works

### 1. Prompt-injection policy gate

Every incoming request is evaluated by a binary `ALLOW / BLOCK` policy trained with **Proximal Policy Optimization (PPO)** on legitimate and malicious prompts.

The policy observes prompt characteristics and learned representations, then selects an action:

- `ALLOW` continues through the protected model route;
- `BLOCK` terminates the request before the LLM is called and asks the user to reformulate it.

The reinforcement signal rewards correct decisions and penalizes both missed attacks and unnecessary blocks.

### 2. Input privacy protection

Allowed prompts pass through **LLM Guard**. Its anonymization stage detects sensitive entities and replaces them with stable placeholders such as:

```text
Zack El Mansouri → [PERSON_1]
zack@example.com → [EMAIL_1]
```

The placeholder-to-original mapping remains inside a short-lived local vault. Only the protected prompt is released to the model.

### 3. Protected LLM processing

The downstream LLM receives the approved, anonymized request. It can preserve the placeholders while generating a useful answer but cannot access the original identity mapping.

### 4. Output validation and restoration

The response crosses an output protection boundary. After the response is checked, LLM Guard’s deanonymization stage restores authorized values from the local vault. The user receives natural text while the privacy transformation remains transparent.

## System architecture

The public system map contains two complementary views:

- **Runtime defense:** user prompt → PPO policy gate → LLM Guard anonymization → local PII vault → LLM → output scan → controlled deanonymization.
- **PPO training:** labeled prompt corpus → state features → policy action → environment evaluation → reward → PPO update → versioned checkpoint.

## Technology stack

- Python and Streamlit for the secured chat application
- PPO-based reinforcement learning for the injection policy
- PyTorch-compatible model checkpoints
- LLM Guard for anonymization and deanonymization
- Local mapping vault for sensitive values
- LLM adapter behind controlled input and output boundaries

## Public repository scope

This repository contains a static, interactive representation suitable for explaining the product workflow and architecture. It does not contain:

- XAI.ma production source code;
- proprietary prompts or training datasets;
- policy checkpoints, weights, or decision thresholds;
- customer data or real conversation history;
- production endpoints, credentials, or infrastructure configuration.

## Run the public interface

From the parent directory:

```powershell
python -m http.server 4173 --directory XGardLM
```

Open <http://localhost:4173>.

The interface has no build step and can be published directly with GitHub Pages or another static host.

## Reference

[LLM Guard](https://github.com/protectai/llm-guard) is the open-source security toolkit represented in the privacy layer.
