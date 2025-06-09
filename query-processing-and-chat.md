semantic search + ai responses with conversation context.

## overview

chat system that:
- searches documents using vector similarity  
- generates ai responses with retrieved context
- maintains conversation history for follow-ups
- supports document-specific queries

## Query Processing Architecture

### Frontend Chat Interface
Location: `client/src/Home/Home.jsx`

#### Chat Features
- **Real-time messaging** interface
- **File selection** for targeted queries
- **Follow-up question** support
- **Source citation** in responses
- **Conversation persistence**

#### Query Submission Process

```javascript
// Send query to backend
const response = await axios.post(buildApiUrl(API_ENDPOINTS.CHAT_QUERY_JSON), {
  query: input.trim(),
  user_id: currentUser?.uid || 'anonymous',
  document_ids: documentIds.length > 0 ? documentIds : null,
  previous_dialogue_id: lastDialogueId // For follow-up questions
}, {
  headers: { 'Content-Type': 'application/json' },
  timeout: API_CONFIG.TIMEOUT
});
```

## backend endpoints

### `/chat-query-json` (main)
`python/api.py`

takes json: query, user_id, document_ids, previous_dialogue_id

### `/chat-query` (legacy) 
form-based version of above

## processing pipeline

### step 1: query enhancement
```python
if previous_dialogue_id:
    enhanced_query = f"{conversation_context}\n\nCurrent Question: {query}"
```

enriches query with conversation history.

### step 2: embedding
```python
query_embedding = get_embeddings_direct(enhanced_query, api_key)
```

creates 3072-dimensional vector using openai.

### step 3: similarity search
```python
def query_document_chunks(query_embedding, user_id, document_id=None, top_k=5):
```

searches pinecone for relevant chunks. can target specific documents or search globally.

### step 4: context prep
```python
context_chunks = []
for match in top_matches:
    chunk_text = match.metadata.get('text', '')
    context_chunks.append(f"[From {filename}, Page {page}]: {chunk_text}")

context = "\n\n".join(context_chunks)
```

### step 5: ai response
```python
response = client_openai.chat.completions.create(
    model="gpt-3.5-turbo",
    messages=[
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": user_prompt}
    ],
    temperature=0.7
)
```

uses gpt-3.5-turbo with context from retrieved chunks.

### step 6: dialogue storage
```python
dialogue_id = dialogue_model.create_dialogue(
    user_id=user_id,
    query=query,
    references=references,
    response=ai_response
)
```

stores conversation in mongodb for follow-ups.

## conversation management

### dialogue model
`python/dialogue_model.py`

functions:
- `create_dialogue()` - stores new conversation
- `get_user_dialogues()` - retrieves chat history  
- `build_conversation_context()` - builds context for follow-ups

builds comprehensive context including previous q&a, referenced docs, current search results.

## response format

```json
{
  "success": true,
  "dialogue_id": "unique-id",
  "response": "ai response",
  "references": [
    {
      "text": "chunk text",
      "filename": "document.pdf", 
      "page_num": 5,
      "similarity_score": 0.89
    }
  ]
}
```

frontend adds source citations:
```javascript
let botText = response.data.response;

if (response.data.references?.length > 0) {
  botText += '\n\n📚 **Sources:**\n';
  response.data.references.forEach((ref, index) => {
    const similarity = (ref.similarity_score * 100).toFixed(1);
    botText += `${index + 1}. ${ref.filename} (Page ${ref.page_num}) - ${similarity}% relevant\n`;
  });
}
```

## features

### document-specific search
frontend sends `document_ids` array for targeted search within specific docs.

### follow-up questions  
maintains conversation thread via `previous_dialogue_id`. builds context from chat history and referenced docs.

### source attribution
every response includes document citations with page numbers and similarity scores.

## key components

- **embeddings.py** - openai embedding generation
- **pinecone_vectors.py** - vector similarity search
- **dialogue_model.py** - conversation storage/retrieval
- **api.py** - chat endpoints

## config

- **model:** gpt-3.5-turbo
- **temperature:** 0.7  
- **max tokens:** 1000
- **embedding dimensions:** 3072