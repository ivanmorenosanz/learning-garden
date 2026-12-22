---
tags: [nutanix, learning, nai, user-management, endpoints, api-keys]
created: 2026-11-18
updated: 2026-12-22
source:
  - Nutanix University — NAIA 6.10, Module 3 "Working with Users, Models, and Endpoints"
---

# Chapter 02 — Working with Users, Models, and Endpoints

> Up: [[Nutanix/NAIA/NAIA|Nutanix NAIA index]] · Prev: [[Nutanix/NAIA/01_Introduction_and_Installation|01 — Introduction & Installation]] · Next: [[Nutanix/NAIA/03_Monitoring_and_Troubleshooting|03 — Monitoring & Troubleshooting]]

**In this chapter** we take the NAI platform that [[Nutanix/NAIA/01_Introduction_and_Installation|01 — Introduction & Installation]] stood up and turn it into a service a whole team can use. The course calls this *post-installation configuration*, and it walks the building from empty to busy in the order you'd actually do it: **users and roles** (who may log in and what they may do), **platform onboarding** (credentials so NAI can talk to Hugging Face and NVIDIA NGC), **models** (three paths an LLM can take into the catalog), and finally **endpoints and API keys** — the serving layer that turns a stored model into something an application calls in real time. For the theory underneath the serving vocabulary, the vault's [[AI/00_MOCs/MOC_AI|Learning/AI hub]] is the natural companion. Three exam magnets live here: **the built-in admin role cannot be modified**, **a model being non-validated doesn't make it un-importable**, and **an API key's value is shown exactly once**.

---

## 2.1 Post-installation configuration — from empty platform to working service

A freshly deployed NAI instance works, but nobody has a badge, nothing is wired to the outside world, and no workloads are running. This module is the move-in checklist, and its four tasks depend on each other in a strict order:

1. **User management** — create the humans who will administer or consume NAI, attached to roles whose permissions are predefined.
2. **Platform onboarding** — before NAI can pull a single model from Hugging Face or NVIDIA NGC, it needs credentials for those platforms.
3. **Models** — import LLMs so there is something to serve.
4. **Endpoints and API keys** — publish a model as a real-time inference service and hand developers the key that unlocks it.

You can't skip ahead: no credentials means no imports, and an endpoint has nothing to serve until a model exists. The sections below follow exactly that dependency chain.

## 2.2 Users and roles — what NAI ships with

Before anyone can work in NAI, the question is who gets in and what they're allowed to touch. After you deploy Nutanix Enterprise AI, you create **custom users** to give members of your team access — and what each user can do is decided entirely by their **role**.

By default, NAI provides an **admin** role out of the box. It is the superuser: permissions allow it to **add, update, modify, and delete users**; **create, update, and delete API keys**; **view audit events**; **enable or disable Pulse**; and more. Alongside it, NAI defines two role personas you assign to the users you create — **AI/ML Admin** and **AI/ML User** — and their permissions are **predefined and cannot be modified**. The course's partial permission list is enough to see the shape of the split: admins run the platform, users consume models.

| Privilege | AI/ML Admin | AI/ML User |
|---|---|---|
| Add user | Yes | No |
| Update user details | Yes | No |
| Import LLMs | Yes | Yes |
| Create endpoints | Yes | Yes |
| Manage settings | Yes | No |

> [!info] Where the full list lives
> The table above is deliberately partial. The complete permission matrix is on the **User Roles in Nutanix Enterprise AI** page of the Nutanix Enterprise AI Guide, on the **Support and Insights Portal** — that's also where the course sends you for anything role-related.

Notice the intent in that split: an AI/ML User can import models and create endpoints — the *work* of the platform — but cannot manage users or settings, the *government* of the platform. Which also explains why the built-in roles never need editing.

## 2.3 The Users dashboard — the user lifecycle and its two traps

All user administration happens on NAI's dedicated **Users dashboard**, where you can **add, update, activate, and deactivate** users. Creating a user means assigning them one of the two custom personas — AI/ML Admin or AI/ML User. Updating covers **some** parameters of a custom user — the **name, email ID, and role** — which is worth noting both for what's there (role changes are allowed) and for the word *some* (not every attribute is editable). Activation and deactivation is the access valve: **activate a user role to grant access to NAI and its features, deactivate to remove it**.

Two properties of this lifecycle come straight from the course's own knowledge checks, and both are favorite traps:

> [!important] The built-in admin role is immutable
> The default **admin** role **cannot be updated or deleted**. The *only* operation that can be performed on it is a **password reset**. If an exam scenario has an admin failing to modify the "admin" role's permissions, the answer is that built-in role permissions can't be changed — not a permissions problem, not a CLI workaround.

> [!warning] Custom roles are never deleted — only deactivated
> Once a custom role (user) has been created, it can only be **deactivated via the GUI**; there is no delete option. Deactivation prevents the role from functioning, and the role **can be reactivated at any time**. If a scenario has an admin hunting for a missing delete button, nothing is broken and no license is limiting them — deactivation *is* the retirement path.

So the mental model is a switch, not a trash can: identities toggle between active and inactive, and only the built-in admin stands apart as permanent and untouchable.

## 2.4 Onboarding AI/ML platforms — Hugging Face tokens and NGC keys

With the team badged in, the next dependency is the outside world: NAI imports its models from **Hugging Face** and the **NVIDIA NGC Catalog**, and both require authentication *before* the first import. Both platforms follow the same credential dance, with one rule that surprises people:

> [!important] NAI never generates these credentials
> Neither the **Hugging Face user access token** nor the **NVIDIA NGC personal key** can be generated inside NAI. Each is created on the platform's own site, then **added to (and later replaced in) NAI**. If you're hunting for a "generate token" button in the NAI UI, stop — it isn't there.

For **Hugging Face**, the credential is a **user access token**, which allows an application to authenticate with Hugging Face services. Tokens are generated and managed from the **Settings page of your Hugging Face profile**. For **NVIDIA NGC**, the credential is a **personal key** — an authentication token used to access, interact, and authenticate with NGC services when using the **NGC CLI, the Docker CLI, or API requests**. Personal keys are generated and managed from your **NVIDIA NGC profile**.

| | Hugging Face | NVIDIA NGC |
|---|---|---|
| Credential type | User access token | Personal key |
| Generated / managed at | **Settings** page of your HF profile | Your NVIDIA NGC profile |
| What it authenticates | Hugging Face services | NGC services — via NGC CLI, Docker CLI, or API requests |
| Generated inside NAI? | No — add and replace only | No — add and replace only |

> [!tip] Use corporate accounts, not personal ones
> A best practice for both platforms: make sure the tokens come from a **corporate account**, not an individual's personal account. That way no single person can disable keys that are used in a **production environment** — the course's own words, and a small governance decision that saves a very bad day.

Tokens expire or get rotated, which is why NAI supports **replacing** a stored credential without touching anything downstream.

## 2.5 Working with models — three ways an LLM enters NAI

Credentials in place, NAI can now fill its model catalog. The headline feature is that you can import **pre-validated LLMs from Hugging Face and the NGC Catalog directly from the UI**: validated models are the ones Nutanix has **tested and confirmed to run successfully on NAI**, and their **CPU and memory requirements are automatically populated when you deploy an endpoint** — a quiet but real convenience, because sizing lands pre-filled instead of guessed.

> [!important] Pre-validated is a badge, not a gate
> **Even if a model has not been validated, it can still be imported into NAI.** Pre-validation means "tested by Nutanix and confirmed to work"; it does not mean "everything else is unsupported." The full list of validated models lives on the **Pre-validated Models** page of the Nutanix Enterprise AI Guide (Support and Insights Portal).

> [!example] The 50/20 filter scenario
> The course's own knowledge check paints it: an admin importing a model sees **50 models available**, but filtering the list to pre-validated ones shows only **20**. Does NAI support only 20? No — **any of the 50 can be deployed**; 20 of them simply carry Nutanix's tested-and-confirmed badge.

Direct import needs internet access, though, so the course offers a second path for the places that don't have it: download an LLM from Hugging Face to **local storage, an NFS file share, or an S3-compatible Object bucket**, then import it into NAI. This is the path for **air-gapped or dark site installations**, where internet access isn't available at all. The third path is aimed at experts: importing **custom LLMs**, meant for users with **advanced LLM knowledge** who want to bring a **fine-tuned LLM** or the **latest version of an existing LLM** that validation hasn't caught up with yet.

| Import path | How it works | Best for |
|---|---|---|
| **Pre-validated import** | Pull directly from Hugging Face or the NGC Catalog in the UI; CPU/memory requirements auto-populate at endpoint deployment | Day-to-day imports of known-good models |
| **Manual download + import** | Download from HF to local storage, NFS share, or S3-compatible bucket, then import | Air-gapped / dark sites with no internet access |
| **Custom LLM** | Bring your own fine-tuned or newer-than-validated model | Advanced users with specific model needs |

On the NGC side specifically, the direct-import flow is called **importing an NVIDIA NIM from the NGC Catalog** — NIM being NVIDIA's packaged, container-ready model format — and it shows up as its own import mode on the dashboard, which is where we go next.

## 2.6 The Models dashboard — the attributes you'll be asked about

Every model, however it arrived, lands in one place: the **Models dashboard**, which lists each imported model and its attributes. Two of these attributes are pure memorization fodder:

![[03_NAI-2-3-models-dashboard-blurred.jpg]]

- **Model Instance Name** — the name *you* specify while importing the model into NAI.
- **Model** — the name of the model as stored in the **Hugging Face or NVIDIA database** (not your label).
- **Developer** — the company that developed the model.
- **Import Mode** — how it got here: **Hugging Face, NVIDIA NIM, or Manual Upload** (exactly the three paths of section 2.5, as the dashboard records them).
- **Type** — what the model *does*: **Embedding, Reranker, Safety, or Text Generation**.
- **Imported By** — the user who imported it.
- **Status** — where it is right now: **Active, Failed, Pending, or Processing**.

> [!info] The Type column is your model taxonomy
> The four values — **Embedding** (vectorizing text for search/RAG), **Reranker** (reordering candidate results), **Safety** (guardrail models), and **Text Generation** (chatbot-style completion) — map directly to the jobs an endpoint will later do. The [[AI/00_MOCs/MOC_AI|Learning/AI hub]] covers what each model family is for; here you only need to recognize the names.

Deleting an LLM is also done from this dashboard — and it inherits the platform-wide rule you'll meet again with endpoints: **validate any associations before deleting any entity in NAI, because deleted entities cannot be recovered**.

## 2.7 Endpoints — putting an LLM on the network

A model sitting in the catalog helps nobody. **Endpoints** are how NAI makes an LLM consumable: after you create an endpoint, you can **deploy and use an LLM in real-time applications**. An **AI inference endpoint** lets an application **send input data to the LLM and receive predictions or responses**, handling requests **in real time** — generating text, answering questions, or making predictions. You then **share the endpoint with developers** so they can incorporate it into their AI applications, such as **chatbots or document summarizations**. (In serving terms, the endpoint is the front door and the model is the engine behind it — the [[AI/00_MOCs/MOC_AI|Learning/AI hub]] has the theory.)

One default trips people up:

> [!important] Concurrency: unlimited by default, and changes are not retroactive
> **By default, NAI does not limit or modify the maximum number of inference requests an endpoint can handle simultaneously.** A **Kubernetes cluster administrator** can configure that maximum in **Knative** (see *container concurrency* in the Knative documentation) — but NAI applies the new configuration **only to endpoints created after the change**. **Existing endpoints will not update retroactively.** Scenario flavor: if you raise the concurrency cap today, yesterday's endpoints keep the old behavior until recreated.

So the deployment order matters twice over: models must exist before endpoints, and configuration must land before the endpoints that should honor it.

## 2.8 The endpoint lifecycle — create, hibernate, test, delete

Endpoints have a full lifecycle, and each stage answers a different operational question.

**Creating** is the deploy step covered above: pick a model, expose it, and NAI sizes it for you when the model is pre-validated. **Hibernating** answers "what do I do with endpoints I'm not using right now?" — if you have multiple endpoints you **don't want to delete but are also not using**, hibernation lets you **release their resources without deleting the endpoints themselves**. A hibernated endpoint **can be resumed later at any time, if enough resources are available to spin it back up** — the honest caveat being that resume isn't guaranteed if the cluster has since filled up.

**Viewing the sample API request** answers "how does a developer actually call this?" — for each endpoint you can **view and copy a sample API request** and share it with your application developers, so they can access the endpoint and integrate it with their applications.

> [!warning] Deletion is permanent and doesn't check your work
> **Endpoints can be deleted even if they are in use.** Before deleting any entity in NAI, **validate its associations — keys, endpoints, models, and so on** — because **deleted entities cannot be recovered**. There is no "are you sure it's idle?" guard; the blast radius check is entirely yours.

**Testing** answers "does this actually work?" — and it splits by model type. For an endpoint created with a **text generation** LLM, you can test it directly in NAI to **verify the endpoint's configuration and ensure the API connection to the LLM is active**. For endpoints built on **non-text-generation LLMs** (think embedding, reranker, safety models), there's no in-console chat to poke at: you must **copy the sample code** — which contains the **URL and API key** required to access the endpoint — **and run it in your application**.

> [!tip] Check the status before you test
> Before testing any endpoint, make sure its status is **Active**. Testing a Pending or Processing endpoint tells you nothing about the configuration — it tells you the deployment isn't finished.

## 2.9 API keys — the credentials developers actually hold

The last piece of the puzzle is authentication on the consumer side: an endpoint is reachable, but who may call it? **API keys** govern that, and they live on the **API Keys tab of the Endpoints dashboard** — a deliberate placement, because a key's whole job is to be associated with endpoints.

![[03_NAI-2-3-API-keys-dashboard-blurred.jpg]]

- **Key Name** — the name you provide when creating the key.
- **Key Value** — the actual value of the key, **masked** on the dashboard.
- **Endpoints** — the endpoints associated with the key; **a single API key can be associated with multiple endpoints**.
- **Created By** — the user who created the key.
- **Status** — **Active or Inactive**.

The Key Value row hides the chapter's last exam magnet:

> [!important] The key value is shown exactly once
> You **cannot view the key value after you generate it and close the API Key Details dialog box**. It is masked forever after that. **If you lose the key value, you must generate a new key** — there is no "show my key" recovery path.

The rest of the key lifecycle mirrors the user lifecycle from section 2.3: keys are **created**, **assigned and unassigned** (to and from endpoints — one key can serve several), **activated and deactivated**, and finally **deleted**. Treat the API Key Details dialog like a password manager's "copy now" moment, and deactivate rather than delete when you merely want a developer locked out temporarily.

## Key takeaways

- **Roles**: the built-in **admin** role is immutable (only a **password reset** is possible on it); **AI/ML Admin** and **AI/ML User** have **predefined, unmodifiable** permissions — admins manage users and settings, both roles import LLMs and create endpoints.
- **User lifecycle** on the Users dashboard: create, update (**name, email ID, role**), activate, deactivate — custom roles are **never deleted, only deactivated**, and can be reactivated any time.
- **Platform onboarding**: both the **Hugging Face user access token** (generated on the HF profile **Settings** page) and the **NVIDIA NGC personal key** (for **NGC CLI, Docker CLI, or API requests**) are generated **outside NAI** and then added/replaced in NAI — from **corporate accounts**, so no individual can disable production keys.
- **Models**: pre-validated = **tested by Nutanix, confirmed to work on NAI**, with **CPU/memory auto-populated** at endpoint deployment — but **any listed model can be imported**; manual download to **local storage, NFS share, or S3-compatible bucket** serves air-gapped sites; custom imports serve fine-tuned or newer models.
- **Models dashboard**: import modes **Hugging Face / NVIDIA NIM / Manual Upload**; types **Embedding, Reranker, Safety, Text Generation**; statuses **Active, Failed, Pending, Processing**.
- **Endpoints**: real-time inference, shareable with developers; **no request limit by default**, and Knative container-concurrency changes apply **only to endpoints created afterward**; **hibernation** releases resources while keeping the endpoint resumable; deletion works **even in use** and is **unrecoverable**.
- **API keys**: value visible **only until you close the API Key Details dialog** — lose it and you generate a new key; **one key can map to multiple endpoints**; lifecycle is assign/unassign, activate/deactivate, delete.

## Test yourself

1. **An NAI admin is attempting to update the permissions of the default "admin" user role in NAI but is unable to do so. What could be the issue?**
   - ✅ The permissions of the built-in admin role cannot be changed.
   - ☐ The admin does not have the required permissions to update the "admin" role.
   - ☐ There is no built-in NAI admin role.
   - ☐ The built-in admin role can only be modified via the CLI.

   *Why:* The built-in admin role cannot be updated or deleted — the only operation possible on it is a password reset.

2. **An admin has created a handful of custom roles in NAI. Two are no longer used, so the admin wants to delete them — but cannot find the option. What could be the issue?**
   - ☐ The admin does not have the required permissions to delete these custom roles.
   - ✅ Custom roles in NAI cannot be deleted. They can only be deactivated.
   - ☐ Something has gone wrong; the admin should contact Nutanix Support for assistance.
   - ☐ The NAI deployment likely has a Starter license, which allows custom roles to be created but not deleted.

   *Why:* After creation, a custom role can only be deactivated via the GUI — deactivation stops it from functioning, and it can be reactivated at any time.

3. **In the context of NAI, what is a pre-validated LLM?**
   - ✅ An LLM that has been tested by Nutanix and confirmed to work in NAI.
   - ☐ An LLM developed in partnership with Hugging Face or NVIDIA specifically for use with NAI.
   - ☐ An LLM that has been fine-tuned by Nutanix for specific use cases.
   - ☐ An LLM that has been optimized by Nutanix to perform well on NAI.

   *Why:* Pre-validated models are simply those Nutanix has tested and confirmed to run successfully on NAI.

4. **An admin importing a model sees 50 models available, but filtering for pre-validated models shows only 20. Does this mean NAI supports only those 20 models?**
   - ☐ Yes, models that have not been validated cannot be imported.
   - ☐ No, models that have not been validated can still be deployed but only with guidance from Nutanix Support.
   - ✅ No, any of the 50 models can be deployed. 20 of those models have been tested by Nutanix and confirmed to work with NAI.
   - ☐ No, depending on the environment, a few of the remaining 30 models may be supported as well.

   *Why:* If 50 models are listed as available for import, any of them can be imported — pre-validation only marks the subset Nutanix has tested and confirmed.

---

**Next chapter:** [[Nutanix/NAIA/03_Monitoring_and_Troubleshooting|03 — Monitoring & Troubleshooting]], where you learn to watch what you built.
