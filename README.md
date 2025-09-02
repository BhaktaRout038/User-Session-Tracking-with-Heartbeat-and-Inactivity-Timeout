# User-Session-Tracking-with-Heartbeat-and-Inactivity-Timeout
This is a classic and important challenge in web development. Relying on a user to click a "logout" button is unreliable. A professional procedure handles all scenarios, including abrupt departures like closing a tab or browser.

The industry-standard solution is not to detect the *exact moment* a user leaves, but to track their **activity**. If a user is inactive for a certain period, they are considered to have left. This is often called a "session timeout" or "inactivity timeout" model.

Here is a comprehensive, professional procedure to track how long a user stays logged in.

### Core Concept: The "Heartbeat" Approach

We will implement a system where the user's browser (the client) periodically sends a small signal—a "heartbeat"—to your server to say, "I'm still here and active\!" The server records the time of the last heartbeat. If the server doesn't receive a heartbeat for a predefined duration (e.g., 15 minutes), it considers the session abandoned and marks the user as logged out.

-----

### Professional Procedure: Step-by-Step Implementation

#### Step 1: Database Schema Setup

You need a dedicated table to log user sessions. Let's call it `UserSessions`. This table will store the history of every login.

**Table: `UserSessions`**
| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `id` | `BIGINT` (Primary Key) | Unique identifier for the session record. |
| `user_id` | `INT` / `UUID` (Foreign Key) | References the `id` in your `Users` table. |
| `login_time` | `DATETIME` / `TIMESTAMP` | The exact timestamp when the user logged in. |
| `last_activity_time` | `DATETIME` / `TIMESTAMP` | The timestamp of the user's last known activity. Updated by the heartbeat. |
| `logout_time` | `DATETIME` / `TIMESTAMP` | The timestamp when the user logged out. `NULL` if the session is active. |
| `status` | `VARCHAR` / `ENUM` | Session status. E.g., ('active', 'logged\_out', 'timed\_out'). |
| `ip_address` | `VARCHAR` | The IP address from which the user logged in. |
| `user_agent` | `TEXT` | The browser/device information of the user. |

#### Step 2: On User Login (Backend Logic)

When a user successfully authenticates with their credentials:

1.  **Create a New Session Record:** Insert a new row into the `UserSessions` table.
2.  **Populate Initial Data:**
      * Set `user_id` to the logged-in user's ID.
      * Set both `login_time` and `last_activity_time` to the current server timestamp (`NOW()`).
      * Set `status` to `'active'`.
      * `logout_time` should be `NULL`.
      * Record the `ip_address` and `user_agent` from the request.
3.  **Generate a Session Token:** Create a secure session token (like a JWT - JSON Web Token) and send it back to the client. This token will be used to authenticate subsequent requests, including our heartbeats.

#### Step 3: Tracking User Activity (Frontend + Backend)

This is the core of the solution.

**A. Frontend (Client-Side JavaScript)**

The goal is to send a "heartbeat" request to the server whenever the user shows signs of activity, but without overwhelming the server.

1.  **Define Activity Events:** Listen for user interactions that signify they are active. Common events include:

      * `mousemove`
      * `keydown`
      * `scroll`
      * `click`

2.  **Implement Throttling:** You don't want to send an API request every time the user moves their mouse. A "throttle" function ensures that your heartbeat function is called at most once every few minutes.

3.  **Create the Heartbeat Function:**

      * This function makes an API call to a dedicated backend endpoint (e.g., `/api/session/heartbeat`).
      * It should be authenticated, sending the session token (JWT) in the headers.

**Example JavaScript Code:**

```javascript
// --- Configuration ---
const HEARTBEAT_INTERVAL_MS = 5 * 60 * 1000; // 5 minutes

// --- Throttle Function ---
// This function ensures the passed function is not called more than once per specified delay
function throttle(func, delay) {
    let timeoutId = null;
    let lastArgs = null;
    let lastThis = null;

    return function(...args) {
        lastArgs = args;
        lastThis = this;
        if (timeoutId === null) {
            timeoutId = setTimeout(() => {
                func.apply(lastThis, lastArgs);
                timeoutId = null;
            }, delay);
        }
    };
}

// --- Heartbeat API Call ---
async function sendHeartbeat() {
    try {
        // Assume 'your_auth_token' is retrieved from localStorage or cookies
        const token = localStorage.getItem('authToken');
        if (!token) return;

        await fetch('/api/session/heartbeat', {
            method: 'POST',
            headers: {
                'Authorization': `Bearer ${token}`,
                'Content-Type': 'application/json'
            },
        });
        console.log('Heartbeat sent at', new Date());
    } catch (error) {
        console.error('Failed to send heartbeat:', error);
    }
}

// --- Attach Throttled Heartbeat to Events ---
const throttledHeartbeat = throttle(sendHeartbeat, HEARTBEAT_INTERVAL_MS);

// Attach to user activity events
window.addEventListener('mousemove', throttledHeartbeat);
window.addEventListener('keydown', throttledHeartbeat);
window.addEventListener('scroll', throttledHeartbeat);
window.addEventListener('click', throttledHeartbeat);

// Also, send a heartbeat on page load
document.addEventListener('DOMContentLoaded', sendHeartbeat);
```

**B. Backend (API Endpoint)**

Create a secure endpoint that receives the heartbeat.

**Endpoint: `POST /api/session/heartbeat`**

1.  **Authenticate Request:** Verify the session token (JWT).
2.  **Identify Active Session:** From the token, get the `user_id` and find the current active session in the `UserSessions` table (where `user_id` matches and `status` is `'active'`).
3.  **Update Timestamp:** Update the `last_activity_time` for that session record to the current server timestamp (`NOW()`).

#### Step 4: Handling a Clean Logout

When the user clicks the "Logout" button:

1.  **Frontend:** The client makes an API call to a `/api/logout` endpoint.
2.  **Backend:**
      * Authenticate the request.
      * Find the user's active session in the `UserSessions` table.
      * Set the `logout_time` to the current server timestamp.
      * Set the `status` to `'logged_out'`.
      * Invalidate the session token.

#### Step 5: Handling Unclean Logouts (The "Janitor" Process)

This is the crucial step that handles users who close their browser or lose power. A background process must run periodically to clean up abandoned sessions.

1.  **Create a Scheduled Task (Cron Job):**

      * This is a script that runs on your server at a regular interval (e.g., every 5-10 minutes).
      * Almost all backend frameworks and server environments have a way to schedule tasks (e.g., `node-cron` for Node.js, Celery for Python/Django, Quartz for Java).

2.  **Logic for the Scheduled Task:**

      * Define an `INACTIVITY_THRESHOLD`. A common value is 15-30 minutes. This should be longer than your frontend heartbeat interval.
      * The script will query the `UserSessions` table for all records where:
          * `status = 'active'`
          * `last_activity_time` is older than the `INACTIVITY_THRESHOLD`.
          * In SQL: `SELECT * FROM UserSessions WHERE status = 'active' AND last_activity_time < (NOW() - INTERVAL '15 MINUTE');`
      * For each session found, the script updates the record:
          * Set `status` to `'timed_out'`.
          * Set `logout_time` to the value in `last_activity_time` (this is the most accurate representation of when they left).

-----

### Calculating User Login Duration

With this system in place, calculating the time a user was logged in is simple and accurate.

**For a single session:**
The duration is `logout_time - login_time`.

**For total time spent by a user:**
You can run a query to sum the durations across all their completed sessions.

**Example SQL Query:**

```sql
SELECT
    user_id,
    SUM(
        -- Calculate the difference in seconds for each session
        EXTRACT(EPOCH FROM (logout_time - login_time))
    ) AS total_duration_seconds
FROM
    UserSessions
WHERE
    user_id = :some_user_id AND status IN ('logged_out', 'timed_out')
GROUP BY
    user_id;
```


# Implementation In ASP.NET Core web application

Measure **how long a user stays logged in** to your ASP.NET Core web application, using **ADO.NET with stored procedures/functions**, without ASP.NET Identity.

The problem is:

* You already save **login timestamp**.
* If the user **clicks Logout**, you can store logout time and compute session duration easily.
* But if the user **closes the browser/tab, loses internet, or system shuts down**, no logout event is sent to the server, so we need another strategy.

---

## ✅ Step-by-Step Solution

### 1. Database Design (SQL Server Example)

```sql
CREATE TABLE UserSessions (
    SessionId UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    UserId INT NOT NULL,
    LoginTime DATETIME NOT NULL,
    LastActiveTime DATETIME NOT NULL,
    LogoutTime DATETIME NULL
);
```

* `LoginTime` → When user logged in.
* `LastActiveTime` → Last time user made a request (heartbeat/update).
* `LogoutTime` → Explicit logout (NULL if user just closed browser).

---

### 2. On Login (Insert Session)

```sql
CREATE PROCEDURE usp_InsertUserSession
    @UserId INT
AS
BEGIN
    INSERT INTO UserSessions (UserId, LoginTime, LastActiveTime)
    VALUES (@UserId, GETDATE(), GETDATE());
END
```

Call this when user logs in. Return `SessionId` and store it in user’s session/cookie.

---

### 3. Heartbeat / Update Last Active

Every request (or via **JavaScript heartbeat ping every 2–5 minutes**) update `LastActiveTime`:

```sql
CREATE PROCEDURE usp_UpdateSessionActivity
    @SessionId UNIQUEIDENTIFIER
AS
BEGIN
    UPDATE UserSessions
    SET LastActiveTime = GETDATE()
    WHERE SessionId = @SessionId;
END
```

ASP.NET Core Middleware or Ajax can call this.

---

### 4. On Logout (Explicit Logout)

```sql
CREATE PROCEDURE usp_UpdateUserLogout
    @SessionId UNIQUEIDENTIFIER
AS
BEGIN
    UPDATE UserSessions
    SET LogoutTime = GETDATE()
    WHERE SessionId = @SessionId;
END
```

---

### 5. Handling Browser Close / Crash

If the user **closes browser** or **system shuts down**:

* No `LogoutTime` is stored.
* But you have the last `LastActiveTime`.
* You can consider a session expired after e.g. **15 minutes of inactivity**.

👉 When calculating duration:

```sql
SELECT 
    UserId,
    DATEDIFF(SECOND, LoginTime, 
        ISNULL(LogoutTime, LastActiveTime)) AS DurationSeconds
FROM UserSessions;
```

If `LogoutTime` is null, use `LastActiveTime`.

---

### 6. ASP.NET Core Implementation (ADO.NET Example)

**Login Action (C#)**

```csharp
using (SqlConnection conn = new SqlConnection(connectionString))
{
    SqlCommand cmd = new SqlCommand("usp_InsertUserSession", conn);
    cmd.CommandType = CommandType.StoredProcedure;
    cmd.Parameters.AddWithValue("@UserId", userId);

    conn.Open();
    cmd.ExecuteNonQuery();
}
```

**Update Heartbeat**

```csharp
using (SqlConnection conn = new SqlConnection(connectionString))
{
    SqlCommand cmd = new SqlCommand("usp_UpdateSessionActivity", conn);
    cmd.CommandType = CommandType.StoredProcedure;
    cmd.Parameters.AddWithValue("@SessionId", sessionId);

    conn.Open();
    cmd.ExecuteNonQuery();
}
```

**Logout**

```csharp
using (SqlConnection conn = new SqlConnection(connectionString))
{
    SqlCommand cmd = new SqlCommand("usp_UpdateUserLogout", conn);
    cmd.CommandType = CommandType.StoredProcedure;
    cmd.Parameters.AddWithValue("@SessionId", sessionId);

    conn.Open();
    cmd.ExecuteNonQuery();
}
```

---

### 7. Frontend (Browser Close Detection)

Add a **heartbeat** in JavaScript:

```javascript
setInterval(() => {
    fetch('/User/UpdateHeartbeat', { method: 'POST' });
}, 120000); // every 2 minutes
```

Also, try to capture browser close:

```javascript
window.addEventListener("beforeunload", function () {
    navigator.sendBeacon("/User/Logout", {});
});
```

---

### ✅ Final Logic

* On **Login** → insert session (LoginTime).
* On **Request / Ping** → update LastActiveTime.
* On **Logout** → set LogoutTime.
* On **Browser Close/Crash** → no logout, but session auto-expired after inactivity timeout.
* To calculate duration → `DATEDIFF(LoginTime, COALESCE(LogoutTime, LastActiveTime))`.

---




