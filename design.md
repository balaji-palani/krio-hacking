# Design Document: MedSync AI

## Overview

MedSync AI is an AI-powered healthcare platform that bridges the gap between complex clinical documentation and patient understanding. The system employs a Retrieval-Augmented Generation (RAG) architecture with a safety-focused Self-Correction Agent to provide accurate, grounded, and accessible health information to both clinicians and patients.

The platform addresses two critical problems:
1. **Clinician burnout** from documentation overhead by providing intelligent EHR summarization and red-flag detection
2. **Low patient health literacy** by translating medical jargon into plain language and providing visual health summaries

### Core Design Principles

- **Data Grounding**: Every AI-generated claim must be backed by citations to source documents
- **Human-in-the-Loop**: No autonomous clinical decisions; all AI outputs require human verification
- **Safety First**: Self-Correction Agent validates all outputs against medical knowledge graphs
- **Dual Experience**: Separate interfaces optimized for clinician efficiency and patient comprehension
- **Accessibility**: WCAG 2.1 Level AA compliance for inclusive patient access
- **Transparency**: Clear limitation statements and confidence indicators

## Architecture

### High-Level System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         MedSync AI Platform                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────────┐              ┌──────────────────┐        │
│  │   Clinician      │              │     Patient      │        │
│  │   Dashboard      │              │     Portal       │        │
│  │   (React)        │              │     (React)      │        │
│  └────────┬─────────┘              └────────┬─────────┘        │
│           │                                  │                   │
│           └──────────────┬───────────────────┘                   │
│                          │                                       │
│                          ▼                                       │
│           ┌──────────────────────────────┐                      │
│           │   API Gateway / Router       │                      │
│           │   (FastAPI)                  │                      │
│           └──────────────┬───────────────┘                      │
│                          │                                       │
│           ┌──────────────┴───────────────┐                      │
│           │                                │                     │
│           ▼                                ▼                     │
│  ┌─────────────────┐            ┌─────────────────┐            │
│  │  Clinician      │            │   Patient       │            │
│  │  Service        │            │   Service       │            │
│  │  (Python)       │            │   (Python)      │            │
│  └────────┬────────┘            └────────┬────────┘            │
│           │                               │                     │
│           └───────────┬───────────────────┘                     │
│                       │                                         │
│                       ▼                                         │
│           ┌───────────────────────┐                            │
│           │   RAG Orchestrator    │                            │
│           │   (LangChain)         │                            │
│           └───────────┬───────────┘                            │
│                       │                                         │
│       ┌───────────────┼───────────────┐                        │
│       │               │               │                        │
│       ▼               ▼               ▼                        │
│  ┌─────────┐   ┌──────────┐   ┌─────────────┐                │
│  │ Vector  │   │   LLM    │   │   Self-     │                │
│  │   DB    │   │ (GPT-4o) │   │ Correction  │                │
│  │(Pinecone)│  │          │   │   Agent     │                │
│  └────┬────┘   └──────────┘   └──────┬──────┘                │
│       │                               │                        │
│       │                               ▼                        │
│       │                    ┌────────────────────┐             │
│       │                    │ Medical Knowledge  │             │
│       │                    │ Graph (SNOMED-CT/  │             │
│       │                    │ LOINC)             │             │
│       │                    └────────────────────┘             │
│       │                                                        │
│       ▼                                                        │
│  ┌─────────────────┐                                          │
│  │  EHR Data Store │                                          │
│  │  (Synthetic FHIR│                                          │
│  │  / MIMIC-IV)    │                                          │
│  └─────────────────┘                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Data Flow

1. **User Request**: Clinician or patient initiates a request through their respective interface
2. **Routing**: API Gateway routes to appropriate service (Clinician_Service or Patient_Service)
3. **RAG Orchestration**: LangChain orchestrator manages the retrieval and generation pipeline
4. **Retrieval**: Vector database retrieves relevant EHR documents based on semantic similarity
5. **Generation**: LLM generates response grounded in retrieved documents
6. **Validation**: Self-Correction Agent validates output against Medical Knowledge Graph
7. **Response**: Formatted response with citations returned to user interface

## Components and Interfaces

### 1. Frontend Layer

#### Clinician Dashboard (React)

**Purpose**: Provide clinicians with efficient access to patient summaries, red-flags, and evidence-based citations.

**Key Features**:
- Longitudinal patient summary view with chronological organization
- Red-flag highlighting with urgency classification
- Citation UI showing source documents for all AI claims
- Verification controls (Approve/Reject) for AI outputs
- System limitations and confidence indicators

**Interface Contract**:
```typescript
interface ClinicianDashboardAPI {
  // Fetch patient summary with citations
  getPatientSummary(patientId: string): Promise<PatientSummary>
  
  // Fetch red-flags for patient
  getRedFlags(patientId: string): Promise<RedFlag[]>
  
  // Verify AI-generated content
  verifyContent(contentId: string, approved: boolean, modifications?: string): Promise<void>
  
  // Fetch source document for citation
  getSourceDocument(citationId: string): Promise<SourceDocument>
}

interface PatientSummary {
  patientId: string
  generatedAt: timestamp
  sections: SummarySection[]
  redFlags: RedFlag[]
  dataSource: "synthetic" | "de-identified"
  confidenceLevel: number
}

interface SummarySection {
  domain: "medications" | "diagnoses" | "labs" | "procedures" | "vitals"
  content: string
  citations: Citation[]
  trends: Trend[]
}

interface Citation {
  id: string
  sourceType: string
  sourceDate: timestamp
  excerpt: string
  documentId: string
}

interface RedFlag {
  id: string
  description: string
  urgency: "critical" | "high" | "moderate"
  citations: Citation[]
  detectedAt: timestamp
}
```

#### Patient Portal (React)

**Purpose**: Provide patients with accessible, understandable health information and actionable guidance.

**Key Features**:
- Plain-language health summaries
- Medical jargon translation with original term toggle
- Infographic-style action plans with visual elements
- WCAG 2.1 Level AA accessibility compliance
- Adjustable font sizes and high contrast mode

**Interface Contract**:
```typescript
interface PatientPortalAPI {
  // Fetch patient-friendly health summary
  getHealthSummary(patientId: string): Promise<HealthSummary>
  
  // Fetch action plan
  getActionPlan(patientId: string): Promise<ActionPlan>
  
  // Translate medical term to plain language
  translateTerm(medicalTerm: string): Promise<Translation>
}

interface HealthSummary {
  patientId: string
  generatedAt: timestamp
  sections: PlainLanguageSection[]
  dataSource: "synthetic" | "de-identified"
}

interface PlainLanguageSection {
  domain: string
  content: string
  translations: Translation[]
  visualElements: VisualElement[]
}

interface Translation {
  medicalTerm: string
  plainLanguage: string
  contextualDefinition?: string
  standardCode?: string
}

interface ActionPlan {
  patientId: string
  actionItems: ActionItem[]
  visualSummary: VisualElement[]
}

interface ActionItem {
  priority: "urgent" | "important" | "routine"
  description: string
  instructions: string[]
  dueDate?: timestamp
  icon: string
}
```

### 2. API Gateway / Router (FastAPI)

**Purpose**: Route requests to appropriate backend services and handle authentication/authorization.

**Responsibilities**:
- User authentication and session management
- Request routing based on user role (clinician vs patient)
- Rate limiting and request validation
- Audit logging for all requests

**Interface Contract**:
```python
from fastapi import FastAPI, Depends
from typing import Union

app = FastAPI()

@app.post("/api/v1/summary/clinician")
async def get_clinician_summary(
    patient_id: str,
    user: ClinicianUser = Depends(authenticate_clinician)
) -> PatientSummary:
    """Route to Clinician Service for detailed summary"""
    pass

@app.post("/api/v1/summary/patient")
async def get_patient_summary(
    patient_id: str,
    user: PatientUser = Depends(authenticate_patient)
) -> HealthSummary:
    """Route to Patient Service for plain-language summary"""
    pass

@app.post("/api/v1/redflags")
async def get_red_flags(
    patient_id: str,
    user: ClinicianUser = Depends(authenticate_clinician)
) -> list[RedFlag]:
    """Fetch red-flags for patient"""
    pass

@app.post("/api/v1/translate")
async def translate_term(
    term: str,
    user: PatientUser = Depends(authenticate_patient)
) -> Translation:
    """Translate medical term to plain language"""
    pass
```

### 3. Clinician Service (Python)

**Purpose**: Handle clinician-specific business logic including detailed summarization and red-flag detection.

**Responsibilities**:
- Orchestrate RAG pipeline for clinician summaries
- Detect and classify red-flags based on clinical guidelines
- Format responses with full citations and technical detail
- Track clinician verifications and modifications

**Key Functions**:
```python
class ClinicianService:
    def __init__(self, rag_orchestrator: RAGOrchestrator):
        self.rag = rag_orchestrator
    
    async def generate_patient_summary(self, patient_id: str) -> PatientSummary:
        """Generate comprehensive patient summary with citations"""
        # Retrieve all EHR records for patient
        records = await self.retrieve_patient_records(patient_id)
        
        # Organize by clinical domain
        organized = self.organize_by_domain(records)
        
        # Generate summary for each domain using RAG
        sections = []
        for domain, domain_records in organized.items():
            section = await self.rag.generate_summary(domain, domain_records)
            sections.append(section)
        
        # Detect red-flags
        red_flags = await self.detect_red_flags(records)
        
        return PatientSummary(
            patient_id=patient_id,
            sections=sections,
            red_flags=red_flags,
            confidence_level=self.calculate_confidence(sections)
        )
    
    async def detect_red_flags(self, records: list[EHRRecord]) -> list[RedFlag]:
        """Identify critical health indicators"""
        red_flags = []
        
        # Check lab values against normal ranges
        for record in records:
            if record.type == "lab_result":
                flags = self.check_lab_abnormalities(record)
                red_flags.extend(flags)
        
        # Check medication interactions
        medications = [r for r in records if r.type == "medication"]
        interaction_flags = self.check_medication_interactions(medications)
        red_flags.extend(interaction_flags)
        
        # Check disease progression indicators
        diagnoses = [r for r in records if r.type == "diagnosis"]
        progression_flags = self.check_disease_progression(diagnoses)
        red_flags.extend(progression_flags)
        
        # Classify urgency
        for flag in red_flags:
            flag.urgency = self.classify_urgency(flag)
        
        return red_flags
```

### 4. Patient Service (Python)

**Purpose**: Handle patient-specific business logic including plain-language translation and visual action plans.

**Responsibilities**:
- Orchestrate RAG pipeline for patient-friendly summaries
- Translate medical jargon to plain language
- Generate visual action plans with infographic elements
- Ensure accessibility compliance in all outputs

**Key Functions**:
```python
class PatientService:
    def __init__(self, rag_orchestrator: RAGOrchestrator, translator: JargonTranslator):
        self.rag = rag_orchestrator
        self.translator = translator
    
    async def generate_health_summary(self, patient_id: str) -> HealthSummary:
        """Generate patient-friendly health summary"""
        # Retrieve patient records
        records = await self.retrieve_patient_records(patient_id)
        
        # Generate summary using RAG
        raw_summary = await self.rag.generate_summary("patient_view", records)
        
        # Translate all medical jargon
        translated_summary = await self.translator.translate_summary(raw_summary)
        
        # Add visual elements
        visual_summary = self.add_visual_elements(translated_summary)
        
        return HealthSummary(
            patient_id=patient_id,
            sections=visual_summary,
            data_source="synthetic"
        )
    
    async def generate_action_plan(self, patient_id: str) -> ActionPlan:
        """Generate visual action plan with prioritized items"""
        records = await self.retrieve_patient_records(patient_id)
        
        # Extract actionable items (medications, appointments, lifestyle)
        action_items = self.extract_action_items(records)
        
        # Prioritize items
        prioritized = self.prioritize_actions(action_items)
        
        # Translate to plain language
        translated = [await self.translator.translate_action(item) 
                     for item in prioritized]
        
        # Add visual elements (icons, progress bars)
        visual_plan = self.create_visual_plan(translated)
        
        return ActionPlan(
            patient_id=patient_id,
            action_items=translated,
            visual_summary=visual_plan
        )
```

### 5. RAG Orchestrator (LangChain)

**Purpose**: Manage the Retrieval-Augmented Generation pipeline including document retrieval, LLM generation, and self-correction.

**Responsibilities**:
- Semantic search in vector database
- Prompt construction with retrieved context
- LLM invocation for generation
- Self-correction agent validation
- Citation extraction and linking

**Key Functions**:
```python
from langchain.chains import RetrievalQA
from langchain.vectorstores import Pinecone
from langchain.llms import OpenAI

class RAGOrchestrator:
    def __init__(
        self,
        vector_store: Pinecone,
        llm: OpenAI,
        self_correction_agent: SelfCorrectionAgent
    ):
        self.vector_store = vector_store
        self.llm = llm
        self.self_correction = self_correction_agent
    
    async def generate_summary(
        self,
        domain: str,
        records: list[EHRRecord]
    ) -> SummarySection:
        """Generate summary with citations using RAG"""
        
        # Step 1: Embed records and store in vector DB
        await self.index_records(records)
        
        # Step 2: Construct query for retrieval
        query = self.construct_query(domain, records)
        
        # Step 3: Retrieve relevant documents
        retrieved_docs = await self.vector_store.similarity_search(
            query,
            k=10
        )
        
        # Step 4: Construct prompt with retrieved context
        prompt = self.construct_prompt(domain, retrieved_docs)
        
        # Step 5: Generate response with LLM
        draft_response = await self.llm.generate(prompt)
        
        # Step 6: Self-correction validation
        validated_response = await self.self_correction.validate(
            draft_response,
            retrieved_docs
        )
        
        # Step 7: Extract citations
        citations = self.extract_citations(validated_response, retrieved_docs)
        
        return SummarySection(
            domain=domain,
            content=validated_response.text,
            citations=citations,
            trends=self.extract_trends(records)
        )
    
    def construct_prompt(self, domain: str, docs: list[Document]) -> str:
        """Construct prompt with retrieved context"""
        context = "\n\n".join([doc.page_content for doc in docs])
        
        prompt = f"""You are a medical AI assistant. Generate a summary for the {domain} domain.

Context from patient records:
{context}

Requirements:
- Base all statements on the provided context
- Include specific dates and values
- Identify trends over time
- Use medical terminology (this will be translated later if needed)
- For every claim, reference the source document

Generate the summary:"""
        
        return prompt
```

### 6. Self-Correction Agent

**Purpose**: Validate AI-generated outputs against medical knowledge graphs to prevent hallucinations and ensure medical accuracy.

**Responsibilities**:
- Validate medical terms against SNOMED-CT/LOINC
- Verify medical relationships (e.g., medication-condition associations)
- Flag inconsistencies or unsupported claims
- Log all interventions for audit

**Key Functions**:
```python
class SelfCorrectionAgent:
    def __init__(self, knowledge_graph: MedicalKnowledgeGraph):
        self.kg = knowledge_graph
    
    async def validate(
        self,
        draft_response: LLMResponse,
        source_docs: list[Document]
    ) -> ValidatedResponse:
        """Validate AI output against medical knowledge graph"""
        
        # Step 1: Extract medical entities from response
        entities = self.extract_medical_entities(draft_response.text)
        
        # Step 2: Validate each entity against knowledge graph
        validation_results = []
        for entity in entities:
            result = await self.validate_entity(entity)
            validation_results.append(result)
        
        # Step 3: Check medical relationships
        relationships = self.extract_relationships(draft_response.text)
        for rel in relationships:
            rel_valid = await self.validate_relationship(rel)
            validation_results.append(rel_valid)
        
        # Step 4: Verify all claims are grounded in source docs
        claims = self.extract_claims(draft_response.text)
        for claim in claims:
            grounded = self.verify_grounding(claim, source_docs)
            if not grounded:
                validation_results.append(
                    ValidationResult(
                        valid=False,
                        entity=claim,
                        reason="Claim not grounded in source documents"
                    )
                )
        
        # Step 5: Handle validation failures
        if any(not r.valid for r in validation_results):
            corrected = await self.correct_response(
                draft_response,
                validation_results
            )
            return corrected
        
        return ValidatedResponse(
            text=draft_response.text,
            validated=True,
            interventions=validation_results
        )
    
    async def validate_entity(self, entity: MedicalEntity) -> ValidationResult:
        """Validate medical entity against knowledge graph"""
        # Check if entity exists in SNOMED-CT or LOINC
        exists = await self.kg.entity_exists(entity.text, entity.type)
        
        if not exists:
            # Try to find similar entities
            similar = await self.kg.find_similar(entity.text)
            return ValidationResult(
                valid=False,
                entity=entity,
                reason=f"Entity not found in knowledge graph",
                suggestions=similar
            )
        
        return ValidationResult(valid=True, entity=entity)
    
    async def validate_relationship(self, rel: MedicalRelationship) -> ValidationResult:
        """Validate medical relationship (e.g., drug treats condition)"""
        valid = await self.kg.relationship_exists(
            rel.subject,
            rel.predicate,
            rel.object
        )
        
        if not valid:
            return ValidationResult(
                valid=False,
                entity=rel,
                reason=f"Relationship {rel} not found in knowledge graph"
            )
        
        return ValidationResult(valid=True, entity=rel)
```

### 7. Medical Knowledge Graph

**Purpose**: Provide standardized medical terminology and relationships for validation.

**Data Sources**:
- SNOMED-CT: Clinical terminology
- LOINC: Laboratory and clinical observations
- RxNorm: Medication terminology
- Custom relationship mappings

**Interface**:
```python
class MedicalKnowledgeGraph:
    async def entity_exists(self, term: str, entity_type: str) -> bool:
        """Check if medical entity exists in knowledge graph"""
        pass
    
    async def find_similar(self, term: str, limit: int = 5) -> list[str]:
        """Find similar entities for suggestions"""
        pass
    
    async def relationship_exists(
        self,
        subject: str,
        predicate: str,
        obj: str
    ) -> bool:
        """Check if medical relationship is valid"""
        pass
    
    async def get_standard_code(self, term: str) -> Optional[str]:
        """Get SNOMED-CT or LOINC code for term"""
        pass
```

### 8. Jargon Translator

**Purpose**: Translate medical terminology to plain language while preserving medical accuracy.

**Responsibilities**:
- Maintain medical-to-plain language mapping
- Ensure translation consistency
- Preserve medical meaning
- Provide contextual definitions

**Key Functions**:
```python
class JargonTranslator:
    def __init__(self, translation_db: TranslationDatabase):
        self.db = translation_db
    
    async def translate_term(self, medical_term: str) -> Translation:
        """Translate single medical term to plain language"""
        # Check translation database
        cached = await self.db.get_translation(medical_term)
        if cached:
            return cached
        
        # Generate new translation using LLM with validation
        plain_language = await self.generate_translation(medical_term)
        
        # Validate translation preserves meaning
        valid = await self.validate_translation(medical_term, plain_language)
        if not valid:
            # Retry with more specific prompt
            plain_language = await self.generate_translation(
                medical_term,
                require_accuracy=True
            )
        
        # Get standard code
        standard_code = await self.kg.get_standard_code(medical_term)
        
        # Cache translation
        translation = Translation(
            medical_term=medical_term,
            plain_language=plain_language,
            standard_code=standard_code
        )
        await self.db.store_translation(translation)
        
        return translation
    
    async def translate_summary(self, summary: str) -> str:
        """Translate all medical jargon in summary"""
        # Extract medical terms
        terms = self.extract_medical_terms(summary)
        
        # Translate each term
        translations = {}
        for term in terms:
            translation = await self.translate_term(term)
            translations[term] = translation.plain_language
        
        # Replace terms in summary
        translated = summary
        for medical, plain in translations.items():
            translated = translated.replace(medical, plain)
        
        return translated
```

### 9. Vector Database (Pinecone)

**Purpose**: Store and retrieve EHR document embeddings for semantic search.

**Configuration**:
- Embedding model: text-embedding-ada-002 (OpenAI)
- Dimension: 1536
- Metric: cosine similarity
- Index per patient for isolation

**Operations**:
```python
import pinecone

class VectorStore:
    def __init__(self, api_key: str, environment: str):
        pinecone.init(api_key=api_key, environment=environment)
    
    async def index_records(self, patient_id: str, records: list[EHRRecord]):
        """Index patient records for semantic search"""
        index_name = f"patient-{patient_id}"
        
        # Create index if doesn't exist
        if index_name not in pinecone.list_indexes():
            pinecone.create_index(
                name=index_name,
                dimension=1536,
                metric="cosine"
            )
        
        index = pinecone.Index(index_name)
        
        # Generate embeddings and upsert
        for record in records:
            embedding = await self.generate_embedding(record.text)
            index.upsert([(
                record.id,
                embedding,
                {
                    "type": record.type,
                    "date": record.date,
                    "text": record.text
                }
            )])
    
    async def similarity_search(
        self,
        patient_id: str,
        query: str,
        k: int = 10
    ) -> list[Document]:
        """Retrieve most relevant documents"""
        index_name = f"patient-{patient_id}"
        index = pinecone.Index(index_name)
        
        # Generate query embedding
        query_embedding = await self.generate_embedding(query)
        
        # Search
        results = index.query(
            vector=query_embedding,
            top_k=k,
            include_metadata=True
        )
        
        # Convert to documents
        docs = [
            Document(
                page_content=match.metadata["text"],
                metadata=match.metadata
            )
            for match in results.matches
        ]
        
        return docs
```

### 10. EHR Data Store

**Purpose**: Store and manage synthetic FHIR and de-identified MIMIC-IV datasets.

**Data Validation**:
- Verify data source is synthetic or de-identified
- Maintain data provenance logs
- Reject unverified data

**Interface**:
```python
class EHRDataStore:
    async def get_patient_records(self, patient_id: str) -> list[EHRRecord]:
        """Retrieve all records for patient"""
        pass
    
    async def verify_data_source(self, record_id: str) -> DataSource:
        """Verify record is from approved source"""
        pass
    
    async def get_records_by_type(
        self,
        patient_id: str,
        record_type: str
    ) -> list[EHRRecord]:
        """Retrieve records of specific type"""
        pass
```

## Data Models

### Core Data Structures

```python
from dataclasses import dataclass
from datetime import datetime
from typing import Optional, Literal

@dataclass
class EHRRecord:
    """Base EHR record structure"""
    id: str
    patient_id: str
    type: Literal["diagnosis", "medication", "lab_result", "procedure", "vital"]
    date: datetime
    text: str
    structured_data: dict
    source: Literal["synthetic_fhir", "mimic_iv_deidentified"]
    fhir_resource: Optional[dict] = None

@dataclass
class PatientSummary:
    """Clinician-facing patient summary"""
    patient_id: str
    generated_at: datetime
    sections: list["SummarySection"]
    red_flags: list["RedFlag"]
    data_source: Literal["synthetic", "de-identified"]
    confidence_level: float
    system_limitations: str = "This AI-generated summary requires clinician verification. Not for autonomous diagnosis."

@dataclass
class SummarySection:
    """Section of patient summary"""
    domain: Literal["medications", "diagnoses", "labs", "procedures", "vitals"]
    content: str
    citations: list["Citation"]
    trends: list["Trend"]

@dataclass
class Citation:
    """Reference to source document"""
    id: str
    source_type: str
    source_date: datetime
    excerpt: str
    document_id: str
    confidence: float

@dataclass
class RedFlag:
    """Critical health indicator"""
    id: str
    description: str
    urgency: Literal["critical", "high", "moderate"]
    citations: list[Citation]
    detected_at: datetime
    clinical_guideline: str

@dataclass
class Trend:
    """Health trend over time"""
    metric: str
    direction: Literal["increasing", "decreasing", "stable"]
    time_period: str
    values: list[tuple[datetime, float]]

@dataclass
class HealthSummary:
    """Patient-facing health summary"""
    patient_id: str
    generated_at: datetime
    sections: list["PlainLanguageSection"]
    data_source: Literal["synthetic", "de-identified"]
    disclaimer: str = "This information is for educational purposes. Always consult your healthcare provider."

@dataclass
class PlainLanguageSection:
    """Plain-language section for patients"""
    domain: str
    content: str
    translations: list["Translation"]
    visual_elements: list["VisualElement"]

@dataclass
class Translation:
    """Medical term translation"""
    medical_term: str
    plain_language: str
    contextual_definition: Optional[str]
    standard_code: Optional[str]

@dataclass
class ActionPlan:
    """Patient action plan"""
    patient_id: str
    action_items: list["ActionItem"]
    visual_summary: list["VisualElement"]

@dataclass
class ActionItem:
    """Actionable item for patient"""
    priority: Literal["urgent", "important", "routine"]
    description: str
    instructions: list[str]
    due_date: Optional[datetime]
    icon: str
    category: Literal["medication", "appointment", "lifestyle", "monitoring"]

@dataclass
class VisualElement:
    """Visual component for patient portal"""
    type: Literal["icon", "progress_bar", "chart", "infographic"]
    data: dict
    alt_text: str  # For accessibility

@dataclass
class ValidationResult:
    """Result of self-correction validation"""
    valid: bool
    entity: any
    reason: Optional[str] = None
    suggestions: Optional[list[str]] = None
```

## Correctness Properties


A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Complete Record Retrieval

*For any* patient ID and EHR dataset, when a summary is requested, all relevant records for that patient must be retrieved from the data source.

**Validates: Requirements 1.1**

### Property 2: Chronological and Domain Organization

*For any* set of patient records, when aggregated, the output must be organized both chronologically (by date) and by clinical domain (medications, diagnoses, labs, procedures, vitals).

**Validates: Requirements 1.2**

### Property 3: Trend Identification

*For any* patient history with time-series data, when generating a longitudinal summary, significant health trends (as defined by clinical thresholds) must be identified and highlighted.

**Validates: Requirements 1.3**

### Property 4: Summary Generation Performance

*For any* patient history up to 10 years, summary generation must complete within 10 seconds.

**Validates: Requirements 1.5**

### Property 5: Red-Flag Detection Accuracy

*For any* patient data containing clinical indicators that meet red-flag criteria (abnormal lab values, medication interactions, disease progression), the system must detect and identify them.

**Validates: Requirements 2.1**

### Property 6: Red-Flag Urgency Classification

*For any* detected red-flag, the system must classify it with an urgency level (critical, high, moderate) based on clinical guidelines.

**Validates: Requirements 2.2**

### Property 7: Red-Flag Citation Completeness

*For any* detected red-flag, the system must provide at least one citation linking to the specific source data point that triggered the detection.

**Validates: Requirements 2.4**

### Property 8: Red-Flag Display Priority

*For any* summary containing red-flags, the red-flags must appear at the top of the display before other summary content.

**Validates: Requirements 2.5**

### Property 9: Complete Jargon Translation

*For any* health information displayed in the Patient Portal containing medical terminology, all medical jargon must be translated to plain language equivalents.

**Validates: Requirements 3.1**

### Property 10: Translation Semantic Preservation

*For any* medical term translation, the plain language equivalent must preserve the medical meaning and accuracy of the original term (validated against medical knowledge graph).

**Validates: Requirements 3.2**

### Property 11: Original Term Accessibility

*For any* displayed translation, the original medical term must be accessible (e.g., via hover, toggle, or adjacent display).

**Validates: Requirements 3.3**

### Property 12: Translation Consistency

*For any* medical term, all translations of that term must produce the same plain language phrase (idempotence property).

**Validates: Requirements 3.4**

### Property 13: Contextual Definition Provision

*For any* medical concept requiring explanation beyond simple translation (as determined by complexity criteria), a contextual definition must be provided.

**Validates: Requirements 3.5**

### Property 14: Universal Citation Grounding

*For any* AI-generated statement in summaries or translations, the system must provide at least one citation to a source EHR document.

**Validates: Requirements 4.1, 4.4**

### Property 15: Citation Completeness

*For any* citation, it must include document type, date, and relevant excerpt.

**Validates: Requirements 4.2**

### Property 16: Medical Term Validation

*For any* draft output generated by the RAG system, all medical terms must be validated against the Medical Knowledge Graph before finalization.

**Validates: Requirements 5.1**

### Property 17: Unknown Term Flagging

*For any* medical term not found in the Medical Knowledge Graph, the Self-Correction Agent must flag it for human review.

**Validates: Requirements 5.2**

### Property 18: Medical Relationship Validation

*For any* medical relationship stated in generated output (e.g., "medication X treats condition Y"), the relationship must be verified against the Medical Knowledge Graph.

**Validates: Requirements 5.3**

### Property 19: Inconsistency Handling

*For any* output where the Self-Correction Agent detects inconsistencies, the system must either revise the output or escalate to human review.

**Validates: Requirements 5.4**

### Property 20: Self-Correction Audit Logging

*For any* Self-Correction Agent intervention, the intervention must be logged with timestamp, issue detected, and action taken.

**Validates: Requirements 5.5**

### Property 21: AI-Generated Content Labeling

*For any* AI-generated content displayed in the Clinician Dashboard, it must be labeled as "AI-Generated - Requires Verification" or equivalent.

**Validates: Requirements 6.1**

### Property 22: No Autonomous Clinical Actions

*For any* clinical action (orders, prescriptions, referrals), the system must not execute it without explicit clinician approval flag.

**Validates: Requirements 6.2**

### Property 23: Verification Audit Logging

*For any* clinician verification or modification of AI content, the action must be logged in the audit trail with timestamp, user, and changes made.

**Validates: Requirements 6.4**

### Property 24: Modification Tracking

*For any* AI output modified by a clinician, the system must track the original output, modified output, and the changes made.

**Validates: Requirements 6.5**

### Property 25: Action Plan Generation

*For any* patient health summary request, the Patient Portal must generate an action plan containing visual elements (icons, progress bars, charts).

**Validates: Requirements 7.1, 7.2**

### Property 26: Action Item Priority Ordering

*For any* action plan with multiple items, the items must be ordered by priority (urgent, important, routine).

**Validates: Requirements 7.3**

### Property 27: Action Item Plain Language

*For any* action item, it must include plain language instructions and explanations.

**Validates: Requirements 7.4**

### Property 28: Medication and Appointment Details

*For any* action item related to medications or appointments, it must include specific dates, times, and dosages (as applicable).

**Validates: Requirements 7.5**

### Property 29: Color Contrast Compliance

*For any* color combination used in the Patient Portal, the contrast ratio must meet WCAG 2.1 Level AA standards (4.5:1 for normal text, 3:1 for large text).

**Validates: Requirements 8.3**

### Property 30: Alternative Text Completeness

*For any* image or visual element in the Patient Portal, it must have alternative text for accessibility.

**Validates: Requirements 8.5**

### Property 31: System Limitations Accessibility

*For any* view in the Clinician Dashboard, the "System Limitations" section must be accessible.

**Validates: Requirements 9.2**

### Property 32: Uncertainty Declaration

*For any* AI output with confidence below a defined threshold, the system must explicitly state uncertainty and recommend expert consultation.

**Validates: Requirements 9.3**

### Property 33: Confidence Level Display

*For any* AI-generated content, the system must display a confidence level or certainty indicator.

**Validates: Requirements 9.5**

### Property 34: Approved Data Sources Only

*For any* data processing request, the system must only process data from approved sources (synthetic FHIR, de-identified MIMIC-IV).

**Validates: Requirements 10.1**

### Property 35: Data Source Verification

*For any* patient data loaded, the system must verify the data source is marked as synthetic or de-identified before processing.

**Validates: Requirements 10.2**

### Property 36: Unverified Data Rejection

*For any* data that cannot be verified as synthetic or de-identified, the system must reject it and not process it.

**Validates: Requirements 10.3**

### Property 37: Data Type Labeling

*For any* displayed patient information, it must include a label indicating "Synthetic Data" or "De-identified Data".

**Validates: Requirements 10.4**

### Property 38: Data Provenance Logging

*For any* processed patient record, the system must log its provenance (source, date loaded, verification status).

**Validates: Requirements 10.5**

### Property 39: Standard Code Mapping

*For any* medical term processed, the system must attempt to map it to a SNOMED-CT or LOINC standard code.

**Validates: Requirements 11.1**

### Property 40: Diagnosis Code Display

*For any* displayed diagnosis, it must include both the standard term and the corresponding SNOMED-CT or LOINC code.

**Validates: Requirements 11.2**

### Property 41: Contextual Code Disambiguation

*For any* medical term with multiple possible standard codes, the system must use clinical context to select the most appropriate mapping.

**Validates: Requirements 11.4**

### Property 42: Unmappable Term Flagging

*For any* medical term that cannot be mapped to a standard code, the system must flag it for manual review.

**Validates: Requirements 11.5**

### Property 43: Clinician Dashboard Content Requirements

*For any* view in the Clinician Dashboard, it must display technical medical information, red-flags (if present), and evidence-based citations.

**Validates: Requirements 12.4**

### Property 44: Patient Portal Content Requirements

*For any* view in the Patient Portal, it must display simplified health summaries with plain language translations and visual action plans.

**Validates: Requirements 12.5**

## Error Handling

### Error Categories

The system must handle errors across multiple categories:

1. **Data Errors**
   - Missing or incomplete EHR records
   - Malformed FHIR resources
   - Unverified data sources
   - Conflicting or ambiguous source data

2. **AI/LLM Errors**
   - LLM API failures or timeouts
   - Low confidence outputs
   - Hallucinated medical terms
   - Invalid medical relationships

3. **Validation Errors**
   - Medical terms not in knowledge graph
   - Failed self-correction validation
   - Missing citations
   - Incomplete translations

4. **System Errors**
   - Vector database connection failures
   - Knowledge graph unavailability
   - Performance threshold violations
   - Authentication/authorization failures

### Error Handling Strategies

#### 1. Data Errors

**Missing or Incomplete Records**:
```python
try:
    records = await ehr_store.get_patient_records(patient_id)
    if not records:
        return ErrorResponse(
            code="NO_RECORDS_FOUND",
            message="No EHR records found for patient",
            user_message="We couldn't find any medical records for this patient.",
            action="NOTIFY_USER"
        )
    
    # Check for minimum required data
    if not has_minimum_data(records):
        return PartialResponse(
            warning="Incomplete patient history",
            available_sections=get_available_sections(records),
            missing_sections=get_missing_sections(records)
        )
except DataSourceError as e:
    log_error(e)
    return ErrorResponse(
        code="DATA_SOURCE_ERROR",
        message=f"Failed to retrieve records: {e}",
        user_message="We're having trouble accessing medical records. Please try again.",
        action="RETRY_WITH_BACKOFF"
    )
```

**Unverified Data Sources**:
```python
async def verify_and_load_data(record_id: str) -> EHRRecord:
    source = await ehr_store.verify_data_source(record_id)
    
    if source not in ["synthetic_fhir", "mimic_iv_deidentified"]:
        raise UnverifiedDataError(
            f"Record {record_id} from unverified source: {source}"
        )
    
    record = await ehr_store.load_record(record_id)
    record.source = source
    return record
```

**Conflicting Source Data**:
```python
def handle_conflicting_data(claims: list[Claim]) -> ConflictResolution:
    """Handle ambiguous or conflicting source data"""
    if has_conflicts(claims):
        return ConflictResolution(
            conflict_detected=True,
            conflicting_claims=claims,
            citations=[claim.citation for claim in claims],
            resolution_strategy="PRESENT_ALL_WITH_FLAG",
            user_message="Multiple sources provide different information. Please review all sources."
        )
    return ConflictResolution(conflict_detected=False)
```

#### 2. AI/LLM Errors

**LLM API Failures**:
```python
async def generate_with_retry(prompt: str, max_retries: int = 3) -> LLMResponse:
    """Generate with exponential backoff retry"""
    for attempt in range(max_retries):
        try:
            response = await llm.generate(prompt, timeout=30)
            return response
        except LLMTimeoutError:
            if attempt == max_retries - 1:
                raise
            await asyncio.sleep(2 ** attempt)
        except LLMAPIError as e:
            log_error(f"LLM API error: {e}")
            if attempt == max_retries - 1:
                return ErrorResponse(
                    code="LLM_UNAVAILABLE",
                    message="AI service temporarily unavailable",
                    user_message="Our AI service is temporarily unavailable. Please try again in a few minutes.",
                    action="ESCALATE_TO_HUMAN"
                )
```

**Low Confidence Outputs**:
```python
def handle_low_confidence(response: LLMResponse, threshold: float = 0.7) -> Response:
    """Handle low confidence AI outputs"""
    if response.confidence < threshold:
        return UncertainResponse(
            content=response.text,
            confidence=response.confidence,
            uncertainty_message="The AI is not confident about this information. Please verify with source documents.",
            recommendation="HUMAN_REVIEW_REQUIRED",
            citations=response.citations
        )
    return response
```

**Hallucinated Content**:
```python
async def detect_hallucination(
    response: LLMResponse,
    source_docs: list[Document]
) -> ValidationResult:
    """Detect if response contains hallucinated content"""
    claims = extract_claims(response.text)
    
    for claim in claims:
        grounded = verify_grounding(claim, source_docs)
        if not grounded:
            return ValidationResult(
                valid=False,
                error_type="HALLUCINATION",
                problematic_content=claim,
                action="REMOVE_OR_REVISE",
                message=f"Claim not grounded in source: {claim}"
            )
    
    return ValidationResult(valid=True)
```

#### 3. Validation Errors

**Medical Terms Not in Knowledge Graph**:
```python
async def handle_unknown_term(term: str) -> ValidationResult:
    """Handle medical terms not found in knowledge graph"""
    # Try to find similar terms
    similar = await knowledge_graph.find_similar(term, limit=5)
    
    if similar:
        return ValidationResult(
            valid=False,
            error_type="UNKNOWN_TERM",
            problematic_content=term,
            suggestions=similar,
            action="FLAG_FOR_REVIEW",
            message=f"Term '{term}' not found. Similar terms: {similar}"
        )
    
    return ValidationResult(
        valid=False,
        error_type="UNKNOWN_TERM",
        problematic_content=term,
        action="ESCALATE_TO_EXPERT",
        message=f"Term '{term}' not found and no similar terms available"
    )
```

**Missing Citations**:
```python
def validate_citations(response: LLMResponse) -> ValidationResult:
    """Ensure all claims have citations"""
    claims = extract_claims(response.text)
    citations = response.citations
    
    uncited_claims = []
    for claim in claims:
        if not has_citation(claim, citations):
            uncited_claims.append(claim)
    
    if uncited_claims:
        return ValidationResult(
            valid=False,
            error_type="MISSING_CITATIONS",
            problematic_content=uncited_claims,
            action="REGENERATE_WITH_CITATIONS",
            message=f"Claims without citations: {uncited_claims}"
        )
    
    return ValidationResult(valid=True)
```

#### 4. System Errors

**Vector Database Failures**:
```python
async def retrieve_with_fallback(
    query: str,
    patient_id: str
) -> list[Document]:
    """Retrieve documents with fallback to direct EHR query"""
    try:
        docs = await vector_store.similarity_search(patient_id, query, k=10)
        return docs
    except VectorDBError as e:
        log_error(f"Vector DB error: {e}")
        # Fallback to direct EHR query
        records = await ehr_store.get_patient_records(patient_id)
        # Simple keyword matching as fallback
        relevant = keyword_filter(records, query)
        return convert_to_documents(relevant)
```

**Performance Threshold Violations**:
```python
async def generate_with_timeout(patient_id: str, timeout: int = 10) -> Response:
    """Generate summary with timeout enforcement"""
    try:
        async with asyncio.timeout(timeout):
            summary = await generate_patient_summary(patient_id)
            return summary
    except asyncio.TimeoutError:
        log_error(f"Summary generation timeout for patient {patient_id}")
        return ErrorResponse(
            code="TIMEOUT",
            message="Summary generation exceeded time limit",
            user_message="Summary is taking longer than expected. We're working on it.",
            action="QUEUE_FOR_BACKGROUND_PROCESSING"
        )
```

### Error Logging and Monitoring

All errors must be logged with:
- Timestamp
- Error type and code
- User ID and patient ID (if applicable)
- Stack trace
- Context (request parameters, system state)
- Resolution action taken

```python
@dataclass
class ErrorLog:
    timestamp: datetime
    error_type: str
    error_code: str
    user_id: Optional[str]
    patient_id: Optional[str]
    message: str
    stack_trace: str
    context: dict
    resolution_action: str
    severity: Literal["low", "medium", "high", "critical"]
```

### User-Facing Error Messages

All error messages must:
- Be written in plain language
- Avoid technical jargon
- Provide actionable guidance
- Maintain user trust
- Never expose sensitive system details

**Examples**:
- ❌ "Vector DB connection failed: timeout after 30s"
- ✅ "We're having trouble accessing your records. Please try again in a moment."

- ❌ "LLM hallucination detected in output"
- ✅ "We couldn't verify some information. Please review the source documents."

## Testing Strategy

### Dual Testing Approach

MedSync AI requires comprehensive testing using both unit tests and property-based tests:

**Unit Tests**: Verify specific examples, edge cases, and error conditions
**Property Tests**: Verify universal properties across all inputs

Both approaches are complementary and necessary for comprehensive coverage. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across a wide range of inputs.

### Property-Based Testing Framework

**Framework**: Hypothesis (Python)

**Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `# Feature: medsync-ai, Property {number}: {property_text}`

**Example Property Test Structure**:
```python
from hypothesis import given, strategies as st
import pytest

# Feature: medsync-ai, Property 1: Complete Record Retrieval
@given(
    patient_id=st.text(min_size=1, max_size=50),
    records=st.lists(st.builds(EHRRecord), min_size=1, max_size=100)
)
@pytest.mark.property_test
async def test_complete_record_retrieval(patient_id, records):
    """
    Property: For any patient ID and EHR dataset, when a summary is requested,
    all relevant records for that patient must be retrieved.
    """
    # Setup: Store records in test database
    await test_ehr_store.store_records(patient_id, records)
    
    # Action: Request summary
    summary = await clinician_service.generate_patient_summary(patient_id)
    
    # Assertion: All records retrieved
    retrieved_record_ids = extract_record_ids(summary)
    expected_record_ids = [r.id for r in records]
    
    assert set(retrieved_record_ids) == set(expected_record_ids), \
        f"Missing records: {set(expected_record_ids) - set(retrieved_record_ids)}"
```

### Property Test Categories

#### 1. Data Retrieval and Organization Properties

- Property 1: Complete Record Retrieval
- Property 2: Chronological and Domain Organization
- Property 3: Trend Identification
- Property 4: Summary Generation Performance

**Test Strategy**: Generate random patient histories with varying sizes, dates, and domains. Verify retrieval completeness, organization correctness, and performance bounds.

#### 2. Red-Flag Detection Properties

- Property 5: Red-Flag Detection Accuracy
- Property 6: Red-Flag Urgency Classification
- Property 7: Red-Flag Citation Completeness
- Property 8: Red-Flag Display Priority

**Test Strategy**: Generate patient data with known red-flag conditions (abnormal labs, medication interactions). Verify detection, classification, citation, and display ordering.

#### 3. Translation Properties

- Property 9: Complete Jargon Translation
- Property 10: Translation Semantic Preservation
- Property 11: Original Term Accessibility
- Property 12: Translation Consistency (Idempotence)
- Property 13: Contextual Definition Provision

**Test Strategy**: Generate health summaries with medical terminology. Verify all terms are translated, translations preserve meaning, consistency is maintained, and original terms are accessible.

**Critical Test - Translation Consistency**:
```python
# Feature: medsync-ai, Property 12: Translation Consistency
@given(medical_term=st.sampled_from(MEDICAL_TERMS))
async def test_translation_consistency(medical_term):
    """
    Property: For any medical term, all translations must produce
    the same plain language phrase (idempotence).
    """
    # Translate term multiple times
    translation1 = await translator.translate_term(medical_term)
    translation2 = await translator.translate_term(medical_term)
    translation3 = await translator.translate_term(medical_term)
    
    # All translations must be identical
    assert translation1.plain_language == translation2.plain_language
    assert translation2.plain_language == translation3.plain_language
```

#### 4. Citation and Grounding Properties

- Property 14: Universal Citation Grounding
- Property 15: Citation Completeness

**Test Strategy**: Generate summaries and verify every claim has citations with complete metadata.

**Critical Test - Universal Citation Grounding**:
```python
# Feature: medsync-ai, Property 14: Universal Citation Grounding
@given(
    patient_id=st.text(min_size=1),
    records=st.lists(st.builds(EHRRecord), min_size=1)
)
async def test_universal_citation_grounding(patient_id, records):
    """
    Property: For any AI-generated statement, the system must provide
    at least one citation to a source EHR document.
    """
    await test_ehr_store.store_records(patient_id, records)
    summary = await clinician_service.generate_patient_summary(patient_id)
    
    # Extract all claims from summary
    claims = extract_claims(summary.content)
    
    # Every claim must have at least one citation
    for claim in claims:
        citations = find_citations_for_claim(claim, summary.citations)
        assert len(citations) > 0, \
            f"Claim without citation: {claim}"
```

#### 5. Self-Correction and Validation Properties

- Property 16: Medical Term Validation
- Property 17: Unknown Term Flagging
- Property 18: Medical Relationship Validation
- Property 19: Inconsistency Handling
- Property 20: Self-Correction Audit Logging

**Test Strategy**: Generate outputs with both valid and invalid medical content. Verify validation occurs, errors are flagged, and interventions are logged.

#### 6. Safety and Compliance Properties

- Property 21: AI-Generated Content Labeling
- Property 22: No Autonomous Clinical Actions
- Property 23: Verification Audit Logging
- Property 24: Modification Tracking

**Test Strategy**: Verify all AI content is labeled, no actions execute without approval, and all verifications/modifications are logged.

#### 7. Patient Portal Properties

- Property 25: Action Plan Generation
- Property 26: Action Item Priority Ordering
- Property 27: Action Item Plain Language
- Property 28: Medication and Appointment Details
- Property 29: Color Contrast Compliance
- Property 30: Alternative Text Completeness

**Test Strategy**: Generate patient summaries and verify action plans are created with proper ordering, plain language, visual elements, and accessibility features.

#### 8. Data Source and Terminology Properties

- Property 34: Approved Data Sources Only
- Property 35: Data Source Verification
- Property 36: Unverified Data Rejection
- Property 37: Data Type Labeling
- Property 38: Data Provenance Logging
- Property 39: Standard Code Mapping
- Property 40: Diagnosis Code Display
- Property 41: Contextual Code Disambiguation
- Property 42: Unmappable Term Flagging

**Test Strategy**: Generate data from various sources (approved and unapproved). Verify only approved sources are processed, verification occurs, and provenance is logged. Test terminology mapping with ambiguous and unmappable terms.

### Unit Testing Strategy

Unit tests should focus on:

1. **Specific Examples**: Concrete scenarios that demonstrate correct behavior
2. **Edge Cases**: Boundary conditions and special cases
3. **Error Conditions**: Specific error scenarios and recovery
4. **Integration Points**: Component interactions and API contracts

**Example Unit Tests**:

```python
def test_empty_patient_history():
    """Edge case: Patient with no records"""
    summary = await clinician_service.generate_patient_summary("patient_123")
    assert summary.error_code == "NO_RECORDS_FOUND"

def test_conflicting_lab_values():
    """Edge case: Multiple sources with conflicting lab results"""
    records = [
        create_lab_record("glucose", 120, date="2024-01-01"),
        create_lab_record("glucose", 180, date="2024-01-01")
    ]
    summary = await clinician_service.generate_patient_summary("patient_123")
    assert summary.has_conflict_flag
    assert len(summary.citations) >= 2

def test_citation_navigation():
    """Integration: Clicking citation navigates to source document"""
    summary = await clinician_service.generate_patient_summary("patient_123")
    citation = summary.citations[0]
    document = await clinician_service.get_source_document(citation.id)
    assert document.id == citation.document_id

def test_disclaimer_display_on_first_access():
    """Specific example: Disclaimer shown on first login"""
    response = await patient_portal.first_login("patient_123")
    assert "not provide autonomous diagnoses" in response.disclaimer
```

### Integration Testing

Integration tests verify:
- End-to-end workflows (request → retrieval → generation → validation → response)
- Component interactions (RAG orchestrator ↔ vector DB ↔ LLM ↔ self-correction)
- API contracts between frontend and backend
- Authentication and authorization flows

### Performance Testing

Performance tests verify:
- Summary generation completes within 10 seconds (Property 4)
- Vector search latency under load
- LLM response times
- Concurrent user handling

### Accessibility Testing

Accessibility tests verify:
- WCAG 2.1 Level AA compliance
- Keyboard navigation (manual testing)
- Screen reader compatibility (manual testing)
- Color contrast ratios (Property 29 - automated)
- Alternative text presence (Property 30 - automated)

### Security Testing

Security tests verify:
- Authentication and authorization
- Data access controls (patients can only access their own data)
- Input validation and sanitization
- Audit log integrity
- Data source verification (Properties 34-36)

### Test Coverage Goals

- **Unit Test Coverage**: Minimum 80% code coverage
- **Property Test Coverage**: All 44 properties must have corresponding property tests
- **Integration Test Coverage**: All critical user workflows
- **Accessibility Test Coverage**: All WCAG 2.1 Level AA criteria

### Continuous Testing

- All tests run on every commit
- Property tests run with 100 iterations in CI/CD
- Performance tests run nightly
- Accessibility tests run weekly
- Security tests run on every release

### Test Data Management

**Synthetic FHIR Data Generation**:
- Use Synthea for generating realistic synthetic patient data
- Create test datasets with known characteristics (red-flags, trends, etc.)
- Maintain test data versioning

**De-identified MIMIC-IV Data**:
- Use approved de-identified subsets for testing
- Ensure proper data handling and access controls
- Document data provenance

### Monitoring and Observability

Production monitoring must track:
- Property violations in production (alert on any occurrence)
- Self-correction intervention rates
- Clinician verification/rejection rates
- Performance metrics (summary generation time, API latency)
- Error rates by category
- User accessibility feature usage

**Alerting Thresholds**:
- Critical: Property violation, data source verification failure, autonomous action attempt
- High: Self-correction intervention rate > 10%, performance threshold violation
- Medium: Unknown term rate > 5%, low confidence output rate > 20%
- Low: Translation cache miss rate > 30%
