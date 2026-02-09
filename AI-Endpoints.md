# AI Endpoints

> All AI FAQ responses are generated using a Retrieval-Augmented Generation (RAG) pipeline backed by a curated vector knowledge base.
>  
> Official Orbital documentation is ingested offline via the **Data Ingestion & Knowledge Indexing Pipeline**, which serves as the sole ground truth for AI responses.
>
> 📄 See: **[Data Ingestion & Knowledge Indexing](../Project-Requirements/System-Architecture/Data-Ingestion-&-Knowledge-Indexing)**

## Get all FAQ conversations

GET: `/api/ai/faq`

- **Authorization Required:** `authorizeSignedIn`

Fetches all FAQ conversations belonging to the signed-in user.
Supports filtering and pagination via query parameters.

| Query Param | Description                  | Optional |
| ----------- | ---------------------------- | -------- |
| page        | Page number for pagination   | true     |
| limit       | Number of records per page   | true     |
| search      | Search by conversation title | true     |

**Sample Response Body:**

```ts
{
  faqConversations: [
    {
      id: number;
      userId: number;
      title?: string;
      createdAt: string;
      updatedAt: string;
    }
  ]
}
```

## Get a single FAQ conversation

GET: `/api/ai/faq/:conversationId`

- **Authorization Required:** `authorizeSignedIn`

Retrieves a single FAQ conversation along with its messages.

| Request Param     | Description                                         | Optional |
| -------------- | --------------------------------------------------- | -------- |
| conversationId | Conversation ID of the FAQ conversation to retrieve | false    |

**Sample Response Body:**

```ts
{
  faqConversation: {
    id: number;
    userId: number;
    title?: string;
    createdAt: string;
    updatedAt: string;
    messages: [
      {
        id: number;
        conversationId: number;
        role: "USER" | "ASSISTANT";
        content: string;
        createdAt: string;
      }
    ]
  }
}
```

## Create a new FAQ conversation

POST: `/api/ai/faq`

- **Authorization Required:** `authorizeSignedIn`

Creates an empty FAQ conversation for the signed-in user.
Typically used when the user starts a new FAQ session from the main FAQ page.

**Sample Response Body:**

```ts
{
  conversation: {
    id: number;
    userId: number;
    title?: string;
    createdAt: string;
    updatedAt: string;
  }
}
```

## Post a message to an FAQ conversation (Streaming)

POST: `/api/ai/faq/:conversationId?/message`

- **Authorization Required:** `authorizeSignedIn`
- **Content-Type:** `text/event-stream`

Posts a user message to an FAQ conversation and streams back the AI-generated response using **Server-Sent Events (SSE)**.

- If `conversationId` is **omitted**, a new conversation will be created automatically.
- Responses are streamed in tokens for better user experience.

| Request Param     | Description                                         | Optional |
| -------------- | --------------------------------------------------- | -------- |
| conversationId | Conversation ID of the FAQ conversation to post message | true    |

### Request Body

```ts
{
	content: string;
}
```

### SSE Event Types

#### `meta`

Sent once at the start of the stream.
Used by the frontend to determine which conversation route to navigate to.

```txt
event: meta
data: {"conversationId": 12}
```

#### `message`

Sent repeatedly as the AI generates its response.
Each event contains a partial chunk of the final message to be returned.

```txt
event: message
data: Hello

event: message
data: world!
```

#### `done`

Sent once at the end of the stream.
Contains the fully persisted FAQ assistant message object in the database.

```txt
event: done
data: {
  "id": 20,
  "conversationId": 12,
  "role": "ASSISTANT",
  "content": "Hello world!",
  "createdAt": "2026-01-12T01:45:43.342Z"
}
```

#### `error`

Sent if an error occurs during streaming.

```txt
event: error
data: {
  "message": "Streaming failed"
}
```

---

### Notes

- The backend ensures the FAQ conversation exists before streaming begins.
- The `done` event should **not** be appended to the streaming buffer on the frontend.
