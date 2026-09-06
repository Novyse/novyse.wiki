# Permissions Architecture (RBAC)

Novyse uses a **Role-Based Access Control (RBAC)** system powered by **Bitwise BigInt Flags** and **Hierarchical Power Levels**. This document outlines how permissions are designed, stored in the database, enforced in the API via middleware, and structured across default roles.

---

## 1. Storage & Verification Engine (Bitwise BigInt)

To ensure high performance, scalar query capability, and unlimited scalability without being constrained by the standard 64-bit integer limit, permissions are stored as numeric bitmasks converted to strings.

### Operations

```typescript
// 1. Bit Definition
const READ_MESSAGE = 1n << 0n; // 1n ("1")
const SEND_MESSAGE = 1n << 1n; // 2n ("2")
const MANAGE_CHAT = 1n << 21n; // 2097152n ("2097152")

// 2. Granting & Saving Permissions (Bitwise OR)
const grantedPermissions = READ_MESSAGE | SEND_MESSAGE | MANAGE_CHAT;
db.save(grantedPermissions.toString()); // Stores string in DB (e.g. "2097155")

// 3. Verifying Permissions (Bitwise AND)
const dbPermissions = BigInt(userRole.permissions);
const hasPermission = (dbPermissions & MANAGE_CHAT) === MANAGE_CHAT;
```

---

## 2. Power Level & Hierarchy Rules

Each role carries a numerical `level` attribute (e.g., `Owner = 1000`, `Admin = 500`, `User = 10`).

Actions in Novyse fall into two distinct categories depending on how power levels are evaluated:

### A. Non-Destructive / Real-Time & Moderation Actions

Actions such as server-muting vocal, deleting messages, deafening, disabling video, moving members in voice channels, pinning messages, or assigning roles validate capability boundaries and non-strict hierarchy:

1. **Moderation Actions (`DELETE_MESSAGE`, `MUTE_MEMBER_VOCAL`, `DEAFEN_MEMBER_VOCAL`, `DISABLE_VIDEO_VOCAL`, `MOVE_MEMBER_VOCAL`)**:
   - Requires a non-strict hierarchy check: `Actor.level >= TargetUser.level`.
   - An actor can delete messages or moderate voice channels for members with equal or lower levels (e.g., an Owner or Admin can delete messages sent by equal or lower level members).
2. **Assigning / Removing Roles (`ASSIGN_ROLE`) & Role Management (`MANAGE_ROLE`)**:
   - An actor can only assign, remove, create, or edit a role whose `level` is **less than or equal to** (`<=`) their own role's `level`.
   - An actor cannot grant a role with a higher `level` than their own (`TargetRole.level <= Actor.level`).

### B. Destructive / Permanent Moderation Actions

Actions that alter or terminate a member's chat membership (`KICK_MEMBER`, `BAN_MEMBER`, `MUTE_MEMBER` text-mute) **STRICTLY REQUIRE** the target to have a lower power level:

$$\text{Action Allowed} \iff \text{Actor.level} > \text{TargetUser.level}$$

> An Admin (`level = 500`) can **never** kick, ban, or text-mute an Owner (`level = 1000`).

---

## 3. Middleware Enforcement (API Layer)

Permissions and power levels are validated in backend REST endpoints and WebSocket handlers using API middleware.

### Execution Flow

1. **Extract Context**: Middleware retrieves `userID`, `chatID`, `targetUserID`, and `targetRoleID` (if applicable).
2. **Fetch Active Role**: Resolves the user's active role for the chat. If the user holds multiple roles in the chat, effective permissions are combined via bitwise OR (`|`), and effective power level is evaluated as `max(Role.level)`.
3. **Bitwise Permission Check**: Checks if the required permission bit is set (`(effectivePermissions & REQUIRED_BIT) === REQUIRED_BIT`).
4. **Validation Check**:
   - **For Destructive Actions (`KICK_MEMBER`, `BAN_MEMBER`, `MUTE_MEMBER`)**: Verifies `actorEffectiveLevel > targetUserEffectiveLevel`.
   - **For Moderation Actions (`DELETE_MESSAGE`, `MUTE_MEMBER_VOCAL`, `DEAFEN_MEMBER_VOCAL`, `DISABLE_VIDEO_VOCAL`, `MOVE_MEMBER_VOCAL`)**: Verifies `actorEffectiveLevel >= targetUserEffectiveLevel`.
   - **For Role Assignment (`ASSIGN_ROLE`, `MANAGE_ROLE`)**: Verifies `targetRoleToAssign.level <= actorEffectiveLevel`.
5. **Direct Messages (DM) Lock**: In DM chats (`type === 'DM'`), role modification, kicking, banning, and mute endpoints are hard-blocked at the middleware level. Both participants permanently hold `Owner` status.

---

### Power Level Influence Legend

|   Symbol / Value   | Type                      | Description & Enforced Rule                                                                                                                               |
| :----------------: | :------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------- |
|         ❌         | **Independent**           | Permission not influenced by power level. Executable as long as the permission bit is granted.                                                            |
|    ✅ `Cap <=`     | **Role Cap Check**        | Validates that the target role `level` (being created, modified, or assigned) is `<=` the actor's role `level` (`TargetRole.level <= Actor.level`).       |
| ✅ `Non-Strict >=` | **Moderation Check**      | Action can be executed on a target user if the actor's `level` is greater than or equal to the target's `level` (`Actor.level >= TargetUser.level`).      |
|   ✅ `Strict >`    | **Target User Hierarchy** | Action can be executed on a target user **only if** the actor's `level` is strictly greater than the target's `level` (`Actor.level > TargetUser.level`). |

---

## 4. Complete Permissions Registry

Permissions are logically grouped by domain (Text Interaction, Voice Operations, Moderation & Safety, Administrative Management) and ordered strictly by bit position:

| Bit Position | Bit Value   | Permission Name        | Description                                          | Influenced by Power Level |
| :----------- | :---------- | :--------------------- | :--------------------------------------------------- | :-----------------------: |
| `0`          | `1n << 0n`  | `READ_MESSAGE`         | Can read messages in the chat                        |            ❌             |
| `1`          | `1n << 1n`  | `SEND_MESSAGE`         | Can send messages in the chat                        |            ❌             |
| `2`          | `1n << 2n`  | `ATTACH_FILE_MESSAGE`  | Can upload and attach files to messages              |            ❌             |
| `3`          | `1n << 3n`  | `ADD_REACTION_MESSAGE` | Can add reactions to messages                        |            ❌             |
| `4`          | `1n << 4n`  | `PIN_MESSAGE`          | Can pin or unpin messages in the chat                |            ❌             |
| `5`          | `1n << 5n`  | `CONNECT_VOCAL`        | Can join voice/audio channels                        |            ❌             |
| `6`          | `1n << 6n`  | `SPEAK_VOCAL`          | Can speak in voice channels                          |            ❌             |
| `7`          | `1n << 7n`  | `VIDEO_VOCAL`          | Can stream video in voice channels                   |            ❌             |
| `8`          | `1n << 8n`  | `SCREENSHARE_VOCAL`    | Can share screen in voice channels                   |            ❌             |
| `9`          | `1n << 9n`  | `WATCHTOGETHER_VOCAL`  | Can start, control or seek Watch Together videos     |            ❌             |
| `10`         | `1n << 10n` | `MUTE_MEMBER_VOCAL`    | Can server-mute members in voice channels            |    ✅ `Non-Strict >=`     |
| `11`         | `1n << 11n` | `DEAFEN_MEMBER_VOCAL`  | Can server-deafen members in voice channels          |    ✅ `Non-Strict >=`     |
| `12`         | `1n << 12n` | `DISABLE_VIDEO_VOCAL`  | Can disable video streams of other members           |    ✅ `Non-Strict >=`     |
| `13`         | `1n << 13n` | `MOVE_MEMBER_VOCAL`    | Can move members between voice channels              |    ✅ `Non-Strict >=`     |
| `14`         | `1n << 14n` | `DELETE_MESSAGE`       | Can delete messages sent by other members            |    ✅ `Non-Strict >=`     |
| `15`         | `1n << 15n` | `MUTE_MEMBER`          | Can text-mute members in the chat                    |       ✅ `Strict >`       |
| `16`         | `1n << 16n` | `KICK_MEMBER`          | Can kick members from the chat                       |       ✅ `Strict >`       |
| `17`         | `1n << 17n` | `BAN_MEMBER`           | Can ban members from the chat                        |       ✅ `Strict >`       |
| `18`         | `1n << 18n` | `VIEW_CHAT_LOG`        | Can view chat audit logs and history                 |            ❌             |
| `19`         | `1n << 19n` | `MANAGE_INVITE`        | Can create, manage, or delete invite links           |            ❌             |
| `20`         | `1n << 20n` | `MANAGE_SUB`           | Can create, edit, or delete subs within the chat     |            ❌             |
| `21`         | `1n << 21n` | `ASSIGN_ROLE`          | Can assign or remove roles to/from members           |        ✅ `Cap <=`        |
| `22`         | `1n << 22n` | `MANAGE_ROLE`          | Can create, edit, or delete custom roles             |        ✅ `Cap <=`        |
| `23`         | `1n << 23n` | `MANAGE_CHAT`          | Can edit chat settings, name, avatar, or delete chat |            ❌             |

---

## 5. Default Roles & Configuration

Members in a chat can be assigned **multiple roles simultaneously**.

### Multi-Role Resolution Strategy

When a user possesses multiple roles within a single chat:

1. **Effective Permissions (Bitwise OR Aggregation)**: The user receives the union of all permissions granted across all assigned roles:
   $$\text{EffectivePermissions} = \text{Role}_1.\text{permissions} \mid \text{Role}_2.\text{permissions} \mid \dots \mid \text{Role}_n.\text{permissions}$$
2. **Effective Power Level (Highest Level Evaluation)**: The user's active `level` for hierarchy checks is determined by taking the **maximum level** among all their assigned roles:
   $$\text{EffectiveLevel} = \max(\text{Role}_1.\text{level}, \text{Role}_2.\text{level}, \dots, \text{Role}_n.\text{level})$$

3. **Sub Overrides (Per-Role Calculation)**:
   In specific subs, permission overrides (Allow / Deny bitmasks) are calculated **independently per role** before merging, preventing conflicts across multiple assigned roles.
   For each role $i$ held by the user:
   $$\text{RoleEffective}_i = (\text{Role}_i.\text{permissions} \ \& \ \sim\text{SubDeny}_i) \mid \text{SubAllow}_i$$
   The user's final sub permissions are computed by combining all per-role effective results via bitwise OR:
   $$\text{SubEffectivePermissions} = \text{RoleEffective}_1 \mid \text{RoleEffective}_2 \mid \dots \mid \text{RoleEffective}_n$$
   _This ensures a `DENY` set on a base "User" role does not override permissions granted by a higher "Admin" role, allowing staff members to bypass sub restrictions naturally without extra configurations._

- **Chat Creator**: Automatically assigned `Owner`.
- **Joined Member**: Automatically assigned `User`.
- **Direct Messages (DM)**: Both participants automatically receive `Owner` status. Role modification, kick, ban, and mute endpoints are disabled for DM chats.

### Role Definitions

#### 1. Owner

- **Level**: `1000`
- **Permissions**: All permissions enabled (`(1n << 24n) - 1n` = `16777215n`)
- **Default Raw Permission String**: `"16777215"`

#### 2. Admin

- **Level**: `500`
- **Permissions**: Text, voice, moderation, delete message, pin message, invite, audit logs, sub management (`MANAGE_SUB`), and role assignment (`ASSIGN_ROLE`). Excludes `MANAGE_ROLE` (creating/editing roles) and `MANAGE_CHAT`.
- **Bits Included**: Bits `0` through `21` (`4194303n`)
- **Default Raw Permission String**: `"4194303"`

#### 3. User

- **Level**: `10`
- **Permissions**: Basic interaction (`READ_MESSAGE`, `SEND_MESSAGE`, `ATTACH_FILE_MESSAGE`, `ADD_REACTION_MESSAGE`, `CONNECT_VOCAL`, `SPEAK_VOCAL`, `VIDEO_VOCAL`, `SCREENSHARE_VOCAL`, `WATCHTOGETHER_VOCAL`).
- **Bits Included**: Bits `0` through `3` and `5` through `9` (`1007n`)
- **Default Raw Permission String**: `"1007"`
