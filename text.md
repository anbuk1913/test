## 1. Group Posts (Detail, Rich Attachments & Edit)

*(Also extend existing `GET` & `POST /api/v1/groups/:groupId/posts` to accept/return `attachments`, `links`, `scheduledAt`, `reactionCounts`, `myReaction`, `totalReactions`, and exclude `rejected`/`cancelled`/`failed`/unapproved `scheduled` posts from the default feed.)*

### 1.1 Get Post Detail
- **Endpoint:** `GET /api/v1/groups/:groupId/posts/:postId`
- **Permissions:** Active approved group member
- **Payload:** None
- **Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "id": "post_1",
    "groupId": "grp_123",
    "authorId": "usr_1",
    "authorName": "Asha Nair",
    "authorAvatarUrl": "https://.../avatar.jpg",
    "title": "Weekly Study Notes",
    "body": "Here are the updated materials.",
    "linkedContentId": null,
    "attachments": [
      {
        "id": "media_1",
        "type": "image",
        "title": "agenda.jpg",
        "url": "https://.../uploads/agenda.jpg",
        "fileName": "agenda.jpg",
        "mimeType": "image/jpeg",
        "fileSize": 248120
      }
    ],
    "links": [{ "title": "Reference Portal", "url": "https://example.org/notes" }],
    "isPinned": false,
    "status": "published",
    "scheduledAt": null,
    "commentCount": 3,
    "reactionCounts": { "like": 5, "love": 2 },
    "myReaction": "like",
    "totalReactions": 7,
    "createdAt": "2026-12-17T08:00:00.000Z",
    "updatedAt": "2026-12-17T08:05:00.000Z"
  }
}
```

### 1.2 Edit Group Post
- **Endpoint:** `PATCH /api/v1/groups/:groupId/posts/:postId`
- **Permissions:** Post author, Owner, or Admin/Content Admin with `moderate_posts` or `manage_content`
- **Payload:**
```json
{
  "title": "Updated Title",
  "body": "Updated post message",
  "linkedContentId": null,
  "isPinned": false,
  "attachments": [
    {
      "id": "media_1",
      "type": "document",
      "title": "Handout.pdf",
      "url": "https://.../uploads/handout.pdf",
      "fileName": "Handout.pdf",
      "mimeType": "application/pdf",
      "fileSize": 512000
    }
  ],
  "links": [{ "title": "Slides", "url": "https://example.com/slides" }]
}
```
- **Response (`200 OK`):** Updated `GroupPostItem` envelope (same `data` shape as 1.1).

---

## 2. Post Reactions

Supported `reactionType`: `"like" | "dislike" | "love" | "celebrate" | "insightful" | "laugh" | "support"` (1 reaction per user per post).

### 2.1 Add or Change Reaction
- **Endpoint:** `PUT /api/v1/groups/:groupId/posts/:postId/reactions`
- **Permissions:** Active approved group member
- **Payload:**
```json
{
  "reactionType": "love"
}
```
- **Response (`200 OK`):**
```json
{
  "success": true,
  "message": "Reaction saved.",
  "data": {
    "postId": "post_1",
    "myReaction": "love",
    "reactionCounts": { "like": 4, "love": 2, "dislike": 1 },
    "totalReactions": 7
  }
}
```

### 2.2 Remove User's Reaction
- **Endpoint:** `DELETE /api/v1/groups/:groupId/posts/:postId/reactions`
- **Permissions:** Active approved group member
- **Payload:** None
- **Response (`200 OK`):**
```json
{
  "success": true,
  "message": "Reaction removed.",
  "data": {
    "postId": "post_1",
    "myReaction": null,
    "reactionCounts": { "like": 4, "love": 1, "dislike": 1 },
    "totalReactions": 6
  }
}
```

---

## 3. Calendar & Events

*(Also persist `coverImageUrl`, `visibility`, `endsAt`, and `notGoingCount` on existing `GET` / `POST /api/v1/groups/:groupId/events`.)*

### 3.1 Get Event Detail
- **Endpoint:** `GET /api/v1/groups/:groupId/events/:eventId`
- **Permissions:** Approved member (`leaders_only` events restricted to `owner | admin | content_admin`)
- **Payload:** None
- **Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "id": "evt_1",
    "groupId": "grp_123",
    "createdBy": "usr_admin",
    "creatorName": "Arul M",
    "title": "Community Townhall",
    "description": "Quarterly planning and Q&A.",
    "eventMode": "hybrid",
    "locationText": "Main Hall, Floor 2",
    "startsAt": "2026-12-22T12:30:00.000Z",
    "endsAt": "2026-12-22T14:00:00.000Z",
    "timezone": "Asia/Kolkata",
    "meetingProvider": "zoom",
    "meetingJoinUrl": "https://zoom.us/j/123456789",
    "coverImageUrl": "https://.../uploads/cover.jpg",
    "visibility": "all_members",
    "status": "scheduled",
    "goingCount": 14,
    "interestedCount": 6,
    "notGoingCount": 2,
    "myRsvpStatus": "going",
    "createdAt": "2026-12-17T06:00:00.000Z"
  }
}
```

### 3.2 Edit / Update Event
- **Endpoint:** `PATCH /api/v1/groups/:groupId/events/:eventId`
- **Permissions:** Owner or Group Admin with `manage_events` or `edit_group_info`
- **Payload:**
```json
{
  "title": "Updated Townhall",
  "description": "Updated agenda",
  "eventMode": "hybrid",
  "locationText": "Room 301",
  "startsAt": "2026-12-22T13:00:00.000Z",
  "endsAt": "2026-12-22T14:30:00.000Z",
  "timezone": "Asia/Kolkata",
  "meetingProvider": "zoom",
  "meetingJoinUrl": "https://zoom.us/j/987654321",
  "coverImageUrl": "https://.../uploads/cover2.jpg",
  "visibility": "all_members",
  "status": "scheduled"
}
```
- **Response (`200 OK`):** Updated `GroupEventItem` (same `data` shape as 3.1).

### 3.3 List Event Attendees
- **Endpoint:** `GET /api/v1/groups/:groupId/events/:eventId/attendees?status=going`
- **Permissions:** Active approved group member
- **Payload:** None
- **Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "counts": { "going": 14, "interested": 6, "notGoing": 2 },
    "attendees": [
      {
        "userId": "usr_1",
        "fullName": "Priya Nair",
        "avatarUrl": "https://.../priya.jpg",
        "role": "member",
        "rsvpStatus": "going",
        "respondedAt": "2026-12-17T07:12:00.000Z"
      }
    ]
  }
}
```

### 3.4 Set Event Push Reminder
- **Endpoint:** `PUT /api/v1/groups/:groupId/events/:eventId/reminder`
- **Permissions:** Active approved group member
- **Payload:**
```json
{
  "enabled": true,
  "minutesBefore": 60
}
```
- **Response (`200 OK`):**
```json
{
  "success": true,
  "data": { "eventId": "evt_1", "enabled": true, "minutesBefore": 60 }
}
```

---

## 4. Pin Items

Supported `itemType`: `"post" | "video" | "document" | "file" | "link"`.

### 4.1 List Pinned Items
- **Endpoint:** `GET /api/v1/groups/:groupId/pins`
- **Permissions:** Active approved group member
- **Payload:** None
- **Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "pin_1",
        "groupId": "grp_123",
        "itemType": "video",
        "targetId": "vid_99",
        "title": "Orientation Walkthrough",
        "summary": "Onboarding video",
        "url": "https://youtube.com/watch?v=...",
        "authorId": "usr_owner",
        "authorName": "Arul M",
        "pinnedBy": "usr_owner",
        "pinnedByName": "Arul M",
        "pinnedAt": "2026-12-17T05:30:00.000Z",
        "sortOrder": 0,
        "isAvailable": true,
        "unavailableReason": null
      }
    ]
  }
}
```

### 4.2 Pin an Item
- **Endpoint:** `POST /api/v1/groups/:groupId/pins`
- **Permissions:** Owner, or Admin/Content Admin with `pin_items`, `moderate_posts`, or `manage_content`
- **Payload:**
```json
{
  "itemType": "post",
  "targetId": "post_1",
  "title": "Community Guidelines",
  "summary": "Read before posting",
  "url": null
}
```
*(For `itemType: "link"`, omit `targetId` and send `title` + `url`.)*
- **Response (`201 Created`):** Created `GroupPinnedItem` in `data`.

### 4.3 Unpin an Item
- **Endpoint:** `DELETE /api/v1/groups/:groupId/pins/:pinId`
- **Permissions:** Owner, or Admin/Content Admin with `pin_items`, `moderate_posts`, or `manage_content`
- **Payload:** None
- **Response (`200 OK`):**
```json
{
  "success": true,
  "message": "Item unpinned from group."
}
```

### 4.4 Reorder Pinned Items
- **Endpoint:** `PATCH /api/v1/groups/:groupId/pins/reorder`
- **Permissions:** Owner, or Admin/Content Admin with `pin_items`, `moderate_posts`, or `manage_content`
- **Payload:**
```json
{
  "pinIds": ["pin_2", "pin_1", "pin_3"]
}
```
- **Response (`200 OK`):** `{ "success": true, "message": "Pinned items order updated.", "data": { "items": [ ...ordered GroupPinnedItem ] } }`

---

## 5. Control Conversations (Extended Group Settings)

### 5.1 Update Conversation & Post Publish Policy
- **Endpoint:** `PATCH /api/v1/groups/:groupId/settings` *(extends existing endpoint)*
- **Permissions:** Owner or Group Admin with `manage_group_settings` or `edit_group_info`
- **Payload:**
```json
{
  "allowMemberPosts": true,
  "allowMemberComments": false,
  "requirePostApproval": true,
  "postPublishPolicy": "approved_only"
}
```
  - `postPublishPolicy`: `"all_members" | "approved_only" | "admins_only" | "content_admins_only"`
- **Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "allowMemberPosts": true,
    "allowMemberComments": false,
    "requirePostApproval": true,
    "requireContentApproval": true,
    "allowAdminContentApproval": false,
    "postPublishPolicy": "approved_only"
  }
}
```
> **Required Backend Enforcement:** Reject disallowed `POST /posts` (`403`, `POST_CREATION_RESTRICTED`) and disallowed `POST /posts/:postId/comments` (`403`, `COMMENTS_DISABLED`), while keeping previously published posts readable.

---

## 6. Scheduled Posts & Automated Publishing

> Requires a server-side UTC cron/queue worker (independent of mobile app) with atomic single-execution lock, approval gate (`pending_approval` cannot publish until approved), retry logic, and failure logging.

### 6.1 List Scheduled Posts
- **Endpoint:** `GET /api/v1/groups/:groupId/posts/scheduled?status=&page=1&limit=30`
- **Permissions:** Member sees own scheduled posts; Moderators (`moderate_posts` / `owner`) see all group scheduled posts
- **Payload:** None
- **Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "post_sched_1",
        "groupId": "grp_123",
        "authorId": "usr_1",
        "authorName": "Asha Nair",
        "title": "Friday Reminder",
        "body": "Join us tomorrow morning!",
        "status": "scheduled",
        "scheduledAt": "2026-12-18T03:30:00.000Z",
        "publishedAt": null,
        "cancelledAt": null,
        "failureReason": null,
        "createdAt": "2026-12-17T05:00:00.000Z",
        "updatedAt": "2026-12-17T05:00:00.000Z"
      }
    ],
    "meta": { "page": 1, "limit": 30, "totalItems": 1, "totalPages": 1 }
  }
}
```

### 6.2 Reschedule / Edit Scheduled Post
- **Endpoint:** `PATCH /api/v1/groups/:groupId/posts/:postId/schedule`
- **Permissions:** Author (before publishing) or Moderator (`moderate_posts` / `manage_content` / `owner`)
- **Payload:**
```json
{
  "scheduledAt": "2026-12-19T04:00:00.000Z",
  "title": "Updated Announcement",
  "body": "Updated post copy"
}
```
- **Response (`200 OK`):** Updated `GroupPostItem` in `data` (`409` if already published/cancelled, `422` if `scheduledAt` is in the past).

### 6.3 Cancel Scheduled Post
- **Endpoint:** `POST /api/v1/groups/:groupId/posts/:postId/cancel-schedule`
- **Permissions:** Author or Moderator (`moderate_posts` / `manage_content` / `owner`)
- **Payload:** `{}`
- **Response (`200 OK`):** Updated `GroupPostItem` with `"status": "cancelled"` and `"cancelledAt"`.

---

## 7. Member Reminders & Preferences

### 7.1 List Group Reminders
- **Endpoint:** `GET /api/v1/groups/:groupId/reminders`
- **Permissions:** Active approved group member
- **Payload:** None
- **Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "rem_1",
        "groupId": "grp_123",
        "targetType": "event",
        "targetId": "evt_1",
        "title": "Townhall starts in 1 hour",
        "message": "Check the Events tab for the Zoom link.",
        "remindAt": "2026-12-22T11:30:00.000Z",
        "minutesBefore": 60,
        "audience": "all_members",
        "status": "scheduled",
        "createdBy": "usr_admin",
        "creatorName": "Arul M",
        "dedupeKey": "event:evt_1:2026-12-22T11:30:00.000Z:all_members",
        "sentAt": null,
        "failureReason": null,
        "createdAt": "2026-12-17T06:00:00.000Z"
      }
    ]
  }
}
```

### 7.2 Create Member / Activity Reminder
- **Endpoint:** `POST /api/v1/groups/:groupId/reminders`
- **Permissions:** Approved member for `audience: "me"`; Owner or permitted Admin/Moderator (`manage_events` or `moderate_posts`) for `audience: "all_members" | "leaders_only"`
- **Payload:**
```json
{
  "targetType": "event",
  "targetId": "evt_1",
  "title": "Townhall starts in 1 hour",
  "message": "Check the Events tab for the Zoom link.",
  "remindAt": "2026-12-22T11:30:00.000Z",
  "minutesBefore": 60,
  "audience": "all_members"
}
```
- **Response (`201 Created`):** Created `GroupReminderItem` in `data` (`409` on duplicate `dedupeKey`, `422` if `remindAt` is in the past).

### 7.3 Update / Cancel Reminder
- **Update Endpoint:** `PATCH /api/v1/groups/:groupId/reminders/:reminderId`
  - **Payload:** `{ "title"?: string, "message"?: string, "remindAt"?: string, "audience"?: "me" | "all_members" | "leaders_only", "status"?: "scheduled" | "cancelled" }`
  - **Response (`200 OK`):** Updated `GroupReminderItem` in `data`
- **Delete Endpoint:** `DELETE /api/v1/groups/:groupId/reminders/:reminderId`
  - **Permissions:** Reminder creator, Owner, or Admin (`manage_events`)
  - **Response (`200 OK`):** `{ "success": true, "message": "Reminder cancelled." }`

### 7.4 Group Reminder Preferences
- **Get Endpoint:** `GET /api/v1/groups/:groupId/reminders/preferences`
- **Update Endpoint:** `PUT /api/v1/groups/:groupId/reminders/preferences`
- **Permissions:** Active approved group member (per-user preference for `:groupId`)
- **Payload (`PUT`):**
```json
{
  "eventRemindersEnabled": true,
  "scheduledActivityRemindersEnabled": true,
  "defaultMinutesBefore": 30,
  "preventDuplicateReminders": true
}
```
- **Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "eventRemindersEnabled": true,
    "scheduledActivityRemindersEnabled": true,
    "defaultMinutesBefore": 30,
    "preventDuplicateReminders": true
  }
}
```
> Reminder worker deliveries should also create in-app notifications in `/api/v1/notifications` using `type`: `group_event_reminder`, `group_activity_reminder`, `group_member_reminder`, `group_post_scheduled_published`, `group_post_pending_approval`, `group_post_approved`, or `group_post_rejected` with `data: { groupId, groupName }` so tapping them in the Notification Center opens the group directly.
