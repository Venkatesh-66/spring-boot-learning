# Spring Security --- Interview Notes

> **Source:** Java Brains video supplied for this study session, plus
> the watchman/building explanation provided in the request.
>
> **How to use these notes:** Start with the story, understand the
> diagrams, then practise the interview answers. The video slides
> introduce authentication, authorization, principal, authority, role,
> knowledge-based authentication, possession-based authentication and
> multi-factor authentication.

## 1. Spring Security --- the watchman story

Imagine that you own an office building. You want to protect it, so you
hire a security guard and place him at the entrance.

Whenever someone tries to enter, the guard asks two questions:

1.  **Who are you?**
2.  **What do you want to do?**

Spring Security works in a similar way. It helps protect a web
application by checking incoming requests.

-   **Who is making this request?** This is authentication.
-   **Is this person allowed to do this?** This is authorization.

``` text
             USER / CLIENT
                   |
                   | HTTP request
                   v
        +-----------------------+
        |   SPRING SECURITY     |
        |    Security guard     |
        |                       |
        |  1. Who are you?      |
        |     Authentication    |
        |                       |
        |  2. What can you do?  |
        |     Authorization     |
        +-----------------------+
                   |
          Allowed request?
             /         \
           YES          NO
            |            |
            v            v
      +-----------+  +-------------+
      | Controller|  | Deny access |
      | / API     |  | 401 or 403* |
      +-----------+  +-------------+
```

*Typical meaning: `401 Unauthorized` means authentication is missing or
invalid; `403 Forbidden` means the user is authenticated but does not
have permission. Exact behaviour depends on the application's security
configuration.*

### What can Spring Security do?

Spring Security is a framework for **application-level security**. You
can configure it to:

-   provide login and logout functionality;
-   allow some URLs to be public;
-   require a logged-in user for selected URLs;
-   restrict a URL or operation to users with a particular role or
    authority.

Example access rules:

``` text
GET  /home             -> Public
GET  /profile          -> Logged-in users
POST /admin/users      -> Users with ADMIN authority
```

The exact rules are defined by the application developer.

**Simple English:** Spring Security stands in front of the application
and checks the identity of the user and the permissions of that user
before allowing access.

**Tamil meaning:** - Authentication --- **நீங்கள் யார் என்பதைச் சரிபார்த்தல்** -
Authorization --- **உங்களுக்கு இந்தச் செயலைச் செய்ய அனுமதி உள்ளதா எனச்
சரிபார்த்தல்** - Application security --- **நமது application-ஐப்
பாதுகாப்பது**

## 2. Authentication vs Authorization

These two words are very important for interviews. Do not mix them up.

  -----------------------------------------------------------------------
  Authentication                      Authorization
  ----------------------------------- -----------------------------------
  Checks who the user is.             Checks what the user is allowed to
                                      do.

  Identity verification.              Permission checking.

  Usually happens before              Happens after the user is
  authorization.                      identified.

  Example: checking username and      Example: checking whether the user
  password.                           has ADMIN permission.
  -----------------------------------------------------------------------

### Easy example

You enter a bank's online banking application.

1.  You enter your username and password. The application verifies your
    identity. **Authentication.**
2.  You try to open the admin page. The application checks whether your
    account has admin permission. **Authorization.**

``` text
Login with username + password
              |
              v
       AUTHENTICATION
       "Who are you?"
              |
        Identity valid?
              |
              v
       AUTHORIZATION
       "Can you do this?"
              |
       Permission granted?
          /          \
        YES           NO
         |             |
    Allow action   Deny action
```

**Interview answer:**

Authentication is the process of verifying the identity of a user.
Authorization is the process of checking whether that authenticated user
has permission to access a resource or perform an action.

**Tamil meaning:** Authentication என்பது பயனர் யார் என்பதை உறுதிப்படுத்துவது.
Authorization என்பது அந்தப் பயனருக்கு ஒரு resource-ஐ அணுக அல்லது ஒரு செயலைச்
செய்ய அனுமதி உள்ளதா என்பதைச் சரிபார்ப்பது.

## 3. Principal

A **Principal** represents the identity of the user or system that is
making a request.

For example, after Venkat logs in, the application knows that the
current user is Venkat. That identity is represented as the principal.

``` text
User logs in
     |
     v
Identity is verified
     |
     v
Principal = current user (Venkat)
```

**Simple English:** Principal means the user or identity currently using
the application.

**Tamil meaning:** Principal என்பது தற்போது application-ஐப் பயன்படுத்தும்
பயனரின் அடையாளம்.

## 4. Authority

An **Authority** is a permission or privilege granted to a user.

Examples:

-   `READ_REPORT`
-   `WRITE_REPORT`
-   `DELETE_USER`
-   `ROLE_ADMIN`

A user may have one or more authorities. Spring Security can check these
authorities before allowing an operation.

**Simple English:** Authority tells the application which actions a user
is permitted to perform.

**Tamil meaning:** Authority என்பது ஒரு பயனருக்கு வழங்கப்பட்ட அனுமதி அல்லது
உரிமை.

## 5. Role

A **Role** is a group or category used to represent a user's level of
access.

Examples:

-   `USER`
-   `ADMIN`
-   `MANAGER`

A role commonly groups permissions. For example, an ADMIN role may be
given permission to create users, view reports and manage accounts.

``` text
                 ADMIN role
                     |
          +----------+----------+
          |          |          |
       Create      View       Manage
        user      reports     accounts
```

### Role vs Authority

-   **Role:** A named access category, such as `ADMIN`.
-   **Authority:** A specific granted permission, such as `DELETE_USER`.

In Spring Security, roles are commonly represented as authorities with
the `ROLE_` prefix. For example, `hasRole("ADMIN")` normally checks for
`ROLE_ADMIN`, while `hasAuthority("DELETE_USER")` checks that exact
authority string.

**Tamil meaning:** - Role --- **பயனரின் அணுகல் நிலை / வகை** - Authority
--- **குறிப்பிட்ட செயலைச் செய்வதற்கான அனுமதி**

## 6. Authentication methods shown in the video

The video introduces different ways to verify a user's identity.

### 6.1 Knowledge-based authentication

The user proves identity using something they **know**.

Examples: - Password - PIN - Security answer

``` text
Application: What is your password?
User:        Enters password
                   |
                   v
          Verify stored credentials
```

**Advantage:** Easy to implement and use.

**Limitation:** It is not fully safe by itself. A password can be
guessed, reused, phished or exposed.

**Tamil meaning:** பயனருக்குத் தெரிந்த ரகசியத் தகவலை வைத்து அடையாளத்தைச்
சரிபார்ப்பது. உதாரணம்: கடவுச்சொல் அல்லது PIN.

### 6.2 Possession-based authentication

The user proves identity using something they **have**.

Examples: - Phone receiving an OTP by SMS - Authenticator device or
app - Security token

``` text
User requests login
       |
       v
OTP sent to registered phone
       |
       v
User enters OTP
       |
       v
Application verifies OTP
```

**Tamil meaning:** பயனரிடம் இருக்கும் ஒரு சாதனம் அல்லது பொருளைப் பயன்படுத்தி
அடையாளத்தைச் சரிபார்ப்பது. உதாரணம்: பதிவு செய்யப்பட்ட மொபைலுக்கு வரும் OTP.

### 6.3 Multi-factor authentication (MFA)

MFA uses two or more different types of authentication factors to verify
identity.

For example: 1. Something you know --- password. 2. Something you have
--- a registered phone or authenticator.

``` text
          Password
       (something you know)
                |
                v
          +-----------+
          |    MFA    |
          +-----------+
                ^
                |
          OTP / app code
       (something you have)
                |
                v
        Identity verified
```

**Why use MFA?** If someone learns your password, they may still be
unable to log in without the second factor.

**Tamil meaning:** இரண்டு அல்லது அதற்கு மேற்பட்ட வெவ்வேறு வகையான பாதுகாப்புச்
சரிபார்ப்புகளைப் பயன்படுத்துவது. உதாரணம்: Password + OTP.

## 7. Authorization --- checking what a user can do

After a user is identified, the application checks which operations that
user can perform.

Imagine a shop employee system:

  Operation                  Employee   Manager   Admin
  ------------------------ ---------- --------- -------
  View own details                Yes       Yes     Yes
  View department report           No       Yes     Yes
  Create user account              No        No     Yes

The table represents an access policy. The application checks the
current user's permissions before allowing each operation.

``` text
                 Current user
                      |
                      v
              Check permission
                      |
          +-----------+-----------+
          |           |           |
       View own    Department   Create user
       details       report       account
          |           |           |
       Allowed?    Allowed?     Allowed?
```

**Simple English:** Authorization decides which actions a user can
perform after their identity is known.

**Tamil meaning:** பயனர் யார் என்று தெரிந்த பிறகு, அவர் எந்தெந்த செயல்களைச்
செய்யலாம் என்பதை முடிவு செய்வதே Authorization.

## 8. Full request flow --- interview understanding

``` text
Browser / Mobile App
         |
         | HTTP request
         v
Spring Security Filter Chain
         |
         v
Authentication check
         |
         +---- Not authenticated ----> Login / reject
         |
         v
Authenticated user (Principal)
         |
         v
Authorization check
         |
         +---- Permission missing ----> Access denied
         |
         v
Controller
         |
         v
Service
         |
         v
Response to client
```

Spring Security commonly uses a **filter chain** to inspect and process
requests before they reach the application's controllers. The configured
filters can handle authentication and other security checks.

## 9. Important interview questions and answers

### Q1. What is Spring Security?

Spring Security is a framework used to secure Java applications. It
provides authentication and authorization features. We can use it to
protect URLs and application resources based on user identity and
permissions.

**Tamil meaning:** Java application-ஐப் பாதுகாக்க Spring Security
பயன்படுகிறது. இது பயனரின் அடையாளத்தையும் அவருக்கான அனுமதிகளையும் சரிபார்க்க
உதவுகிறது.

### Q2. What is the difference between authentication and authorization?

Authentication verifies who the user is. Authorization checks what the
authenticated user is allowed to do.

**Tamil meaning:** Authentication என்பது பயனர் யார் என்பதைச் சரிபார்ப்பது.
Authorization என்பது அவருக்கு என்ன செய்ய அனுமதி உள்ளது என்பதைச் சரிபார்ப்பது.

### Q3. What is a Principal?

A Principal represents the identity of the user or system making the
request.

**Tamil meaning:** Request அனுப்பும் பயனர் அல்லது system-இன் அடையாளத்தைக்
குறிக்கும்.

### Q4. What is an Authority?

An Authority is a permission granted to a user, such as `READ_REPORT` or
`DELETE_USER`.

**Tamil meaning:** பயனருக்கு வழங்கப்பட்ட குறிப்பிட்ட அனுமதி.

### Q5. What is a Role?

A Role is a category of access, such as `USER`, `MANAGER` or `ADMIN`. A
role is commonly used to group permissions.

**Tamil meaning:** பயனரின் அணுகல் நிலை அல்லது வகை.

### Q6. What is MFA?

Multi-factor authentication verifies a user's identity using two or more
different types of authentication factors, such as a password and an
authenticator code.

**Tamil meaning:** வெவ்வேறு வகையான இரண்டு அல்லது அதற்கு மேற்பட்ட சரிபார்ப்புகளைப்
பயன்படுத்துவது.

### Q7. Can we make some URLs public and protect other URLs?

Yes. Spring Security lets us configure URL access rules. For example, a
home page can be public, a profile page can require login, and an admin
page can require an ADMIN role or a specific authority.

**Tamil meaning:** சில URL-களை அனைவரும் அணுகும்படி வைக்கலாம். மற்ற URL-களுக்கு
login அல்லது குறிப்பிட்ட role/authority தேவைப்படுமாறு அமைக்கலாம்.

## 10. Quick revision

  Term                Remember it as
  ------------------- -------------------------------
  Spring Security     Application security guard
  Authentication      Who are you?
  Authorization       Are you allowed to do this?
  Principal           Current user's identity
  Authority           Specific permission
  Role                Access category
  Knowledge factor    Something you know
  Possession factor   Something you have
  MFA                 Two or more different factors

### One-line memory trick

**Authentication = Identity. Authorization = Permission.**

First identify the person; then check what that person is allowed to do.
