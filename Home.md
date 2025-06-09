# edgeUp documentation

this folder contains docs for the main system components.

## docs overview

### 🔐 [authentication](./authentication.md)
firebase auth with google oauth, mongodb user storage, frontend/backend auth flow

### 📁 [file upload & processing](./upload.md)
upload pipeline: pdf/image support, text extraction, ocr, chunking, embeddings, vector storage

### 💬 [query processing & chat](./query.md)
semantic search with vector embeddings, openai gpt responses, conversation context, source attribution

## system architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  react frontend │    │  fastapi backend│    │   databases     │
│                 │    │                 │    │                 │
│ • auth          │◄──►│ • file upload   │◄──►│ • mongodb       │
│ • file upload   │    │ • text extract  │    │ • pinecone      │
│ • chat          │    │ • ocr processing│    │ • vector store  │
│ • file mgmt     │    │ • ai chat       │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## api endpoints

### auth
- `GET /sign-in` - user auth and registration
- `GET /health` - health check

### files  
- `POST /process-sequence` - complete upload pipeline
- `GET /user-files` - get user's docs
- `DELETE /delete-file` - remove files

### chat
- `POST /chat-query-json` - main chat endpoint
- `GET /user-dialogues` - conversation history
