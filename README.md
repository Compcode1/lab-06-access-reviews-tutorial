# Lab 06 — Access Reviews: Ownership, Scope, and Authority (SC-300 Core)

## Lab Objective

This lab exists to resolve one of the most difficult areas on the SC-300 exam:
**who can perform access reviews, on what objects, and why**.

This is not a click-path lab.
This is a **reasoning lab** designed to build a stable mental model that can be applied under exam pressure.

Microsoft Entra ID P2 is required for access reviews.  
This lab assumes P2 is enabled.

---

## SimplifyDeep Prime Rule

**Access Reviews do NOT grant authority.**  
They only allow review of access that already exists.

> You can only review access over objects you already have authority over.

This rule explains 90% of access review exam questions.

---

## Core Dimensions of Access Review Authority

Every access review question reduces to four dimensions:

1. **Object Type** — What is being reviewed?One clean rule (memorize this)

If it holds memberships or assignments, it is an access review container.
Microsoft may call it an “object type”.
We will call it a container.
2. **Ownership** — Who owns the object?
3. **Role Authority** — What directory role does the reviewer have?
4. **Scope** — Which identities are included in the review?

If any dimension fails, the answer is incorrect.

---

# Dimension 1 — Object Type Subject to Access Reviews (SimplifyDeep)

## SimplifyDeep Rule (read first)

**Access reviews do NOT review “users.”  
Access reviews review membership or assignment relationships inside specific containers.**

Before you can answer *who can review access*, you must first answer:

> **What kind of container is being reviewed?**One clean rule (memorize this)

If it holds memberships or assignments, it is an access review container.
Microsoft may call it an “object type”.
We will call it a container.

This dimension defines **what is being reviewed**, not **who is reviewing** and not **who is inside**.

---

## Core Concept: What Is an “Object” in Access Reviews?

In Microsoft Entra ID (formerly Azure Active Directory):

- An **object** is a container that can hold identities
- Access reviews examine **who is assigned to that container**
- Authority depends on **the container type**, not the identities inside it

The SC-300 exam exploits confusion between:
- Users
- Roles
- Groups
- Applications

This section removes that ambiguity.

---

## Object Type 1 — Microsoft Entra ID Groups

### What this object is
A **group** is a container that holds identities.

There are two common group types:
- **Security groups**
- **Microsoft 365 groups**

Both behave the same for access reviews.

### What can be inside a group
- Users (regular users)
- Privileged users (admins)
- Service principals (apps)
- Other groups (nested)

### What an access review does here
An access review evaluates:
- Who is a **member** of the group
- Whether they should remain a member

### Authority model (high level)
- Groups **have owners**
- Ownership conveys authority

(Authority rules are fully covered in Dimension 2 — this dimension only defines the object.)

---


## Container Type 2: Applications (Enterprise Applications)

---

## SimplifyDeep Definition

**In Access Reviews, “Applications” means reviewing _who is allowed to sign in to an application_, not reviewing the application itself.**

Access Reviews evaluate **assignments held by the Enterprise Application object**.

---

## Core Concept (Single Direction, No Ambiguity)

**Users and groups are assigned _to_ an Enterprise Application.**  
**An Enterprise Application holds an assignment list.**

Assignment direction is always:

Users / Groups  ─────────▶  Enterprise Application

This direction never reverses.

---

## What Is an Enterprise Application?

An **Enterprise Application** is:

- The **service principal instance of an application inside your tenant**
- The **access control container** that decides:
  - Who may sign in
  - Who is denied sign-in

It is **not**:
- Application code
- Software binaries
- An application registration
- An API definition

Think of it as:

**The sign-in gate for an application within a tenant**

---

## Application Registration vs Enterprise Application

| Concept | Purpose |
|------|--------|
| Application Registration | Defines _what the app is_ (client ID, permissions, scopes, redirect URIs). |
| Enterprise Application | Controls _who may sign in to the app_ in this tenant. |

**Access Reviews operate only on the Enterprise Application.**

They never evaluate application registrations.

---

## What Can Be Assigned to an Enterprise Application?

**Assignable entities (final, precise list):**
- Users
- Groups (Security Groups or Microsoft 365 Groups)

**Not assignable:**
- Service principals
- Devices
- Other applications

So the Enterprise Application assignment list may contain:

- User A  
- User B  
- Group X  

---

## Service Principals and API Access (Clarification)

Service principals **can access APIs**, but **not via Enterprise Application assignments**.

They use:
- OAuth permission grants
- Application permissions
- API scopes

These mechanisms are **out of scope for Access Reviews**.

**Access Reviews do not evaluate service-to-service API access.**

---

## What Does an Application Access Review Evaluate?

An Application Access Review asks:

**“Should these users and groups remain assigned to this Enterprise Application?”**

It evaluates:
- Existing assignments
- Business justification
- Continued need for access

It may:
- Approve access
- Remove access
- Require re-attestation

---

## Authority Model (Exact)

Who can create or manage an access review for an Enterprise Application:

- Application Owner
- Identity Governance Administrator
- Global Administrator

Ownership is **scoped to the application**, not tenant-wide.

---

## SimplifyDeep Translation of Microsoft Language

When Microsoft says:

**“Review access to an application”**

They mean:

**Review the assignment list held by the Enterprise Application object**

Never:
- App code
- Application registrations
- API permissions

---

## Exam-Critical Rule

If an SC-300 question mentions:
- Enterprise Application
- Reviewing access to an app
- Application access review

Then the reviewed object is:

**User and group assignments _to_ the Enterprise Application**

---

## Final SimplifyDeep Summary

- Enterprise Application = access container  
- Assignments live _on_ the application  
- Users and groups flow _into_ the application  
- Access Reviews evaluate that assignment list only  

---

## Object Type 3 — Directory Roles  
*(Also called: Entra ID Administrative Roles)*

### This is a critical definition — read carefully

A **directory role** is:
- An **administrative role**
- That grants **tenant-wide identity authority**

Examples:
- Global Administrator
- User Administrator
- Security Administrator
- Conditional Access Administrator

### What directory roles are NOT
- They are **not users**
- They are **not groups**
- They do **not** have owners

Users are **assigned** directory roles, but users themselves are **not directory roles**.

### What an access review does here
An access review evaluates:
- Which users are assigned to a **directory role**
- Whether they should retain that administrative authority

### SimplifyDeep naming correction
These terms are interchangeable:
- **Directory roles**
- **Entra ID administrative roles**

They mean the same thing.

### Directory Roles vs. Privileged Roles (SimplifyDeep Clarification)

**Directory roles** and **Microsoft Entra ID administrative roles** are the same thing; the terms are interchangeable and refer to tenant-wide administrative roles defined in Microsoft Entra ID (for example, Global Administrator, User Administrator, Global Reader). 
The term **privileged role** does **not** describe a separate role type. Instead, it is a **risk classification** applied to some directory roles based on the level of authority and potential impact they grant. Highly powerful directory roles (such as Global Administrator, Privileged Role Administrator, Security Administrator, or Conditional Access Administrator) are considered **privileged roles** and are typically managed using **Privileged Identity Management (PIM)**. 
Less powerful directory roles (such as Global Reader, Reports Reader, and Security Reader) are still **directory roles / Entra ID administrative roles**, but they are **not considered privileged** because they grant read-only or low-impact permissions. As a result, these lower-impact roles are usually **not PIM-managed**, even though they are administrative in nature. In short: **all privileged roles are directory roles, but not all directory roles are privileged roles**—the distinction is based on impact, not role type.


---

## Object Type 4 — Privileged Roles Managed Through PIM

### What this object is
This is a **subset of directory roles** that are managed using:

**Privileged Identity Management (PIM)**

PIM adds:
- Time-bound assignments
- Approval workflows
- Just-In-Time activation

### Important SimplifyDeep rule
> PIM does NOT create new roles.  
> PIM governs **how existing directory roles are assigned and activated**.

### What an access review does here
An access review evaluates:
- Eligible or active assignments to privileged roles
- Whether those assignments should continue to exist

---

## Why These Object Types Matter (Exam Reality)

Each object type:
- Represents a **different container**
- Has **different authority rules**
- Enables **different reviewers**

The exam never asks:
> “Who can review a user?”

It asks:
> “Who can review **membership in X**?”

If you do not first identify **X**, you cannot answer the question.

---

## SimplifyDeep Summary Table

| Object Type | What Is Being Reviewed | Are There Owners? |
|------------|------------------------|-------------------|
| Entra ID Group | Group membership | Yes |
| Enterprise Application | App assignments | Yes |
| Directory Role | Role assignments | No |
| PIM Role | Privileged role eligibility | No |

---

## One-Sentence SimplifyDeep Anchor

**Access reviews are about controlling relationships inside containers, and every container type follows different authority rules.**


---

# Dimension 2 — Ownership (Access Review Authority)

---

## SimplifyDeep Definition (read this first)

**Ownership defines who has inherent authority to manage and review access for a specific container _without_ holding tenant-wide administrative roles.**

Ownership is not cosmetic.  
Ownership is a **delegated authority boundary**.

---

## What “Ownership” Means in Microsoft Entra ID

In Microsoft Entra ID, certain containers can have one or more **owners**.

An **owner** is a non-tenant-wide administrator who is explicitly granted authority over a specific object.

Ownership answers the question:

**“Who can govern access to this object without being a Global Administrator?”**

---

## Ownership Is Object-Specific

Ownership is not a global property.  
It exists **per object**, and only for certain object types.

Ownership applies to:
- Security Groups
- Microsoft 365 Groups
- Enterprise Applications

Ownership does **not** apply to:
- Directory Roles
- Azure RBAC roles
- PIM role assignments

This distinction is critical for the exam.

---

## Two Possible Ownership States (there are only two)

Every reviewable container is in **one** of these states:

### 1. Object HAS one or more owners
- Owners have **inherent governance authority**
- Owners can:
  - Create access reviews
  - Act as reviewers
  - Approve or deny access
- No tenant-wide role is required

### 2. Object has NO owners
- No delegated authority exists
- Governance falls back to **directory-wide administrators**
- Only roles like:
  - Global Administrator
  - Identity Governance Administrator  
  can manage reviews

There is no third state.

---

## Ownership vs Administrative Roles (core distinction)

Ownership is **delegated, object-scoped authority**.

Administrative roles are **tenant-wide authority**.

This means:

- An object owner may review access **only for that object**
- A Global Administrator may review access **for all objects**

Ownership never grants tenant-wide power.

---

## Why Ownership Is Exam-Critical

Most SC-300 access review questions are testing whether you can distinguish:

- **Delegated authority (ownership)**  
vs  
- **Inherited authority (directory roles)**

The exam often hides this behind phrasing like:
- “Who can review access without being a Global Administrator?”
- “Who can manage access reviews for this application?”

If the object has an owner, **that owner is the answer**.

Access reviews defer to ownership first; administrative roles are used only when no owner exists.

---

## Ownership by Container Type (lock this in)

### Groups (Security / Microsoft 365)
- Owners:
  - Can create and manage access reviews
  - Can review membership
- Members:
  - Cannot review
- No owner:
  - Requires tenant-wide admin

### Enterprise Applications
- Application Owners:
  - Can create access reviews for app assignments
- No owner:
  - Requires tenant-wide admin

### Directory Roles
- **No ownership model**
- Always require tenant-wide admin authority
- Ownership is impossible here

---

## SimplifyDeep Rule (memorize this)

> **If an object has an owner, that owner can govern access for that object.  
> If it does not, governance escalates to tenant-wide administrators.**

This rule alone answers a large percentage of SC-300 access review questions.

---

## Common Exam Trap (explicit)

The exam will often give you:
- A group or application
- A user who is an owner
- A distractor who is a Global Reader or Security Reader

Correct answer:
- **The owner**, not the reader

Because ownership beats read-only directory roles.

---

## Final SimplifyDeep Summary

- Ownership is **delegated authority**
- Ownership is **object-scoped**
- Ownership enables access reviews **without admin roles**
- No owner → admin required
- Directory roles have **no ownership concept**

---

## One-Sentence Exam Anchor

**Access reviews flow from ownership first, administrative roles second.**


# Dimension 3 — Role Authority (Who Is Allowed to Create or Manage Access Reviews)

---

## SimplifyDeep Definition

**Role authority determines who may create, manage, or oversee access reviews when ownership is absent or insufficient.**

Roles do not replace ownership.  
Roles **only matter when ownership does not apply or does not exist**.

---

## The Role Authority Hierarchy for Access Reviews

Access review authority is evaluated in this order:

1. **Object Ownership** (Dimension 2)
2. **Identity Governance–specific administrative roles**
3. **Broad tenant-wide administrative roles**

Roles are a **fallback mechanism**, not the primary authority.

---

## Directory Roles That Matter for Access Reviews

Only a **small subset** of directory roles are relevant.

---

### 1. Global Administrator

**Scope:** Entire tenant  
**Authority:** Absolute

Global Administrators can:
- Create and manage any access review
- Override ownership
- Manage access reviews for:
  - Groups
  - Enterprise Applications
  - Directory roles
  - PIM role assignments

This role is always valid — but **never least privilege**.

---

### 2. Identity Governance Administrator (Most Exam-Critical)

**Scope:** Governance features only  
**Authority:** High, but scoped

Identity Governance Administrators can:
- Create and manage access reviews
- Manage lifecycle workflows
- Oversee entitlement management

They **do not** manage unrelated tenant settings.

This role exists specifically to avoid using Global Administrator.

---

### 3. Privileged Role Administrator (Narrow, Specific Authority)

**Scope:** Directory roles and PIM  
**Authority:** Role-focused

Privileged Role Administrators can:
- Manage access reviews **for directory roles**
- Manage PIM role assignment reviews

They **cannot** manage:
- Group access reviews
- Enterprise application access reviews

This role matters **only** when the reviewed object is a directory role.

---

## Roles With Limited Relevance (Now Explained)

### User Administrator — Why “Limited Relevance” Actually Means Something

User Administrator can:
- Create users
- Delete users
- Reset passwords
- Manage group membership

User Administrator **cannot**:
- Create access reviews
- Manage access review definitions
- Govern access lifecycle

So “limited relevance” means:

> **User Administrator participates in identity lifecycle, not access governance.**

They are intentionally excluded from access review authority.

## Clarification — Why User Administrator Is Said to Have “Limited Relevance” to Access Reviews

### SimplifyDeep Correction

**User Administrator has no access review authority. None.**

They cannot:
- Create access reviews
- Manage access reviews
- Approve or deny access reviews
- Act as a reviewer by virtue of their role

So they are **not relevant as an authority** in access review questions.

---

### So Why Are They Mentioned at All?

User Administrator is mentioned only because they operate on the **same identities** that access reviews later evaluate.

Their relevance is **temporal, not authoritative**.

---

### What User Administrator Actually Does (Lifecycle Plane)

User Administrator can:
- Create users
- Delete users
- Disable users
- Restore users
- Add or remove users from groups

These actions happen **before** access reviews exist.

Access reviews then answer:
> “Should this user *still* have this access?”

---

### The Key Distinction (Exam-Critical)

| Function | User Administrator | Access Review Authority |
|--------|-------------------|-------------------------|
| Identity creation | Yes | No |
| Identity cleanup | Yes | No |
| Group membership changes | Yes | No |
| Reviewing access | No | Yes (owners / governance roles) |

User Administrator **feeds the system**, but does not **govern** it.

---

### SimplifyDeep Rewording (More Accurate)

Instead of saying:
> “User Administrator has limited relevance”

The accurate statement is:
> **User Administrator has contextual relevance but zero access review authority.**

They appear in exam scenarios because:
- They explain *how access was granted*
- Not *who can review it*

---

### One-Sentence Exam Rule

**If the question asks “who can review access,” User Administrator is never the answer.**

---

### Why Microsoft Confuses This

Microsoft mixes:
- Identity lifecycle roles
- Governance roles
- Review authority

In one mental space.

SC-300 expects you to separate them.

---

### Final SimplifyDeep Anchor

**User Administrator creates access situations.  
Access reviews exist to challenge what User Administrators already did.**


---

## Roles That Never Grant Access Review Authority

These roles **never** allow creation or management of access reviews:

- Global Reader
- Security Reader
- Reports Reader
- Helpdesk Administrator
- Group Member (non-owner)

**Membership alone never grants review authority.**

## Access Reviews — Creator vs Manager vs Reviewer (SimplifyDeep)

### The Core Confusion (Why This Is Exam-Hard)

Microsoft uses the word **“access review”** to describe:
1. **The review object** (the review itself)
2. **The act of reviewing** (approving / denying access)
3. **The governance system** that creates and schedules reviews

These are **not the same thing**, but Microsoft speaks as if they are.

SC-300 expects you to separate them.

---

## Three Distinct Roles in Any Access Review

### 1. Access Review Creator / Manager (Governance Authority)

These identities can:
- Create access reviews
- Configure scope, reviewers, recurrence
- Start, stop, or modify reviews
- View review results globally

**Who can do this:**
- Global Administrator
- Identity Governance Administrator
NOT OWNERS!!

**Who cannot do this:**
- User Administrator
- Group members
- Non-owners
- Regular users
- Guests
OWNERS!!

> Creation and management are **tenant-level governance actions**.

---

### 2. Access Review Reviewer (Execution Authority)

These identities can:
- Approve or deny access **when explicitly assigned as reviewers**
- Participate in a review they are scoped into

They **cannot**:
- Create reviews
- Change review configuration
- Expand scope
- Assign other reviewers

**Who can be reviewers:**
- Group owners
- Application owners
- Assigned reviewers
- Group members
- Guest users
- The user themselves (self-review)

> Being a reviewer is **not a role** — it is a **temporary assignment inside a specific review**.

---

### 3. Self-Review (Special Case)

Self-review means:
- A user is asked to confirm whether **they still need their own access**

This is commonly used for:
- Guest users
- External collaborators
- Periodic hygiene checks

The user:
- Can approve or deny **their own access**
- Cannot affect anyone else
- Cannot change review settings

---

## Key Exam Rule (Memorize This)

**Review participation ≠ review authority**

Being able to *review* does **not** mean being able to *create or manage* reviews.

---

## Why Group Members Appear in Exam Questions

Group members:
- **Can be reviewers**
- **Cannot create or manage reviews**
- Have no standing governance authority

They appear in questions to:
- Test whether you confuse “participation” with “authority”
- Trap you into picking User Administrator or Group Member incorrectly

---

## SimplifyDeep One-Sentence Rule

**Access reviews are created by governance roles, but executed by whoever the review assigns — including ordinary users and guests.**

---

## What “Management” Means (Explicit Definition)

When Microsoft says **“manage access reviews”**, they mean:
- Create
- Configure
- Schedule
- Modify
- Delete
- Assign reviewers
- View organization-wide results

It does **not** mean:
- Clicking Approve
- Clicking Deny

---

## Final Mental Model (Very Important)

| Action | Requires Admin Role? |
|------|----------------------|
| Create access review | Yes |
| Configure access review | Yes |
| Assign reviewers | Yes |
| Approve / deny access | No (if assigned) |
| Self-review | No |

---

### Exam Trap Warning ⚠️

If the question asks:
- **“Who can review access?”** → Owners / assigned reviewers / members
- **“Who can create or manage access reviews?”** → Governance admins only

Never mix these up.


---

## Ownership vs Roles (Critical Distinction)

| Authority Type | Scope | Review Power |
|---------------|------|--------------|
| Object Owner | Single object | Yes |
| Identity Governance Admin | Governance-wide | Yes |
| Global Administrator | Tenant-wide | Yes |
| User Administrator | Identity lifecycle only | No |
| Reader roles | Read-only | No |

---

## Exam Decision Rule (Use This)

When asked **“Who can create or manage an access review?”**:

1. Does the object have an owner?
   - Yes → Owner is the answer
2. No owner → Is Identity Governance Admin an option?
   - Yes → Choose it
3. If not → Global Administrator
4. Privileged Role Administrator → Only if reviewing **directory roles**

---

## SimplifyDeep Summary

- Ownership governs first
- Governance roles govern second
- Global Administrator governs last
- User Administrator does **not** govern access reviews
- Membership never equals authority

---

## One-Sentence Exam Anchor

**Access reviews are governed by ownership first, governance roles second, and Global Administrator last — never by membership.**

---

## Dimension 4 — Scope

Scope defines **who is being reviewed**, not who can review.

Examples:
- Group members
- Guest users
- Assigned users
- Privileged role assignments

Scope does not override ownership or role authority.

---

## Access Review Authority Matrix (SimplifyDeep)

### Group Access Reviews

Who can create an access review for a group:

- Group Owner
- Global Administrator
- Identity Governance Administrator

Who cannot:

- Regular group members
- User Administrator (unless also owner)
- Security Reader

**Key Rule:**  
> Group ownership alone is sufficient to review that group.

---

### Enterprise Application Access Reviews

Who can create an access review for an application:

- Application Owner
- Global Administrator
- Identity Governance Administrator

Who cannot:

- Group Owners (unless also app owner)
- User Administrator

**Key Rule:**  
> Application reviews are controlled by application ownership, not group ownership.

---

### Directory Role and Privileged Role Access Reviews (PIM)

Who can review privileged role assignments:

- Privileged Role Administrator
- Global Administrator

Who cannot:

- Identity Governance Administrator
- Group Owner
- User Administrator

**Key Rule:**  
> Privileged roles require privileged authority to review.

Governance authority alone is insufficient.

---

### Objects With No Owner

If a group or application has no owners:

Who can review:

- Global Administrator
- Identity Governance Administrator

Who cannot:

- Anyone else

**Key Rule:**  
> No owner means only tenant-wide authority applies.

---

## SC-300 Exam Traps Addressed by This Lab

### Trap 1 — “User Administrator can do access reviews”
False in most cases.

User Administrator manages users, not entitlements.

---

### Trap 2 — “Identity Governance Administrator can review everything”
False.

They cannot review privileged role assignments.

---

### Trap 3 deleted

---

### Trap 4 — “Ownership doesn’t matter if you’re an admin”
False.

Ownership and role authority are evaluated independently.

---

# SimplifyDeep — SC-300 Access Review Reasoning Algorithm (Authoritative)


---## Core Principle

Access reviews do **not** review users.  
Access reviews review **relationships inside containers**.

You are never answering:
- “Who is the user?”

You are always answering:
- “Who is allowed to review or govern a specific relationship?”

---

## Step 1 — Identify the Review Target (Container)

Ask one question:

**What relationship is being reviewed?**

Valid access review targets:

- Group membership
- Enterprise application assignments (who can sign in to an app)
- Directory role assignments
- Privileged role assignments managed through PIM

Users themselves are **never** the review target.

---

## Step 2 — Determine Whether the Target Supports Ownership

Ownership matters **only** if the container supports owners.

| Review Target | Supports Owners |
|--------------|----------------|
| Groups | Yes |
| Enterprise Applications | Yes |
| Directory Roles | No |
| PIM Role Assignments | No |

If the object does not support ownership, ownership is irrelevant and must not be used in reasoning.

---

## Step 3 — Identify Who Can CREATE or MANAGE Access Reviews (Governance Authority)

Only the following roles can create or manage access reviews:

- Global Administrator
- Identity Governance Administrator

Explicit exclusions:

- Object owners cannot create access reviews
- User Administrator cannot create access reviews
- Group membership grants no governance authority

---

## Step 4 — Identify Who Can Be SELECTED as Reviewers (Participation Authority)

### Groups and Enterprise Applications

Eligible reviewers may include:

- Object owners
- Group or application members (including guests), **only if explicitly selected**
- Administrators, **only if explicitly selected**

Membership alone never grants review authority.  
Selection is required.

---

### Directory Roles and PIM Role Assignments (Privileged Access)

Eligible reviewers are restricted to:

- Global Administrator
- Identity Governance Administrator

There are no owners.  
Membership, guest status, or ownership concepts do not apply.

---

## Step 5 — Privileged Access Determination (Exam-Critical)

If the review target is:

- A directory role, or
- A PIM-managed role

Then:

1. The review is classified as privileged access governance
2. Only Global Administrator or Identity Governance Administrator can govern or review it

This behavior is enforced by the platform.

---

## Step 6 — Elimination Logic (Fast Exam Filter)

Eliminate any answer that assumes:

- Users are directly reviewed
- Roles have owners
- User Administrator can manage access reviews
- Membership automatically grants review authority
- Ownership applies to directory roles or PIM

---

## One-Sentence Exam Mental Model

Access reviews govern relationships inside containers:  
owners matter for groups and apps, administrators matter for roles, and users are never the object being reviewed.

---

## ConnectionDeep — System Design Rationale

- Ownership provides object-scoped accountability (groups, applications)
- Directory roles are tenant-scoped authority and cannot be delegated via ownership
- PIM-managed roles represent privileged risk and require governance-level control

This separation is intentional and directly tested on SC-300.


## Lab Outcome

After completing this lab, you should be able to:

- Determine who can create access reviews for groups, apps, and roles
- Explain why ownership matters more than membership
- Distinguish governance authority from privileged authority
- Confidently eliminate incorrect SC-300 answers

---

## Next Labs Enabled by P2

- Lab 07 — Privileged Identity Management: Assignment vs Activation
- Lab 08 — Access Reviews with PIM Integration
- Lab 09 — Guest Access Reviews and External Identities

