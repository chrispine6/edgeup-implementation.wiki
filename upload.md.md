# file upload and processing

uploads pdfs and images, extracts text with ocr, creates embeddings, stores in pinecone + mongodb.

## supported files

- **pdfs** (`.pdf`)
- **images** (`.jpg`, `.jpeg`, `.png`, `.gif`, `.bmp`, `.tiff`, `.webp`)
- **max size:** 50mb

## frontend

### file upload 
`client/src/Home/FileWindow.jsx`

drag-and-drop, multi-file selection, real-time feedback, file management.

### processing modal
`client/src/Home/ProcessingModal.jsx`

shows processing steps and progress.

## backend processing

### `/process-sequence` endpoint
`python/api.py`

takes file + user_id, runs 5-step pipeline:

### step 1: text extraction
```python
# pdf processing
if file_type == 'pdf':
    pages = extract_text_from_pdf(temp_file_path)

# image ocr
elif file_type == 'image':
    pages = extract_text_from_image_as_pages(temp_file_path)
```

### step 2: text chunking  
```python
chunks = chunk_pages(pages, max_tokens=500, overlap=50)
```

breaks docs into 500-token chunks with 50-token overlap.

### step 3: embeddings
```python
embedded_chunks = embed_chunks(chunks)
```

uses openai to create 3072-dimensional vectors.

### step 4: vector storage
```python
vector_count = store_document_chunks(embedded_chunks_copy, filename=file.filename)
```

stores in pinecone with user namespace.

### step 5: document storage
```python
mongo_inserted_count = chunk_model.insert_chunks(embedded_chunks, file.filename)
```

stores chunks in mongodb with user_id.

## processing components

- **text_extractor.py** - pdf text extraction with pymupdf
- **image_extractor.py** - ocr for images  
- **doc_chunks.py** - intelligent text chunking
- **embeddings.py** - openai embedding generation
- **pinecone_vectors.py** - vector storage
- **text_chunk_model.py** - mongodb storage

## file management

### `/user-files` - get user's docs
### `/delete-file` - remove from both databases

## response format

successful processing:
```json
{
  "success": true,
  "filename": "document.pdf",
  "document_id": "uuid-string",
  "steps_completed": 5,
  "vector_storage": {
    "stored_count": 25,
    "database": "pinecone"
  },
  "mongo_storage": {
    "stored_count": 25  
  }
}
```